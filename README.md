# 钢结构节点交互模型

一个基于 Three.js 的单页钢屋架节点三维模型，用于展示双角钢弦杆、腹杆、节点板、填板、拼接角钢和角焊缝的构造关系。

## 本地预览

```bash
python3 -m http.server 5173
```

打开 `http://127.0.0.1:5173/index.html`。

## 发布

本项目为静态站点，可直接发布到 GitHub Pages。入口文件为 `index.html`。

仓库推送到 GitHub 后，在仓库 Settings -> Pages 中选择 `Deploy from a branch`，分支选 `main`，目录选 `/ (root)` 即可发布根目录静态文件。
