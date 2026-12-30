# Heng Zhang (张恒) — Multilingual Resume

面向 GitHub Pages 与 `ola.cv` 打造的 **6 国语言自适应 HTML 简历**（深色科技极客风 + A4 打印/PDF 优化）。

## 特性

- **浏览器语言自动适配**：首次打开自动读取 `navigator.languages` / `navigator.language`，也支持 URL 参数强制指定语言（例如 `?lang=en`、`?lang=ja`、`?lang=de`、`?lang=fr`、`?lang=es`、`?lang=zh`）。
- **右上角一键切换 6 种语言**：`中文`、`EN`、`FR`、`ES`、`DE`、`日本語`。
- **分国别阅读习惯排版**：
  - `zh`：紧凑高效结构，突出“工作内容”与“核心业绩”。
  - `en`：欧美 ATS 友好单栏排版，自动隐藏年龄/性别等敏感信息，动词与量化结果导向。
  - `fr`：法式双栏（左侧技能/语言/爱好，右侧履历与教育）。
  - `es`：西班牙语现代双栏平衡结构。
  - `de`：德语表格式履历（*Tabellarischer Lebenslauf*），左侧时间轴列对齐右侧履历细节。
  - `ja`：日语《履歴書・職務経歴書》规整网格与《自己PR》风格。
- **一键打印 / 导出 PDF**：自动切换为高对比度 A4 白底纸张排版，隐藏顶部控制栏。

## GitHub Pages & `ola.cv` 使用方式

1. 将本仓库推送至 GitHub（例如 `iPermanent/resume` 或 `iPermanent/iPermanent.github.io`）。
2. 在仓库 `Settings → Pages` 中启用 GitHub Pages（选择 `main` 分支根目录 `/`）。
3. 将生成的 GitHub Pages URL（如 `https://ipermanent.github.io/resume/`）填入 `ola.cv` 即可。
