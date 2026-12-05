# Ambrite

一个极简的单文件个人主页。零依赖、零构建，双击即开，也可一键部署到 GitHub Pages。

## 页面

| 链接 | 地址 |
| --- | --- |
| 天气 | weather/index.html |
| Github | http://github.com/mojangandbug |
| Email | smfc9072@proton.me |
| Twitter | http://x.com/smfc0133 |
| Blog | http://ro7nd.wordpress.com |
| Youtube | http://xcca.pages.dev |

## 特性

- 单个 `index.html`，内联 CSS，无任何外部请求
- 暗色极简风格，链接悬停高亮
- 移动端自适应

## 使用

### 本地预览

直接双击 `index.html` 用浏览器打开即可。

### 部署到 GitHub Pages

1. 把 `index.html` 推送到仓库（仓库名建议为 `用户名.github.io`）
2. 仓库 Settings → Pages → Source 选 `main` 分支，目录选 `/ (root)`
3. 保存后等待几分钟，访问 `https://用户名.github.io`

## 自定义

编辑 `index.html` 即可：

- **名字**：搜索 `Ambrite`（共 3 处：标题、页头、页脚）
- **链接**：修改 `<nav>` 内各 `<a>` 的 `href` 与文字
- **配色**：`:root` 里的 `--bg`、`--fg`、`--accent` 三个变量

## 目录结构

```
.
├── index.html        # 个人主页（含指向天气页的入口）
└── weather/
    └── index.html    # Open-Meteo 天气应用（当前天气、逐小时、7 天预报、空气质量）
```

主页导航中的「天气」按钮在新标签页打开 `weather/index.html`。天气页数据来自 [Open-Meteo](https://open-meteo.com) 免费开放气象接口，无需 API Key。

## 许可

本项目采用 [MIT 许可](LICENSE)，详见仓库根目录的 `LICENSE` 文件。
