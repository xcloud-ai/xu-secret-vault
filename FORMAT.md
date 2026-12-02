# 磁盘格式基线（自 0.6.0 起）

本文件冻结 **0.6.0 基线** 的磁盘格式。自 0.6.0 起，后续版本保证可读本版写出的文件；本文列出的字段语义不再改变。

## 1. 版本与兼容规则

| 规则 | 约定 |
|---|---|
| 版本字段 | 每个持久化结构都有整数 `version` 或 `formatVersion`。 |
| 读取旧版本 | 读取方必须能识别本基线版本；遇到更高版本必须拒绝并给出可读提示，不得猜测解析。 |
| 新增字段 | 只能新增**可选**字段；旧版本读取时必须忽略未知字段，不得因未知字段报错。 |
| 修改/删除 | 禁止重命名、删除已有字段，禁止改变已有字段的类型或语义。 |
| 破坏性变更 | 必须提升版本号，并在发布说明中给出一次性迁移规则；迁移失败必须保持原文件字节不变。 |
| 原子写入 | 所有覆盖写必须先写临时文件、读回校验，再替换正式文件；替换前保留旧字节作为回滚依据。 |

加密信封（`.enc`）当前为 `formatVersion: 3`。批量改密日志与回收站索引当前为 `version: 1`。

## 2. 加密信封 `*.enc`（formatVersion 3）

整个文件是一个 UTF-8 JSON 对象：

```json
{
  "formatVersion": 3,
  "fileId": "<base64, 16 bytes>",
  "kdf": { "algo": "PBKDF2-SHA512", "iterations": 600000, "salt": "<base64, 16 bytes>" },
  "cipher": { "algo": "AES-256-GCM", "iv": "<base64, 12 bytes>" },
  "wrappedDek": { "iv": "<base64, 12 bytes>", "ciphertext": "<base64>" },
  "wrappedMasterKey": { "iv": "<base64, 12 bytes>", "ciphertext": "<base64>" },
  "wrappedDekByMaster": { "iv": "<base64, 12 bytes>", "ciphertext": "<base64>" },
  "payload": "<base64, AES-256-GCM 密文>",
  "recovery": { "...": "可选" },
  "recoveryCode": { "...": "可选" }
}
```

### 2.1 字段语义

| 字段 | 必需 | 语义（冻结） |
|---|---|---|
| `formatVersion` | 是 | 当前只接受 `3`；其它值一律拒绝并提示版本不支持。 |
| `fileId` | 是 | 建库时生成的 16 字节随机值，随文件永久不变；参与内容层 AAD。 |
| `kdf` | 是 | 主密码派生 KEK 的参数；`algo` 固定 `PBKDF2-SHA512`，`iterations` ≥ 100000，`salt` 为 16 字节。 |
| `cipher` | 是 | 内容加密算法；`algo` 固定 `AES-256-GCM`，`iv` 为 12 字节，每次写盘重新随机。 |
| `wrappedDek` | 是 | 用主密码 KEK 包裹的 32 字节 DEK。 |
| `wrappedMasterKey` | 是 | 用主密码 KEK 包裹的 32 字节主密钥 MK。 |
| `wrappedDekByMaster` | 是 | 用 MK 包裹的 DEK，供恢复码/密保恢复后打开每个文件。 |
| `payload` | 是 | 用 DEK 加密的 JSON 载荷；明文结构为 `{ updatedAt, notes }`。 |
| `recovery` | 否 | 三道密保答案包裹 MK 的恢复块；存在时 `questions` 必须恰好 3 条。 |
| `recoveryCode` | 否 | 恢复码包裹 MK 的恢复块。 |

`payload` 解密后的明文结构：

```json
{ "updatedAt": "<ISO-8601>", "notes": [ { "id": "...", "title": "...", "body": "...", "updatedAt": "..." } ] }
```

`notes` 内可新增可选字段；旧版本读取时必须保留并原样写回未知字段。

### 2.2 AAD（冻结）

| 用途 | 字符串 |
|---|---|
| 包裹层 | `xsv-aad-v3|wrap|<purpose>|<formatVersion>|<kdf.algo>|<iterations>|<salt>|<cipher.algo>` |
| 包裹层 `purpose` | `password`、`master`、`recovery`、`recovery-code`、`master-dek` |
| 内容层 | `xsv-aad-v3|payload|<formatVersion>|<fileId>|<cipher.algo>` |

`recovery` 用途还会追加三道问题文本排序后的 SHA-256；改变问题文本必然导致恢复失败，这是有意设计。

### 2.3 允许的扩展

