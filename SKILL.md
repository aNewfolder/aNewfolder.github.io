# 404NotFound 网站维护约定（项目内追加式记录）

> 本文件**只追加、不修改**。每次全站性新约定以带日期的小节追加到文件末尾。
> 与 `mkdocs-site-manager` skill 配合使用；冲突时以较新的约定为准。

## 2026-07-21 · 全站自动化功能与更新默认动作

1. **页面日期**：所有非主页页面底部自动显示"最后更新 + 创建日期"（`mkdocs-git-revision-date-localized` 插件，日期取自 git 历史）。新文章不要手写日期。依赖：`ci.yml` 的 `fetch-depth: 0` 与 pip 安装该插件，必须保留。
2. **留言板**：`docs/javascripts/extra.js` 自动给所有非首页注入 giscus 留言板（含"留言板"标题）。不要在 md 文件里内嵌 giscus 脚本。
3. **阅读统计**：每页标题（h1）下方自动注入"约 N 个字 / N 行代码 / N 张图片 / 预计阅读时间 N 分钟"，随内容修改自动变化，无需手工维护。
4. **更新日志（每次更新必做）**：每次修改网站内容后，在 `docs/about.md` 的 `.update-log-list` **顶部**插入一张 `.update-log-card` 卡片（日期 + 内容简述）。折叠交互自动处理，默认显示最新 3 条。
5. **版本可恢复**：main 分支完整历史即子版本保障，禁止 force-push / 改写已推送历史；恢复旧版本用 `git revert` 或 `git checkout <commit> -- <文件>`。
6. 构建命令：`"C:\Python314\python.exe" -m mkdocs build --strict`（用户 Python 已装日期插件）。

## 2026-07-21 · 音乐板块与附件链接约定

1. **音乐板块** `docs/music/`：`index.md`（仿阅读 index，`??? quote` 折叠块）+ `playlist.md`（推荐歌单，表格：歌名/演唱/它的故事）+ 三个平级子栏目 `piano/`、`drums/`、`vocal/`。nav 中位于"阅读"与"拓展学习"之间；首页卡片 `card-music`（🎵，薄荷绿 `#55efc4/#00b894`），描述"没有美术天赋，音乐有一点"。子栏目内文件命名：有通行英文名的用英文（如 `pirates-of-the-caribbean.md`），其余用拼音（如 `xun-guang.md`）。
2. **文章附件**：非图片附件（PDF/PPTX 等）放文章就近的 `assets/` 子目录，正文用 markdown 链接引用；`.md` 附件须在 `mkdocs.yml` 顶层 `not_in_nav:` 登记，否则 strict 构建报错。首例：`docs/class/freshman-2/assets/`（paper.md + research_poster.pptx，从 academic-english.md 链接）。
3. **推送时带上用户本地改动**：推送前 `git status`，用户自己改过的文件一并提交推送。

## 2026-07-22 · 体育栏目、HP0731 子栏目与站点统计

1. **体育栏目** `docs/sports/`：`index.md`（hide toc + 简介"督促自己认真锻炼" + 文章列表）+ `table-tennis.md` / `swimming.md` / `running.md`。首页卡片 `card-sports`（🏃，橙红 `#ffa502/#ff6348`，底色 `#fff1e6`）。全站栏目顺序固定为：课程总结 → 拓展学习 → 阅读 → 音乐 → 体育 → 随笔 → 友链 → 关于（nav 与首页卡片一致）。
2. **HP0731 子栏目** `docs/blog/hp0731/`：哈利波特生贺合集，`index.md` + 每年一个 `YYYY-07-31.md`（2020 起逐年），正文为英文生贺文，按原说说分段排版，引用原文用斜体。
3. **站点统计与更新日历（关于页）**：构建钩子 `hooks/site_data.py`（已在 mkdocs.yml `hooks:` 登记）每次构建生成 `site/data/site-stats.json`（页面数/总字数/提交日历，不入库、勿手工编辑）；`extra.js` 第 8 段在关于页渲染统计卡片 + GitHub 风格更新日历（有提交的日子标红）；浏览量/访客数用不蒜子（CSP 已放行 `busuanzi.ibruce.info`）。重装 MkDocs 环境无需额外依赖。
4. **页面日期左对齐**：`.md-source-file` 改为 `flex-start` 左对齐（2026-07-22 起）。

