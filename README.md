# 铸牢中华民族共同体意识 · 滑动卡片与闯关

两页手写笔记拆成 **12 张知识卡片** 与 **28 道闯关题**。
左右滑动翻卡，上滑看完整笔记，答对答错有声音反馈。

## 在线体验

```
https://zhu-lao-minzu-quiz.surge.sh/
```

（GitHub Pages 版本：`https://<用户名>.github.io/<仓库名>/`）

## 特点

- **单文件**：CSS / JS / SVG 全部内联进一个 HTML，1 次请求加载完
- **分享不丢样式**：SVG 带内联 `fill`/`width` 兜底，转存到任何 App 都不会变黑块
- **离线可用**：无任何外部请求，断网也能打开
- **分享卡片**：内置 OG 元信息 + 封面图，聊天窗口带缩略图
- gzip 后约 30 KB

## 本地运行

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080
```

## 重新构建

```bash
node build.mjs                    # 生成单文件 index.html
SITE_URL=https://<你的域名>/ node build.mjs   # 带绝对 og:image
node make-og.mjs                  # 生成 og.png / favicon.png
```

## 测试

```bash
NODE_PATH=$PWD/node_modules node test.mjs        # 源文件回归
NODE_PATH=$PWD/node_modules node test-dist.mjs   # 单文件回归
```
