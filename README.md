# SoundHub

静态音频试听与对比工具。首个参考项目为 **Word Game**。

## 更新参考项目

- **替换 Word Game。** 将更新后的独立试听 HTML 保存为 `references/word-game/index.html`。调整首页显示时，修改 `references.js` 里的对应条目。
- **新增参考。** 将独立试听 HTML 放进 `references/<项目名>/index.html`，在 `references.js` 添加标题、简介与相对路径。
- 修改提交到 `main` 后，由 GitHub Pages 发布。参考页的音频内嵌在 HTML 中，试听、对比和导出在访客的浏览器中运行。

导入的对比及版本选择会保存到当前浏览器，重新打开同一个参考页面可以恢复。ZIP 只包含当前对比。
