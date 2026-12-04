# SereindianP · Producer Profile

<p align="center">
  <img src="og-card.png" alt="SereindianP 制作人扩列名片预览图" width="760" />
</p>

<p align="center">
  用于偶像大师制作人实体名片背面二维码及线上扩列的个人主页，展示多企划担当档案、游戏好友码、常听曲目试听与社交联系方式。
</p>

<p align="center">
  <a href="https://sereindian.github.io/"><strong>在线访问</strong></a>
  &nbsp;·&nbsp;
  <a href="https://sereindian.github.io/#all">全担当色票总览</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Sereindian/sereindian.github.io/issues">问题反馈</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Sereindian/sereindian.github.io/tree/archive-old-site">旧站归档</a>
</p>

---

## 核心特性

### 1. 多企划担当档案与全担当色票墙
- 覆盖 **765PRO ALLSTARS**、**Cinderella Girls**、**Million Live!**、**SideM**、**Shiny Colors**、**Gakuen** 六大企划（共 14 位担当档案）。
- 支持两种浏览视图一键切换：
  - **按企划浏览**：展示事务所横幅、担当印象色卡、日文双行简介（`Shippori Mincho` 明朝体）、CV 与官方资料外链，支持方向键 / `Home` / `End` 键盘切换与左侧企划徽章直达。
  - **全担当色票**：顶部呈现 14 位担当连续应援色带，下方按事务所紧凑汇总全部担当卡片；点击卡片即可直达并高亮对应担当档案。
- **URL 锚点分群直达**：向不同企划同好群分享名片时，可附带锚点直接落到对应页面：

| 分享链接 | 初始视图 |
| --- | --- |
| `https://sereindian.github.io/` | 默认打开 Shiny Colors (283) |
| `https://sereindian.github.io/#765` | 765PRO ALLSTARS |
| `https://sereindian.github.io/#cg` | Cinderella Girls |
| `https://sereindian.github.io/#million` | Million Live! |
| `https://sereindian.github.io/#sidem` | SideM |
| `https://sereindian.github.io/#283` | Shiny Colors |
| `https://sereindian.github.io/#gakuen` | Gakuen（初星学园） |
| `https://sereindian.github.io/#all` | 全企划 14 位担当色票总览 |

### 2. 主题氛围、应援色染色与深浅色模式
- **三套预设主题**：支持 **混色**（水色 × 玫瑰）、**水色**（凛世）、**玫瑰**（桃华）切换，通过 `localStorage`（`imas_producer_appearance_v2`）持久化。
- **担当应援色临时染色**：点击任意担当卡片或色票墙上的 `#HEX` 色号按钮，会自动复制色号并将全站光晕、边框与飘落花瓣过渡为该偶像的应援色氛围；顶栏同步显示当前担当色标，点击即可恢复默认配色。
- **无闪烁深浅色模式**：在加载外部资源前即解析主题（`imas_theme_mode`），支持：
  - **跟随系统**：实时响应浏览器 `prefers-color-scheme`。
  - **按时间**：按访问者当地时间自动切换（7:00–19:00 为浅色，其余为深色，每分钟及回到页面时检查）。
  - **手动固定**：点击太阳 / 月亮图标锁定当前模式，下拉框显示「手动模式」，重新选择自动项即可恢复。

### 3. 常听曲目 30 秒站内试听与彩蛋互动
- **站内 30 秒试听**：三首常听曲均支持点击封面或「试听」按钮播放官方 30 秒片段，附带底部播放进度条、时长显示及右上角律动音律条；当缓存试听地址过期时自动通过 iTunes Lookup 接口刷新，离线时友好降级。
- **多平台入口**：除 Apple Music 歌曲与专辑链接外，每首曲目均提供网易云音乐与 Bilibili 快捷搜索入口。
- **主题八音盒与台词轮播**：点击左侧名言框可触发 Web Audio 合成的对应主题和弦（水色五声音阶 / 玫瑰 Maj9 琶音 / 混色和弦），并轮播收藏台词。

