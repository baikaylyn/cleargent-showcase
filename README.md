<p align="center">
  <img src="assets/icon.png" width="120" alt="ClearGent 图标">
</p>

<h1 align="center">ClearGent</h1>

<p align="center">macOS 卸载残留扫描：先把“这是什么、为什么留下”讲清楚，再让你决定删不删。</p>

<p align="center">
  <img alt="platform" src="https://img.shields.io/badge/platform-macOS%2011%2B-lightgrey">
  <img alt="version" src="https://img.shields.io/badge/version-1.4-blue">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-brightgreen">
</p>

> **本项目已开源。** 源码、安装包与 Issue 都在 → <https://github.com/baikaylyn/cleargent>
>
> 本仓库保留为历史展示页，不再更新。


---

## 它解决什么问题

macOS 上把 App 拖进废纸篓，只删掉了 `.app` 外壳。真正的数据还留在 `~/Library`：

- `Application Support` / `Caches` / `Preferences` / `Logs`
- `Containers` / `Group Containers`（沙盒数据）
- `LaunchAgents`（开机启动项）

ClearGent 扫描这些位置，和当前已安装的应用做交叉比对，把“找不到主人的数据”列出来，并解释每一份是什么、当初为什么没被清掉。

## 功能

- **扫描与归因**：按目录内容判断真实用途，不只看文件夹名字。
- **逐项解释**：每一项都给出「这是什么 / 为什么留在这里 / 目录内容 / 风险等级 / 归属置信度」。
- **占用分布树图**：方块面积正比体积，支持按位置 / 风险分组，单击展开、⌘ 点击勾选。
- **扫描过程可视化**：实时显示当前动作、已发现项数与体积、耗时。
- **安全删除**：只允许操作用户 Library 下的路径，越界直接拒绝；删除走系统废纸篓，随时可恢复。
- **存档保护**：识别到存档、配置、着色器缓存等结构即锁定，不可勾选。
- **菜单栏常驻**：不占 Dock，用自绘图标显示废纸篓体积与项数，可一键清理安全缓存、重新扫描、打开主界面。
- **结果缓存**：扫描结果落盘，再次打开先显示上次结果。
- **无本地服务**：不启动 HTTP 服务、不占端口。

## 界面

![ClearGent 主界面](screenshots/cleargent-main.png)

> 实机应用窗口截图，不含桌面与其他窗口；路径与账号信息已打码。

## 安全与隐私

- 扫描阶段**只读**，不修改任何文件。
- 删除目标仅限用户 Library 目录，且必须经过勾选确认。
- 不联网，不上传扫描结果。
- 首次访问受保护目录时系统可能要求「完全磁盘访问权限」；授权后需重启应用生效。

## 系统要求

macOS 11.0 或更高版本。

## 版本记录

见 [CHANGELOG.md](CHANGELOG.md)。

## 许可与反馈

[MIT](LICENSE)。源码与安装包在 <https://github.com/baikaylyn/cleargent>。
