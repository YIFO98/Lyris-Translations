# Lyris-Translations (Format v2 · Hashed Line Keys)

为开源 macOS 原生双语桌面歌词工具 **[Lyris](https://github.com/YIFO98/Lyris)** 打造的社区共享 AI 译文包。

> **隐私与版权设计（Format v2）**：
> - **不含歌词原文**：`translations-pack-v2.json` 中每句译文的键均为 `"h1:"` ＋ 原句 SHA-256 哈希的前 16 位十六进制字符，不包含完整外文歌词原文；仅当用户本机 Lyris 已获取到对应歌曲的歌词时，才能在本机按哈希离线配对显示译文。
> - **零隐私收集**：Lyris 默认关闭自动联网同步；仅在用户主动触发同步时一次性只读拉取静态文件，在本机按歌词指纹（`fingerprint`）离线匹配，绝不按单曲联网查询，不上传任何听歌记录、时间戳（`storedAt`）或个人 API 信息。

## 文件说明

| 文件 | 说明 |
|---|---|
| `translations-pack-v2.json` | 格式第 2 版静态译文包（当前收录 155 首，38 位歌手，原句键全为 `h1:<16-hex>` 哈希） |
| `translations-meta.json` | 译文包版本、收录数、字节数与 SHA-256 校验元数据 |
| `scripts/check-translations-pack.py` | 自动校验脚本：确保 `formatVersion == 2` 且所有键均为 `h1:` 哈希、不含歌词明文 |

## 使用方式

1. 安装或应用内更新至 **Lyris 2.1.1 及以上**。
2. 打开 **「设置 › 翻译 › 共享译文库」**，点击 **「同步最新共享译文库」** 即可离线零消耗复用。
3. 你本机自己付费翻译或导入的译文存档永远保留最高优先级，不会被共享词库覆盖。

## 贡献译文（Pull Request）

1. 在 Lyris 中点击 **「设置 › 翻译 › 导出脱敏译文贡献包」**（自动剥离原句明文、时间戳、播放器来源与接口信息，仅输出 `h1:` 哈希键与译文）。
2. Fork 本仓库，用 Lyris 主仓库的 `scripts/sync-translations-pack.sh --merge translations-pack-v2.json --output translations-pack-v2.json` 合并后提交 PR；GitHub Actions 会自动运行格式与零原句校验。
