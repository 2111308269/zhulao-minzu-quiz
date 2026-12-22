# 铸牢中华民族共同体意识 · 滑动卡片 + 答题闯关

把两页手写笔记拆成 **12 张可滑动知识卡** 与 **28 道闯关题**，纯静态、零依赖、离线可用。
所有文案都能在笔记里找到出处：概念条目来自第一页（竖版），朝代与制度来自第二页（横版）。

```
miniapp-quiz/
├── index.html    结构：首页 / 卡片 / 答题 / 结算 + 4 个面板
├── styles.css    视觉：墨底朱砂金、卡片、手势提示、面板、动效
├── audio.js      Web Audio 实时合成音效与环境音（无音频文件）
├── app.js        数据（12 卡片 + 28 题）、手势引擎、答题逻辑
└── test.mjs      jsdom 回归：手势 → 答题 → 收藏 → 结算全流程
```

打开方式：直接双击 `index.html`，或 `python3 -m http.server` 后访问。

## 一、三种手势

| 手势 | 卡片模式 | 答题模式 |
| --- | --- | --- |
| 左滑 | 下一张卡 | 下一题 |
| 右滑 | 上一张卡 | 回看上一题（已答状态保留） |
| 上滑 | 弹出完整笔记全文 | 弹出解析（未作答时给出「先选一个答案」） |
| 点按 | — | 选答案；点右上星标收藏 |

抽屉（解析面板）上另有两个更细的动作：**点一下顶部白条立刻收起**，**按住白条或标题栏往下拖**——1:1 跟手，超过 74px 或“先动 30px 再甩”（速度 > 0.7px/ms）就关，没到阈值回弹。右上角 × 依然保留。

实现要点（`makeSwiper`，app.js）：

- **跟手位移**：`translate3d(dx, dy*0.1, 0) rotate(dx/26deg)`，透明度随位移衰减，卡片边框按方向变色（左＝朱砂、右＝赤金、上＝青玉）。
- **轴向锁定**：位移超过 9px 才判定方向，`|dx| > |dy| * 1.15` 才算横向，避免斜着滑时误触。
- **双重阈值**：横向位移 > 84px **或** 甩动速度 > 0.45px/ms 即翻页——慢慢拖和大拇指快甩都能用。
- **松手回弹**：未达阈值时用 `.is-animating` 的 0.42s 弹性曲线归位；到边界（第一张再往右）改为 12px 抖动提示，不放行。
- **翻页动画**：旧卡向手势方向飞出 200ms，新卡从反方向 32% 位置滑入 380ms，完成前 `locked` 锁住连续手势。
- **边缘提示**：左右两侧竖排小标签、底部「看解析」标签，透明度绑在 `--hl / --hr / --hu` 上，跟着手指走。
- **滚动让步**：卡片默认 `touch-action:none` 保证上滑可靠；当内容真的超出卡高（小屏 + 长选项）时自动加 `.is-scroll`，改为 `overflow-y:auto` + `touch-action:pan-y`，宁可牺牲上滑也不裁字。
- **键盘等价**：`←` `→` 翻卡、`↑` 看解析、`1-4`／`A-D` 选项、`Enter` 下一题、`Esc` 关闭。

## 一·五、抽屉收起与动画衔接

| 环节 | 数值 | 说明 |
| --- | --- | --- |
| 抽屉展开 | `transform .4s` ease-out | 白条首开做一次 0.9s 宽度呼吸，暗示可拖 |
| 抽屉收起 | `transform .24s` cubic-bezier(.4,0,.7,1) | 退出比进入快，点一下立刻有反馈 |
| 收起后可见性 | `visibility 0s linear .24s` | 下滑过程保持可画，不再“瞬间消失” |
| 拖动 | `transition:none` | 取消过渡，1:1 跟手，透明度随位移衰减 |
| 卡组后退 | `scale(.972) translateY(4px)` + `brightness(.74)`，`.34s` | 抽屉升起时下层卡组后退压暗，两层不再各动各的 |
| 收起→翻卡 | 先关抽屉，`70ms` 后再抽卡 | 两层动画错开，避免卡片在抽屉底下乱动 |
| 翻卡 | 飞出 `170ms` + 滑入 `320ms` | 原来 200/380，收紧到 490ms 一轮 |
| 选项判定 | `optPop .34s` | 选中项一次 1.8% 回弹 |
| 切屏 | `screenIn .36s` | 新屏淡入 + 上移 10px |