- 允许新增顶层可选字段（例如未来的元数据）；读取方必须忽略不认识的字段。
- 允许在 `notes` 元素内新增可选字段；未知字段必须原样保留。
- 不允许改变已有字段的名称、类型、编码或语义。
- 任何会改变密文解释方式的变更都必须提升 `formatVersion`，并提供迁移。

## 3. 批量改密日志 `.xsv-batch.json`（version 1）

位置：`<vaultDir>/.xsv-batch.json`（`vaultDir` 为根目录时即 `.xsv-batch.json`）。仅改密批量任务创建，任务完成或成功回滚后删除。

```json
{
  "version": 1,
  "id": "<批次 ID>",
  "kind": "change-password",
  "mode": "quick | full",
  "status": "running | rolling-back | completed",
  "backupDir": "<vaultDir>/.xsv-batch-backup-<id>",
  "targets": [ { "path": "...", "backupPath": "..." } ],
  "completed": [ "..." ],
  "createdAt": "<ISO-8601>",
  "updatedAt": "<ISO-8601>"
}
```

| 字段 | 语义（冻结） |
|---|---|
| `status` | `running`：开工/进行中；`rolling-back`：进程内回滚失败，仍有文件需要恢复；`completed`：全部成功，等待清理。 |
| `targets` | 本次要处理的全部正式 `.enc` 及对应备份路径；路径为 vault 内相对路径。 |
| `completed` | 已按新密码写完的文件；回滚失败时表示仍待恢复的文件。 |
| `backupDir` | 开工前逐文件复制的旧密文目录，读回校验通过后才开始改动。 |
| 安全 | 日志**绝不**包含密码、密钥、恢复码或明文。 |

兼容约定：
- 只识别 `version: 1`；更高版本拒绝处理并保留现场，不得删除。
- 允许新增可选字段；读取方必须忽略未知字段。
- 允许新增 `kind`（如未来的其它批量任务）与 `status` 值；未知值必须按「需要人工处理」处理，不得静默删除日志。
- 备份目录命名固定为 `.xsv-batch-backup-<id>`，其中文件保持原相对路径。

## 4. 回收站 `.xsv-trash/`（version 1）

- 目录：`<vaultDir>/.xsv-trash/`
- 文件：`<id>.enc`，内容为删除前的完整密文（仍加密）。
- 索引：`<vaultDir>/.xsv-trash/index.json`

```json
{
  "version": 1,
  "updatedAt": "<ISO-8601>",
  "entries": [
    {
      "id": "<唯一 ID>",
      "originalPath": "<vault 内相对路径>",
      "trashPath": "<vault 内相对路径>",
      "deletedAt": "<ISO-8601>",
      "displayName": "<原文件名，不含 .enc>"
    }
  ]
}
```

| 规则 | 约定 |
|---|---|
| 删除顺序 | 先复制密文进回收站并读回校验，成功后才删除原文件；复制失败则取消删除。 |
| 恢复 | 原路径已存在同名文件时拒绝恢复；恢复写回后删除回收站副本与索引条目。 |
| 永久删除 | 删除密文并移除索引条目；此操作不可恢复。 |
| 迁移 | 存放目录迁移时同步搬运 `.xsv-trash` 并改写索引中的 `trashPath`。 |
| 兼容 | 只识别 `version: 1`；允许新增可选字段；更高版本拒绝处理并保留现场。 |

## 5. 写入中断遗留文件

- `*.enc.bak`：覆盖写时旧文件的临时落点。启动扫描时：
  - 正式文件缺失：自动把 `.bak` 改名为正式文件并提示。
  - 正式文件存在：不自动替换，弹窗让用户选择「用备份恢复旧版」或「删除备份」。
- `*.tmp-YYYYMMDD-HHMMSS-<随机>`：本插件的临时密文，只在创建超过 1 小时后由启动清理删除。
- `.rollback-bak` / `.rollback-*.tmp`：回滚过程的临时文件，启动时按同样规则清理或由回滚流程处理。

## 6. 迁移规则

| 场景 | 规则 |
|---|---|
| 0.5.x → 0.6.0 | 信封仍为 v3，无需迁移；新增的日志与回收站目录在首次使用时创建。 |
| 未来版本读取 0.6.0 文件 | 必须能直接读取本基线格式，不得要求用户先手工迁移。 |
| 未来格式变更 | 提升 `formatVersion` / `version`，读取旧版时按本文规则迁移；迁移失败必须保持原字节并给出可读错误。 |
| 未知更高版本 | 拒绝读取/处理，保留现场，提示用户升级插件。 |
