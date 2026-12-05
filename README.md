# can-art.github.io

个人静态站点，部署于 <https://can-art.github.io/>

## 站点结构

| 路径 | 内容 | 访问地址 |
|---|---|---|
| `/` | **CASA LUMEN · 别墅三维可视化**（2026-12，当前首页） | <https://can-art.github.io/> |
| `creek-osmanthus-3d/` | 《溪畔桂影 · 木屋黄昏（3D）》Three.js 实时场景（2026-11 存档） | <https://can-art.github.io/creek-osmanthus-3d/> |
| `token-agent/` | 《从会聊天到会干活 · Token 与 AI Agent 入门》16 页演示稿（2026-11 存档） | <https://can-art.github.io/token-agent/> |
| `cinnamoroll/` | 大耳狗（Cinnamoroll）应援页（原首页，2026-11 存档） | <https://can-art.github.io/cinnamoroll/> |
| `national-day/` | 国庆主题页面存档（2026-10） | <https://can-art.github.io/national-day/> |

首页已不再提供“旧页面存档”入口；溪畔桂影页右下角仍保留该链接，指向大耳狗页。存档页可直接通过上表地址访问。

## 根目录：CASA LUMEN · 别墅三维可视化

| 文件 | 说明 |
|---|---|
| `index.html` | 单文件成品（约 839 KB）：内联 three.js r149、程序化贴图与全部场景代码 |
| `plans.html` | 四层平面图纸，独立页面（约 96 KB） |

- **纯静态**：无后端、无数据库、无第三方 CDN 请求、无需构建，贴图在浏览器里用 Canvas 实时生成
- **交互**：拖动旋转、滚轮缩放、右键平移；左栏分层（B1 / 1F / 2F / 3F）、剖切、屋顶、标注、漫游（WASD）、平面图切换、太阳高度调夜景
- **图纸**：底部「图纸」按钮打开 `plans.html`，与三维模型共用 `plan.js` 数据源
- **性能**：约 1,042 个空间构件、850 m²、18.0 × 13.0 m 基底，定位桌面端展示
- **源码版**：模块化的 `index.html` + `js/` 目录未上传；需要改代码时从本地 `villa/` 重新打包单文件

## creek-osmanthus-3d/：溪畔桂影 · 木屋黄昏（3D）

单文件 Three.js 实时场景，`index.html` 内联全部脚本与样式，无外部 CDN 依赖。

- **交互**：拖动旋转、滚轮缩放，静置后镜头自动绕行
- **体量**：约 750 KB，纯静态，无需构建

## token-agent/：《从会聊天到会干活 · Token 与 AI Agent 入门》

16 页静态 HTML 演示稿，键盘 ←/→ 翻页，无外部 CDN 依赖，断网可放映。

| 文件 | 说明 |
|---|---|
| `index.html` | 16 页幻灯片本体 |
| `style.css` | 演示稿版式与配色 |
| `assets/base.css` | 幻灯片基础布局（舞台、页容器、翻页） |
| `assets/fonts.css` | 离线字体栈 |
| `assets/runtime.js` | 翻页、进度、主题切换运行时 |
| `assets/themes/` | 37 套可选主题 |
| `assets/animations/` | 入场动效库（打字机、烟花、轨道环等） |
| `assets/demo-images/` | 示例配图（SVG） |

## cinnamoroll/：大耳狗应援页

| 文件 | 说明 |
|---|---|
| `index.html` | 标题、拍立得、六个理由、时间线、许愿池、引言 |
| `style.css` | 天空渐变、三层漂移云、卡片、时间线、入场动画、响应式 |
| `app.js` | 星点、鼠标视差、滚动渐入、飘心、喜欢计数、许愿云 |
| `assets/cinnamoroll.png` | 主图（800×450），趴在云上的大耳狗 |
| `fonts/zcool-kuaile.woff2` | 标题字体子集（约 29 KB，仅含本页用字） |
| `fonts/quicksand.woff2` | 正文字体子集（约 19 KB，可变字重 400–700） |
| `tools/build-fonts.sh` | 改文案后重新生成字体子集 |

- **喜欢计数**：有 `/api/likes` 后端时走网络计数，纯静态部署时自动降级为 `localStorage` 本地计数
- **字体子集**：页面文字变了要重跑 `cd cinnamoroll && ./tools/build-fonts.sh`，否则新字回退到系统字体

## 部署

GitHub Pages，直接服务仓库根目录。`.nojekyll` 已存在，下划线开头的目录不会被 Jekyll 过滤。

首页是单文件版，随意替换 `index.html` 即可更新；`plans.html` 作为独立图纸页放在根目录。

## 素材与授权

- 大耳狗主图：© 2026 SANRIO，同人应援用途
- 字体：[站酷快乐体 ZCOOL KuaiLe](https://github.com/google/fonts/tree/main/ofl/zcoolkuaile)、[Quicksand](https://github.com/google/fonts/tree/main/ofl/quicksand)，SIL OFL 1.1
- three.js：MIT