## 二、音质与音效

`audio.js` 是一条完整的小型合成链，没有任何 mp3：

```
voice(振荡器/噪声) → [lowpass] → gain → StereoPanner → master ─┐
                                        └→ send → 卷积混响 ────┴→ 压缩器 → 输出
```

- **混响**：1.85s 指数衰减的噪声脉冲响应（`ConvolverNode`），湿声 0.3，避免干瘪的点按声。
- **压缩**：4:1、-16dB 阈值、4ms 起音，连击叠加时不会爆音。
- **声场**：每个音符走一次 `StereoPanner`，轻微铺开。
- **音效清单**：`tap`（点按）、`pick`（选项）、`swipe`（带通扫频的风声）、`open`（上滑开面板）、`correct`（C5→E5 大三度 + 泛音）、`wrong`（锯齿波 220→165Hz 下行小二度 + 低频闷响）、`combo`（五声音阶随连击升高）、`star`、`finish`（五音琶音）、`fall`。
- **环境音**：A2/E3/A3 三个振荡器 + 0.06Hz 的 LFO 扫低通 + 混响，音量 0.028，默认**关闭**，可在设置里开。
- **解锁策略**：首次 `pointerdown` 才 `resume()` AudioContext，符合浏览器自动播放策略。
- **降级**：没有 `AudioContext`（如 jsdom、老浏览器）时全部为空操作，不报错。

## 三、题库与卡片（内容对照）

| 板块 | 卡片 | 题目 |
| --- | --- | --- |
| 概念 | 源流、四个与共、五个共同、五个相、四对关系 | 11 题 |
| 视野 / 文化 | 人类命运共同体、中华文明五个突出特性 | 3 题 |
| 方针 | 新时代民族工作五项根本遵循 | 1 题 |
| 历史 | 秦汉、魏晋至隋唐、元明清 | 9 题 |
| 格局 | 多元一体、五族共和 | 4 题 |

易错点被单独做成题：`生死与共` vs `兴衰与共`、`包容性` vs `排他性`、唐朝`羁縻府州制` vs 清朝`军府/盟旗/伯克/札萨克`、明朝`土司制`与`封贡互市`、`改土归流`与`金瓶掣签`归清、`文成公主`（太宗）vs `金城公主`（中宗）。

## 四、其它功能

- **连击**：连续答对累加，音高随连击上行，错一题归零，结算记录最大连击。
- **答题卡**：28 格，绿=对、红=错、虚线=未答、金框=当前，点格直接跳题。
- **收藏夹**：星标收藏，持久化到 localStorage，点条目跳回该题。
- **抽屉收起**：白条是 `<button aria-label="收起面板，也可以向下拖动">`，点按同步生效（无 300ms 延迟），可拖动下滑关闭；拖动后松手不会重复触发收起（`dragged` 标记，下次按下复位）。
- **解析面板**：答完 **110ms** 就弹出（`ANSWER_PANEL_DELAY`，原 420ms），这一种打开走 `.is-quick` 曲线——入场 0.28s、正文 0.18s 无延迟；带索引守卫，翻页后不会误弹。上滑也能手动调出；底部主按钮根据是否最后一题切换为「查看结果」。
- **计时与结算**：答对率、用时、错题回顾（含你的答案/正确答案/解析），环形分数动画、彩纸、最佳成绩。
- **设置**：音效 / 环境音 / 震动 / 字号（0.92–1.1，写进 `--fs`）/ 清空本地记录。
- **首次手势引导**：三张动图式示意（左右、上滑、点按），只出现一次。
- **无网络依赖**：不请求任何外部字体、图片、脚本。

## 五、测试

```bash
NODE_PATH=$PWD/node_modules node test.mjs
NODE_PATH=$PWD/node_modules node /root/.dsh/skills/web-frontend/scripts/verify.mjs index.html
```