### 4. 一键扩列与多格式名片导出
- **快捷复制**：基于现代 Clipboard API（保留 `execCommand` 兜底），一键复制 **闪耀色彩棱镜之歌 (SCSP)** ID、**学园偶像大师** P-ID、QQ 号及包含全企划担当与游戏 ID 的完整扩列自我介绍文本。
- **静态可扫码 QQ 二维码**：弹窗内嵌矢量化静态 SVG 二维码，支持点击背景遮罩与 `Esc` 键关闭并恢复焦点。
- **电子通讯录名片 (`.vcf`)**：一键生成标准 vCard 3.0 文件，写入 P 名、担当简述、QQ 及游戏好友码。
- **高清扩列图导出 (`.png`)**：纯前端 Canvas 实时绘制，支持切换 **竖版群聊图 (`1080×1440`, 3:4)** / **横版名片 (`1440×900`, 16:10)** 以及 **浅色 / 深色**，自动继承当前配色或应援色染色，导出包含头像、14 位担当色票、游戏 ID 与可扫码 QQ 二维码的高清 PNG。

---

## 响应式布局与无障碍设计

同一个 `index.html` 根据浏览器视口宽度与横竖屏方向自适应切换布局（不依赖 User-Agent）：

| 视口条件 | 页面布局 | 企划导航 | 特色交互 |
| --- | --- | --- | --- |
| 竖屏，或宽度 `< 768px` | 手机单栏（最大宽度 `480px`） | 3 列 × 2 行 | 保持原版手机端阅读与焦点顺序 |
| 横屏且 `768px–1023px` | 宽单栏（最大宽度 `960px`） | 6 列 × 1 行 | 避免中等宽度强行分栏拥挤 |
| 横屏且 `≥ 1024px` | 桌面双栏（最大宽度 `1248px`，左栏 `320px`） | 6 列 × 1 行 | 顶栏吸顶 + 滚动高亮导航（`≥ 1200px`） |

- **担当卡片网格**：桌面端 3 位担当自动采用「首卡通栏 + 后两卡并排」，2 位担当自动双列并排。
- **动态效果与省电**：遵循系统 `prefers-reduced-motion: reduce` 偏好（自动关闭动画与花瓣）；背景飘落花瓣在页面切至后台（`visibilitychange`）时暂停渲染。

---

## 性能与技术架构

面向**线下 Live / 漫展弱网扫码秒开**场景设计，零后端、零构建依赖，可直接由 GitHub Pages 托管：

| 模块 | 实现说明 |
| --- | --- |
| 静态样式表 (`styles.css`) | 预编译并压缩的 Tailwind CSS 静态产物（~59 KB），**彻底移除运行时 Tailwind CDN**，避免首屏闪烁 |
| 内联 SVG 图标集 | 47 枚按需提取的矢量 `<symbol>` 内联于 `index.html`，**彻底移除外部 Font Awesome CDN 与图标字体请求** |
| 图片轻量化 | 头像与歌曲封面均提供 WebP（`<picture>` 优先加载）+ 压缩 JPEG 回退；`favicon-round.svg` 压缩至 `7.1 KB` |
| 字体按需加载 | 通过 `fonts.loli.net` 异步加载 `Noto Sans SC` / `Noto Serif JP` / `JetBrains Mono`；日文简介所用 `Shippori Mincho` 使用 `text` 参数按字子集化 |
| 社交分享预览 | 完整配置 Open Graph 与 Twitter Card 元数据及 `og-card.png`（`1200×630`），在 QQ、Discord、X 中直接呈现预览卡片 |

---

## 目录结构

```text
.
├── index.html                           # 页面结构、内联 SVG 图标集、统一 PROFILE_DATA 配置与交互逻辑
├── styles.css                           # 预编译压缩的静态样式与响应式布局
├── my-avatar.webp                       # 轻量 WebP 头像（320×320, ~20 KB）
├── my-avatar.jpg                        # JPEG 头像回退与 Canvas 导出图源（512×512）
├── favicon-round.svg                    # 内嵌圆形头像的标签页图标（~7 KB）
├── og-card.png                          # 社交链接分享预览图（1200×630）
├── icon/                                # 六个企划的官方 SVG 标识
│   ├── IM@S_AMCG_Angel.svg
│   ├── IM@S_CG_Pegasus_Mark.svg
│   ├── IM@S_Gakuen_Hummingbird_Mark.svg
│   ├── IM@S_ML_Papillon_Mark.svg
│   ├── IM@S_SC_Swan_Mark.svg
│   └── IM@S_SideM_M-Mark.svg
├── cover/                               # 三首常听曲的 WebP / JPG 封面
│   ├── メリー.webp / .jpg
│   ├── 自己肯定感爆上げ-しゅきしゅきソング.webp / .jpg
│   └── tokyo自由系-ガール.webp / .jpg
└── README.md                            # 项目说明文档
```