## 2026-07-23 · 更新日志须覆盖用户本地改动与图床外链约定

1. **更新日志覆盖范围**：更新日志卡片不仅要写助手本次任务做的修改，也要写 `git status` 发现的用户本地自行修改；不清楚具体改动时至少写明哪些文件/内容变了。非同一天的改动可单独插"（补记）"卡片，日期填实际提交日，保持最新在上。
2. **图床外链（PicGo + 腾讯云 COS）**：文章中可直接用 `https://kevin13579me-1422109417.cos.ap-shanghai.myqcloud.com` 图床链接插图；该域名已在 `overrides/main.html` 的 CSP `img-src` 白名单中放行。换新图床域名时必须同步加入 CSP 白名单，否则浏览器拦截、图片渲染不出来。

## 2026-07-23 · PDF 内嵌渲染约定

1. **页面内直接渲染 PDF**：PDF 放文章同级 `assets/`，正文用 `<embed src="assets/文件名.pdf" type="application/pdf" width="100%" height="800px">` 内嵌，下面附一行普通链接做下载/新标签页打开兜底；文件名含空格时 src 里空格写成 `%20`。PDF 是静态文件原样复制，无需 `not_in_nav` 登记。
2. **CSP 配套**：`overrides/main.html` 的 `object-src` 已从 `'none'` 改为 `'self'`（2026-07-23 起），这是 embed 能渲染的前提；重建/改 CSP 时必须保留 `object-src 'self'`，否则全站 PDF 内嵌失效。

## 2026-07-23 · 音乐板块【推荐歌单】更名【单曲循环】

1. `docs/music/playlist.md` 页面标题、音乐 index 折叠块与 nav 条目统一更名为【单曲循环】；文件路径 `music/playlist.md` 不变。

## 2026-08-01 · 活点地图重设计（首页架构全换）

1. **新分类必须同步 WALKERS**：首页不再有卡片色条，栏目入口是 extra.js 脚印引擎里的 `WALKERS` 数组（格式 `{ name, href, spots: [[x,y]×5] }`，坐标为视口百分比，每名牌 5 个随机落点）。新增/删除/改名栏目时同步改 WALKERS 与 nav；spots 若不足 5 个可复用邻近坐标微调。
2. **首页背景 = `docs/images/parchment.jpg`**（活点地图实拍图，CC BY 2.0），不再是旧 background.jpg；深色首页用 `parchment-hero-dark.jpg`（PIL 预混合的烛光变体，非 CSS filter）。换背景须同法预混合，勿在 CSS 里叠半透明层压正文。
3. **配色**：朱砂 `#9c3a24` 是唯一强调色（`--md-accent-fg-color`），不要再引回旧紫红渐变；正文页浅色 = 纯白 #fff，深色 = 纯黑 #000（slate 下 body 与 .md-header 都是纯黑），首页仍铺羊皮纸。
4. **字体**：展示字体全部走 `docs/stylesheets/extra.css` 顶部 @import（Noto Serif SC / Ma Shan Zheng / Long Cang / Zhi Mang Xing，Google Fonts）；标题/名牌用 Long Cang / Ma Shan Zheng，正文 Noto Serif SC。不要再加其他字体源。
5. 本次重设计的回滚基线：tag `pre-redesign-20260801`。

## 2026-08-02 · 全站禁用 emoji、深色模式纯黑白字与友链卡片

