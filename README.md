# Packager 管理器 · 图标归档仓库

## 基本信息
- 项目名称：Packager 管理器
- 图标版本：v1（归档）
- 本仓库首次归档日期：2026-12-05
- 作者账号：Alpha-ai-ds
- 联系邮箱：（待填：与提交账号一致的邮箱）

## 文件清单
| 文件 | 说明 | 尺寸 |
| --- | --- | --- |
| assets/icon-600-original.webp | 提交时收到的原始文件，未压缩改写 | 600×600 RGBA |
| assets/icon-600.png | 由原始文件导出的 PNG 备份 | 600×600 RGBA |

## 校验哈希
哈希值由 `sha256sum` 生成，清单见 `MANIFEST.sha256`。
后续任何文件改动，哈希都会变化；维权或核对时以原始文件哈希为准。

## 用途
本图标仅用于 Packager 管理器自身应用图标与店铺展示，不包含任何第三方品牌标识。

## 证据说明（重要）
1. 远程仓库的提交时间由 Gitee / GitHub 服务器记录，可作为“该日期已公开持有该文件”的凭据。
2. 本地文件、云盘、截图都不能证明设计完成日期；真正的创作过程证据需要保留分层源文件（矢量 / PSD / Figma）、绘制工程和改动记录。
3. 本仓库不能倒填历史日期；首次提交时间就是 2026-12-05，此前的使用事实需要另外的早期材料佐证。
4. 商标专用权以国家知识产权局核准注册为准，本仓库留痕不等于注册商标。

## 推送步骤
1. 在 Gitee 或 GitHub 新建空仓库，不要勾选自动生成 README。
2. 在本目录执行（把用户名、邮箱、仓库地址换成自己的）：

```bash
git init
git config user.name "你的用户名"
git config user.email "你的邮箱"
git add .
git commit -m "chore: archive Packager icon v1 (600x600)"
git remote add origin 你的仓库地址
git push -u origin main
```

3. 推送成功后，把远程仓库链接回贴到店铺介绍页和文档中。