---

## 内容维护指南

站点资料已统一收拢到 [index.html](index.html) 内的 `PROFILE_DATA` 对象，**修改一处即可同步更新页面展示、色票总览、完整扩列复制文本、`.vcf` 电子名片以及 `.png` 扩列图**：

| 维护内容 | 对应配置位置 |
| --- | --- |
| P 名、担当简述、QQ 号、加好友链接、轮播台词、状态标签 | `PROFILE_DATA` 顶层字段 |
| 游戏好友码（SCSP / 学园偶大） | `PROFILE_DATA.games` |
| 六大企划与担当档案（姓名、色号、日文介绍、CV、官方资料链接） | `PROFILE_DATA.franchises` |
| 常听曲目、封面路径、Apple Music 链接与 iTunes 试听 ID | `PROFILE_DATA.tracks` |
| 社交矩阵链接 | `PROFILE_DATA.socials` |
| 多元成分与共同话题雷达 | `PROFILE_DATA.interests` |

### 关联资源同步注意事项
- **更换头像**：同步替换 `my-avatar.webp`、`my-avatar.jpg`，并按需重新生成 `favicon-round.svg` 与 `og-card.png`。
- **更换 QQ 加好友链接**：除更新 `PROFILE_DATA.qqLink` 外，需重新生成并替换 `#qqContactQr` 内的静态 SVG 二维码（Canvas 导出图会自动读取该 SVG 矩阵，无需另行修改导出逻辑）。
- **修改担当日文简介**：`Shippori Mincho` 字体链接带有 `text` 字符子集参数，若引入新汉字/假名，请同步更新两处字体 `<link>` 的字符子集或移除 `text` 参数以加载完整字库。
- **修改样式类名**：因为采用预编译静态 [styles.css](styles.css)，若在 HTML/JS 中新增原样式表未包含的 Tailwind 工具类，需使用 Tailwind CSS v3 重新编译 `styles.css`。

---

## 本地预览与部署

### 本地运行
需使用本地 HTTP 服务打开（不建议直接双击 `file://` 打开，否则浏览器安全策略会限制 Canvas 导出 PNG）：

```sh
git clone https://github.com/Sereindian/sereindian.github.io.git
cd sereindian.github.io
python -m http.server 8765 --bind 127.0.0.1
```

在浏览器访问 [http://127.0.0.1:8765/](http://127.0.0.1:8765/) 即可预览（可附带 `#gakuen`、`#all` 测试锚点直达）。按 `Ctrl+C` 停止本地服务。

### GitHub Pages 部署
本仓库通过 GitHub Pages 从 `main` 分支根目录自动发布：

1. 修改文件并在本地预览确认桌面端、移动端、深浅色模式及各项交互正常。
2. 提交并推送至 `main` 分支。
3. 在仓库 [Actions](https://github.com/Sereindian/sereindian.github.io/actions) 查看 `pages build and deployment` 构建状态。
4. 构建完成后访问 [https://sereindian.github.io/](https://sereindian.github.io/) 验证线上效果。

若复用到其他仓库，请在 **Settings → Pages** 中选择从分支发布并指向目标分支的 `/ (root)` 目录；所有站内素材均使用相对路径，兼容子路径部署。

---

## 旧站归档与版权说明

- 旧版个人主页完整保留在 [archive-old-site](https://github.com/Sereindian/sereindian.github.io/tree/archive-old-site) 分支；日常更新均提交至 `main`。
- 如有页面问题或建议，欢迎通过 [GitHub Issues](https://github.com/Sereindian/sereindian.github.io/issues) 反馈。
- 本仓库未指定统一的开源许可证。偶像角色设定、企划标识、头像及音乐封面等素材权利均归各自权利人所有，第三方字体与图标遵循其各自授权条款。