1. **全站禁用 emoji**：网站任何页面标题、正文、折叠块标题、nav、首页名牌一律不加 emoji；存量已清除（所有 index 页、友链、关于页标题），新增内容默认遵守。
2. **深色模式纯黑底纯白字**：slate 下 `--md-default-bg-color` / `--md-typeset-color` 等 Material 变量统一接管为纯黑 `#000` + 纯白 `#fff`（index 页与正文页一致），定义在 `extra.css` 的 slate 块；首页仍为烛光地图。
3. **顶部标题栏钢笔手写体**：`.md-header__title` 与 `.md-tabs__link` 用 `--font-handwriting`（Long Cang），仅顶栏，侧边栏不变。
4. **友链页卡片样式**：`docs/friends.md` 用 `??? success "朋友们！"` 折叠卡片，名称为链接、简介以全角括号括注；名称链接用 Long Cang（`.friends-list a`，仅该页生效）。
5. **附件打包下载**：多个相关附件直接下载的场景用 zip 打包放 `assets/`（首例：`docs/class/freshman-2/assets/光电导参考资料.zip`），避免 .md 附件被构建成页面、.css 附件在浏览器内打开的问题。

## 2026-08-03 · 深色模式选择器修正、更新日志简洁化与 CI 锁版本

1. **深色模式选择器陷阱**：`data-md-color-scheme` 挂在 `<body>` 自己身上，body 级规则必须写 `body[data-md-color-scheme="slate"]`；后代写法 `[data-md-color-scheme="slate"] body` 永远匹配不到（深色正文白底 bug 的根因，已修复；深色首页烛光地图同法修复）。
2. **更新日志卡片简洁化**：卡片内容一句话概括改动即可，几十个字以内，不逐条罗列细节；用户本地改动一句话带过。细节看 git 提交记录。
3. **CI 锁版本**：构建依赖固定在 `requirements.txt`（mkdocs<2、mkdocs-material==9.7.6、日期插件==1.5.3，2026-08-03 pip show 核实），`ci.yml` 用 `pip install -r requirements.txt` 安装、`mkdocs gh-deploy --force --strict` 部署（警告即失败）；actions/cache 空缓存步骤已删除，不要加回。
4. **死资源清理**：`docs/music/piano/assets/`（钢琴谱已迁 COS 图床）、`background.jpg`、`parchment-dark.jpg`、`parchment-light.jpg`、`实验报告模板_光电导.md`、`latex-light.css` 已删除（约 41MB，全站零引用）；删资源前先 grep 复核原文名与 URL 编码名均无引用。


## 2026-08-10 · 音频插入约定与原始 HTML 附件路径修正

1. **音频插入（在线试听 + 下载）**：音频放文章就近 `assets/`；**上传前必须 faststart**——手机录音的 moov 元数据在文件末尾，浏览器需整段下载才能播，大文件等于无法试听。用 imageio-ffmpeg 自带 ffmpeg 无损重封装：`ffmpeg -i 原文件 -c:a copy -movflags +faststart 输出`（`pip install imageio-ffmpeg`，验证：文件头 4KB 内有 `moov`）。正文用 `<audio controls preload="none">` + markdown 下载链接；CSP `media-src 'self'` 已放行，无需改配置。首例：`docs/music/piano/accompaniment-composition.md` 1645 即兴录音。
2. **原始 HTML 里的附件路径要写 `../assets/`**（修正 2026-07-23 PDF 内嵌约定）：markdown 链接会被 MkDocs 自动改写适配页面 URL，原始 HTML（`<embed src>`、`<audio src>`）不会被改写；目录式 URL 下页面比源码深一级，写 `assets/` 会被浏览器解析成 `页面/assets/` 而 404（本次录音无法播放的根因）。今后 PDF 内嵌 embed 同样用 `../assets/`；存量 embed 若失效按此修正。

## 2026-08-13 · 音频改托管腾讯云 COS（取代 2026-08-10 音频约定第 1 条的存放方式）

