# EduDesk 使用帮助与版本更新

本仓库用于发布 [https://beyose.github.io/](https://beyose.github.io/) 站点，内容为 EduDesk 各平台的使用帮助与版本更新记录：

- Windows 电脑版：/windows/
- macOS 电脑版：/macos/
- 安卓版：/android/
- 网页版（在线教学演示）：/web/

站点基于 Jekyll，通过 GitHub Pages 自动发布。网页版入口：[https://beyose.github.io/edudesk-web/](https://beyose.github.io/edudesk-web/)

## 文档结构

- 每个端只有一份完整文档：使用帮助与版本更新合并在同一页，版本记录按时间从新到旧排列，不再使用 `_posts` 博客文章。
- 电脑端版本数据：`_data/desktop_releases.json`（Windows 与 macOS 共用）；安卓端版本数据：`_data/android_releases.json`。
- 各端使用帮助片段：`_includes/ed-help-windows.html`、`_includes/ed-help-macos.html`、`_includes/ed-help-android.html`、`_includes/ed-help-web.html`。
- 独立小型教程放在 `tutorials/`，并从相关端的文档页链接进入；当前示例为 `tutorials/macos-install.html`（/tutorials/macos-install/）。
- 旧的 `/1-resources/`、`/2-tags/` 和旧文章地址通过 `legacy/` 下的跳转页指向新的平台文档与版本锚点。

更新条目的编写与压缩规范见：[docs/更新条目编写规范.md](docs/更新条目编写规范.md)

> 模板来自 Hux / BY 的开源 Jekyll 主题，遵循 MIT 许可证，详见 [LICENSE](LICENSE)。