`test.mjs` 用 `MouseEvent` 伪造 `pointerdown/move/up` 走完真实手势路径，覆盖 10 组断言：
结构（12 卡 / 28 题 / 无重复题干）、音效降级、引导记忆、卡片左右滑与上滑全文、答题左右滑、未作答上滑提示、答对自动解析、收藏持久化、答题卡跳题、设置开关与字号、全对通关（100 分 / 圆环填满 / 无错题 / 写入最佳）、错题路径（标红 + 清空连击）、控制台零错误。

结构校验 `verify.mjs`：`problems: []`、`warnings: []`（`<title>` 与 `<h1>` 一致、单一 h1、无图片缺 alt）。

## 六、已知限制

- jsdom 里 `scrollHeight/clientHeight` 恒为 0，`syncOverflow` 的溢出分支只在真机生效。
- 彩纸用 canvas，jsdom 无 canvas 实现会打印一条 `Not implemented: getContext`，已 try/catch 并测试过滤。
- 未做真机截图校验：本机无浏览器内核，视觉以 CSS 计算值与结构断言为准。

---

## 公网发布（已上线）

**当前可用网址（可直接分享给同学）**

```
https://zhu-lao-minzu-quiz.surge.sh/
```

- 单文件 HTML：CSS / JS / SVG 全部内联，**1 次请求**加载完，gzip 后 30 KB
- 分享到微信 / QQ / 钉钉 / 浏览器都不丢样式（不会再出现黑球）
- 内置 OG 分享卡片（标题 + 摘要 + 封面图），聊天窗口里带缩略图
- 边缘节点：nrt / sgp / fra / sgp / syd 等多区域 CDN

**为什么之前分享出去是黑球？**
`styles.css` 在分享/转存时丢失 → 徽记 SVG 没有样式约束 → 按 SVG 默认 `fill:black` 渲染并撑满宽度。
现在的做法是**不依赖任何外部文件**：所有样式、脚本、图标都写进同一个 HTML，SVG 上再补一层内联 `fill` 兜底，双重保险。

## 复现构建

```bash
node build.mjs              # 生成 dist/index.html（单文件）
SITE_URL=https://.../ node build.mjs   # 带绝对 og:image 分享卡
node make-og.mjs            # 生成 dist/og.png 与 dist/favicon.png
```

## 测试

```bash
NODE_PATH=$PWD/node_modules node test.mjs        # 源文件回归（71 项）
NODE_PATH=$PWD/node_modules node test-dist.mjs   # 单文件版回归（24 项）
```

## 发布到自己的 GitHub（永久域名）

```bash
./deploy.sh <仓库名>     # 需要先 gh auth login
```

发布后地址形如 `https://<你的用户名>.github.io/<仓库名>/`，由 GitHub CDN 全球分发，比 Surge 更稳。

## GitHub Pages（已上线）

站点地址：`https://2111308269.github.io/zhulao-minzu-quiz/`

仓库：`https://github.com/2111308269/zhulao-minzu-quiz`（公开，发布分支 `gh-pages`，分支根目录即站点根）

- 站点为单文件 HTML，CSS / JS / SVG 全部内联，1 次请求加载完
- `og:image` 指向本站绝对地址 `.../zhulao-minzu-quiz/og.png`，分享到微信 / QQ 会带缩略图
- 备用镜像（Surge）：`https://zhu-lao-minzu-quiz.surge.sh/`

### 重新发布

```bash
D=dist
cp "$D/index.html" "$D/og.png" "$D/favicon.png" .
git add -A && git commit -m "更新站点"
git push origin gh-pages
```

### 注意

`.github/workflows/pages.yml` 已移除：推送 workflow 文件需要 PAT 带 `workflow` scope，而本次 PAT 只有 `repo`。
站点改用 GitHub Pages 的 legacy 构建（`build_type=legacy`，source = `gh-pages` 分支根目录），不依赖 Actions。
若要改回 Actions 方式，需重新生成同时带 `repo` + `workflow` 两个 scope 的 PAT。