1. **音频一律放 COS，不进仓库**：GitHub Pages 国内带宽极小，assets 里几十 MB 的音频播放/下载必卡，faststart 救不了带宽（1645/6251 录音多次卡顿的根因）。新流程：ffmpeg 转 64 kbps AAC + faststart（`-c:a aac -b:a 64k -movflags +faststart`）→ 用 `cos-python-sdk-v5` 上传到图床桶 `audio/` 前缀（凭据在 `%APPDATA%\picgo\data.json` 的 `picBed.tcyun`）→ 正文 `<audio>` 与下载链接都写 COS 完整 URL。CSP `media-src` 已放行 COS 域名（2026-08-13 起）。
2. **原始录音备份**：上传 COS 后音频文件从仓库移除；未压缩原件备份到仓库外 `E:\Obsidian仓库\Notes\Me\McDocs\录音备份\`。
3. 存量 1645/6251 两段即兴录音均已迁移到 COS；`docs/music/piano/assets/` 目录已删。

## 2026-08-30 · CSP frame-src 必须放行同源（PDF 内嵌在 Chromium 被拦的根因）

1. **Chromium 系浏览器（Chrome/Edge/360se）把 `<embed>`/`<object>` 内嵌 PDF 的加载归入 `frame-src` 检查**（内置 PDF viewer 以 frame/plugin 方式实现，偏离 CSP 规范；Firefox/Safari 才按 `object-src`）。因此 PDF 内嵌要正常渲染，**`frame-src` 与 `object-src` 必须同时含 `'self'`**——只有 `object-src 'self'` 时，浏览器显示"该内容被屏蔽了。请联系网站所有者以解决此问题。"（Chromium 拦截 frame 的标准文案）。2026-08-30 已把 `overrides/main.html` CSP 的 `frame-src` 从 `https://giscus.app` 改为 `'self' https://giscus.app`；重建/改 CSP 时两条都必须保留。
2. 排查手法：CSP 拦截可在页面里挂 `securitypolicyviolation` 事件监听后重新插入被拦元素直接验证；无 PDF 插件的内核（如 ZCode 内嵌浏览器）对 embed PDF 只渲染空白、不触发事件，无法复现此类拦截，须在用户真实浏览器里验证。

## 2026-10-03 · 课程页「导出完整 PDF」按钮（大二上起）

1. **按钮范围**：大二上（`class/sophomore-1/`）及之后的学期课程页，标题上方自动出现「导出完整 PDF」按钮（`extra.js` 第 8 段注入）。规则按路径判断：`/class/学期-序号/课程名/` 且学期目录名不是 freshman 即生效——今后新增 sophomore-2、junior-1 等学期目录无需改代码自动带上；freshman-1/2 与各 index 页不出按钮。
2. **导出原理**：点击按钮（等 MathJax 渲染完）调起系统打印，`beforeprint` 里临时切浅色模式并展开全部 `<details>` 折叠块（含 `???` 生成的），`afterprint` 恢复原状；打印窗口选「另存为 PDF」即得全部内容可见的完整文档。Ctrl+P / 浏览器菜单打印走同一套处理。样式配套在 `extra.css` 末尾的 `@media print` 块（隐藏留言板标题/统计行/脚印层/按钮/页面日期，A4 页面、保留底色、标题不与后文断页）；Material 自带打印样式已隐藏页头/侧栏/页脚并自动展开选项卡，不要重复实现。

## 2026-10-03 · MathJax 源从 unpkg 切换为 jsdelivr（国内未开代理可直连）

1. 公式库地址统一用 `https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js`（mkdocs.yml `extra_javascript:`），CSP 的 `script-src` 与 `font-src` 白名单同步放行 `https://cdn.jsdelivr.net`（MathJax CHTML 的字体也从脚本同源加载）。unpkg 在国内直连不通，不要再引回。
2. 重建/修改 CSP 时仍须保留：`frame-src 'self' https://giscus.app` 与 `object-src 'self'`（PDF 内嵌依赖，见 2026-08-30 条）。

## 2026-10-03 · 打印排版紧凑化（网页端不受影响）

1. 打印省纸规则集中在 `extra.css` 末尾 `@media print` 块的「紧凑排布」小节：行距 1.4（网页仍 1.6）、段落/列表间距约减半、标题间距缩小、折叠块与提示框外边距 1.5625em→0.7em、MathJax 显示公式 1em→0.35em（带 !important 覆盖 MathJax 注入样式）、表格单元格与分隔线同步收紧。实测复变函数页从 14 页压到 10 页。调整打印密度只改这一节，不要动屏幕端样式。

## 2026-10-03 · 打印紧凑化二次加密 + 图片打印缩小（覆盖前一条的部分数值）

1. 当前生效的打印紧凑参数（`extra.css` @media print「紧凑排布」节）：行距 1.2、p 间距 0.28em、列表/引用/代码块 0.4em、li 0.16em、折叠块与提示框 0.3em、MathJax 显示公式 0.2em。上一条里 1.4/0.7em/0.35em 的数值已作废。
2. **图片打印缩小**：`.md-typeset img:not(.twemoji)` 打印时限宽至内容宽 30%（`max-width:30%` + `height:auto`，永不放大小图），独立成段的图片用 `p:has(> img:only-child)` 居中。网页端图片仍原尺寸。

## 2026-11-20 · Markdown 列表/图片渲染约定（Obsidian 笔记粘贴必读）

1. **列表前必须空行**：渲染器是 Python-Markdown，紧跟普通段落行的 `- `/`1. ` 列表不会渲染成列表，而是被并进段落原样显示" - "文字（2026-11-20《前进》页事故根因）。从 Obsidian 粘贴笔记时，段落与列表之间必须留空行，"作业：""后续："这类引导词之后也要空行。
2. **列表项后接图片/普通文字也要空行**，否则图片或文字会被吞进最后一个列表项；行尾单独一个 `- ` 的空列表项会渲染成孤立圆点，发布前删除（可全站扫 `^-\s*$`）。
3. **Obsidian 图片尺寸语法 `![|720x1076](url)` 不被 MkDocs 识别**：图片能显示但按原尺寸铺满、alt 残留"|720x1076"；站内写法是 `![](url){ width="720" }`（attr_list 为 Material 默认开启）。
4. Obsidian 保存会把文件行尾 CRLF 转成 LF（仓库本就混合行尾，无需统一）；脚本批量编辑 md 时按各文件实际行尾匹配，先断言匹配唯一再替换。

## 2026-12-14 · 课程页「讲义下载」区（智云课堂总结 PDF 托管 COS）

1. **位置与格式**：大二上（`class/sophomore-1/`）起有智云讲义的课程，课程页信息块分隔线 `---` 之下统一插「## 讲义下载」区：一行引用说明 + 按讲次升序的下载链接列表，链接文案 `第N讲 主题（YYYY-MM-DD）`，URL 指向 COS。没有讲义的课程页不加该区。
2. **PDF 一律托管腾讯云 COS，不进仓库**：键名 `pdf/<课程slug>/L<NN>_<YYYYMMDD>.pdf`（slug 与课程页文件名一致，如 `pdf/pde/L01_20261110.pdf`），与音频同理——约 240MB 的 93 份存量讲义进仓库会拖垮 git 历史与 Pages 带宽（2026-12-14 已全量上传图床桶并验证公有读 200）。下载链接是普通 `<a href>`，不受 CSP 限制，无需改 CSP。
3. **新增讲义的同步流程**：zdbk-zhiyun skill 每定稿一篇讲义并转出 PDF 后，按第 2 条键名上传 COS，再在对应课程页「讲义下载」列表末尾（保持讲次升序）追加一行链接；一般随下次网站推送一并发布，不必单独推送。

## 2026-12-14 · 补记：讲义同步已脚本化

1. 同日常驻脚本 `C:\Users\kevin\.agents\skills\zdbk-zhiyun\scripts\site_pdf_sync.py`：`python site_pdf_sync.py "<成品md或pdf>"` 一条命令完成 COS 上传（幂等）+ 课程页「讲义下载」按讲次升序插行（无该区自动新建）+ 仅 commit 该页（不推送）。上一节第 3 条的手动流程降级为脚本不可用时的兜底；课程→slug 映射在该脚本顶部维护，新学期开学先补映射。
