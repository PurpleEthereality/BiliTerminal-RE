# RE:哔哩终端 · 26.12 控制台反馈定案与修法（交付版）

本文件是 2026-12 这一批控制台反馈的**逐条定案表**，共 **34 条**，按「一条反馈一节」写完：
用户原话、判读、源码定位（文件与行号）、改法、明确不做什么、三级验证口径。
行号以 `zisekongling/main` @ `1fef8d4d` 为准，源码再动后行号会漂移，用文中的函数名/字符串重新定位。

## 怎么用这份文档

- **派单**：每节末尾有一张「派单卡」（`目标 / 状态 / 要碰的文件 / 禁止 / 验收 / 上手` 六行），整段交给子代理即可开工；要并行派单先看「并行派单与文件冲突」。
- **看图**：图片在 `assets/`，命名 `<小节代号>-<反馈号>.png`（如 `a1-476.png`），文档内用相对路径引用，整个文件夹拷走即可离线看。
- **状态**：只认「逐条状态」表。标「已定案」= 方案与用户谈定，可照着改；标「跳过 / 已结案」= 不占工时。
- **先读源码**：所有行号是快照，动手前按「源码定位」表复核；架构与坑点查 `docs/architecture-map.md`。
- **不要做的事**写在每节的「不做什么」里，那是上一轮讨论的结论，别重新发明。

## 分组总览

| 组 | 主题 | 条数 | 小节 | 一句话 |
| --- | --- | --- | --- | --- |
| A | 播放器 | 7 | A1、A2、A3、A4、A5、A6、A7 | 起播 / 横屏 / 按钮布局 / 进度 / 倍速 / 解码 / 短视频底栏 |
| B | 缓存 · 文件 · 本地视频 · 链接 | 5 | B1、B2、B3、B4、B5 | 缓存失败提醒 / 存储路径 / 本地视频入口 / 短链解析 |
| C | 界面外观：字号 · 行距 · 边距 · 布局 · 圆屏 | 7 | C1、C2、C3、C4、C5、C6、C7 | 纯视觉与排版的观感类问题 |
| D | 设置页与开关 | 6 | D1、D2、D3、D4、D5、D6 | 开关形态与过渡 / 设置项行为 |
| E | 内容过滤与互动行为 | 4 | E1、E2、E3、E4 | 屏蔽词 / 屏蔽作者 / 年份筛选 / 投币三连 |
| F | 账号 · 登录 · 消息 | 3 | F1、F2、F3 | 浏览器登录 / 玩具广场登录态 / 私信昵称 |
| G | 手势与缩放 | 1 | G1 | 双击缩放 / 单点触控设备 |
| H | 其他 | 1 | H1 | 结案类条目（无代码改动） |

同一主题的条目挨在一起，是为了**一张派单卡能顺手做完一类**：改播放器的只读 A 组，改外观的只读 C 组，互不干扰。

## 逐条状态

| 代号 | 反馈 | 结论 | 状态 | 原 § |
| --- | --- | --- | --- | --- |
| A1 | #476 后台播放视频时经常停止 | 补工程缺口 + 引导 + 可选无障碍服务 | 已定案（2026-12-07 验收通过） | §1 |
| A2 | #473 无法将视频切换到横屏 / 点横屏按钮没反应 | 兼容方案开箱可用：自动切纹理视图 + 文案 + 日志 | 已定案（2026-12-08 验收通过） | §6 |
| A3 | #453 播放器按钮布局在手錶上用不了（含睡眠定时 / 下载 / 跳过广告） | 列容量改为按实际可用高度算（超出的进「更多」）+ 单成员组直接显示按钮 + 下载随容量修好 + 跳过广告在无社区标注时提示一次 | 已定案（2026-12-08 验收通过） | §25 |
| A4 | #449 加个阻尼进度条，调进度更精准，且调整期间界面别自动隐藏 | 进度条拖动改平方阻尼（开关可关）+ 拖动期间不自动隐藏、松手立刻收起 + 横划调进度时底部中央「取消」胶囊（追加口径：取消只做横划） | 已定案（2026-12-08 验收通过） | §28 |
| A5 | #454 短视频不跟随解码方式设置 | 短视频选项表改读 `player_codec`（与长视频同口径）+ 硬解起播失败自动回落软解一次并提示；回退不写盘 | 已定案（2026-12-08 验收通过） | §24 |
| A6 | #489 两倍及以上时音画加速倍率不一致 | 认作随包 stock ijk 内核限制：`soundtouch` 只拉伸音轨，弱机画面跟不上（`framedrop` 已 4、硬解已默认）；应用层没有第二个旋钮，根治需重新自编内核。本轮不改代码，回评给「先 1.5x / 降清晰度」的缓解口径 | 已定案（2026-12-08，不修） | §33 |
| A7 | #458 短视频底部工具栏超出屏幕 | 底栏按钮行改 `match_parent` + 每颗 `0dp`/`weight=1`，间距 6→4dp，任何屏宽都落在屏内 | 已定案（2026-12-08 验收通过） | §21 |
| B1 | #468 可以给缓存失败加个提醒吗 | 失败走带声音/振动的高优先级通知 + 通知设置新增「缓存失败提示」开关（默认开）+ 缓存页入口显示失败数 + 两处静默分支补提示 | 已定案（2026-12-08 验收通过） | §13 |
| B2 | #450 缓存路径改废了，要默认缓存路径 | 设置项描述里显示「本机默认：…」（按 API 现算）+ 新增「恢复默认存储路径」按钮（写回默认值、清 active 记录、toast 回显） | 已定案（2026-12-08 验收通过） | §27 |
| B3 | #485 找不到「存储权限」、看不了本地视频 | 权限引导补应用详情页兜底 + 新增「本机视频」页（MediaStore 列表 + 系统选择器选片）+ 缓存页底栏第 4 枚按钮「本机」；不往清单加 `READ_MEDIA_VIDEO`，Android 13+ 只列本应用视频并在页内明示（#484 一并回答） | 已定案（2026-12-08） | §34 |
| B4 | #484 别的 App 下载的视频在哪看 | 与 B3 同一缺口（没有「不依赖全盘权限」的播放入口），按重复项结案；回评只需把 B3 的三条路讲清 | 已结案（2026-12-08 验收通过，重复项并入 B3） | §35 |
| B5 | #478 bili2233.cn 直链无法解析 | 动态路由 + 短链失败提示/日志 + 白名单补齐 + 异步跳转 context | 已定案（2026-12-08 验收通过） | §4 |
| C1 | #480 大 R 角挡住时间和左上角，要「只应用上边距」 | 界面边距拆成 横 / 上 / 下 三格 | 已定案（2026-12-07 验收通过） | §2 |
| C2 | #469 新版本字号太大显示重叠，经典行距与配色也不对 | 补回被 textViewStyle 压住的 61 处设计字号 + 次要行改回灰色 + 动作行改自适应高度 + 经典菜单改回纯文字居中 + 卡片底改回 #2A2A35；强调色保持 #FF6699 | 已定案（2026-12-08 验收通过） | §12 |
| C3 | #464 视频卡片标题行间距太大 | 六个文本样式脱离 Material3 角色（行高随字号）+ 新增「行距」两档设置 | 已定案（2026-12-08 验收通过） | §15 |
| C4 | #459 观看报告 / 反馈统计顶栏文字贴右 | 三个布局的 pageName 补 `layout_alignParentStart`，宽度改 `match_parent`（圆屏排版不变） | 已定案（2026-12-08 验收通过） | §20 |
| C5 | #456 反馈统计页标题位置不对 | 与 #459 同一缺陷同一文件（`pageName` 缺 `layout_alignParentStart`），由 C4 的四行属性一并修好，本条按重复项结案 | 已结案（2026-12-08 重复项，用户指定并入 #459） | §22 |
| C6 | #446 圆屏顶部的栏目应该移到中间 | 已修复（26.12.07 那版就修好了，用户回「正常了」）；本条只做回归记录，无新代码改动 | 已结案（2026-12-08，已修复） | §30 |
| C7 | #481 首页改成上图下标题的大图卡 | 新增「视频卡片样式」（大图 / 紧凑），全列表生效；档位数待用户细说 | 已定案（2026-12-08 验收通过） | §8 |
| D1 | #447 M3 开关一拨就整页重建，开关动画被吞 | 开关行的重建延到 280ms 之后（连点只排一次），尺寸沿用 D2 的 44×28dp | 已定案（2026-12-08 验收通过） | §29 |
| D2 | #455 M3 开关按钮太大 | 手表基准档覆盖 `mtrl_switch_track_width/height` 与 `mtrl_switch_thumb_size` 为 44/28/28dp（手机 ≥300dp 仍是 M3 标准 52/32/32） | 已定案（2026-12-08 验收通过） | §23 |
| D3 | #461 MD3 开关打开态太跳 | 轨道换 `colorPrimaryContainer`、滑块换 `colorOnPrimaryContainer`；不用 alpha（minSdk 19 不生效） | 已定案（2026-12-08 验收通过） | §18 |
| D4 | #471 开屏文字改了不生效，要确定与提行按钮 | 开屏文字改「导航行 + 编辑器页」：只有换行与确定，4 行 / 48 字上限，清空回默认 | 已定案（2026-12-08 验收通过） | §10 |
| D5 | #460 设置里加一键静音 | 「声音输出」三档（正常 / 仅蓝牙耳机 / 完全静音）+ 播放器软件增益与蓝牙判定分离 + 静音档通知走静默通道 | 已定案（2026-12-08 验收通过） | §19 |
| D6 | #452 玩具页禁用右划返回的设置项 | 新增 `TOY_NO_SWIPE`（默认 true）+ 设置页紧挨「禁用返回键」一行 + 门面 `toySwipeBackDisabled()`，私有玩具页据此 override `forceNoSwipeTheme` | 已定案（2026-12-08 验收通过） | §26 |
| E1 | #467 首页推荐加标题屏蔽词 | 本地屏蔽词表（SharedPreferences + JSON，上限 200）+ 命中标题即隐藏；作用推荐 / 热门 / 相关推荐 / 搜索；设置里新增子页管理 | 已定案（2026-12-08 验收通过） | §14 |
| E2 | #472 搜索结果 / 详情页无法屏蔽作者 | 搜索卡片补作者 mid + 搜索页长按屏蔽 + 搜索按名单过滤；详情页不做入口 | 已定案（2026-12-08 验收通过） | §9 |
| E3 | #462 空间投稿 / 历史记录按年份筛选 | 「排序」弹窗升级为「筛选」（排序 + 年份）+ 年份取自已加载条目 + 选老年份自动续翻 + 历史页用观看时间 | 已定案（2026-12-08 验收通过） | §17 |
| E4 | #470 投币报 34005，三连后重进图标仍灰 | 投币先补查真实状态 + 34005 就地记满点亮 + 三连按接口写回 stats + 专栏补 coin_limit；错误码表抽一处两边共用 | 已定案（2026-12-08 验收通过） | §11 |
| F1 | #488 加浏览器授权登录（账号密码 / 手机号 / 验证码 / 第三方） | 登录页加第 4 页「浏览器」→ 独立 Activity 用 WebView 打开官方登录页，读到 SESSDATA + DedeUserID 自动导入；第三方只认网页自带按钮，不做原生 SDK；代价是没有 refresh_token、只能用到自然过期（两条刷新链路已自动跳过这种账号） | 已定案（2026-12-08 验收通过） | §31 |
| F2 | #482 玩具广场里的玩具打开提示要登录 | 补 WebView Cookie 桥（公开侧）+ 入口日志；不拦不提示 | 已定案（2026-12-08 验收通过） | §7 |
| F3 | #490 私信页面名字凭空消失了？！ | 会话列表改成「名字独占一行 + 时间挪到第二行右侧」，名字与聊天页昵称都换 `MarqueeTextView`；新增开关 `private_msg_name_marquee`（默认开），关掉退回省略号，且仍受全局「文字跑马灯」约束 | 已定案（2026-12-08 验收通过） | §32 |
| G1 | #479 缩放会卡住 / 缩放不了 | 双击延迟判定 + 边界震动（可关）+ 起手门槛改相对值；#483 / #486 补充：「单点触控怎么放大」改成带序号的三步说明（放大按钮摆默认位置挂起，等 A3 的按钮布局落地再议） | 已定案（2026-12-07；补充 2026-12-08） | §3 |
| H1 | #463 纯赞美 | 无技术点，不改代码，工单结案 | 已结案（2026-12-08，用户指定） | §16 |

## 编号对照（旧 § → 新代号）

| 原 § | 反馈 | 新代号 |
| --- | --- | --- |
| §1 | #476 后台播放视频时经常停止 | A1 |
| §2 | #480 大 R 角挡住时间和左上角，想要「只应用上边距」 | C1 |
| §3 | #479 有的时候缩放会卡住，有的时候缩放不了，明明缩放功能是开着的 | G1 |
| §4 | #478 bili2233.cn 直链无法解析 | B5 |
| §6 | #473 无法将视频切换到横屏 / 点击横屏按钮后没有反应 | A2 |
| §7 | #482 玩具广场里的玩具大部分打开提示要登录使用 | F2 |
| §8 | #481 首页布局改成像小米手环 9 Pro 那样（上面大图、底下标题） | C7 |
| §9 | #472 搜索 / 详情页无法屏蔽作者 | E2 |
| §10 | #471 开屏文字改了不生效，建议加确定和提行按钮 | D4 |
| §11 | #470 投币报 34005，三连后重进图标仍是灰的 | E4 |
| §12 | #469 新版本字号太大显示重叠，经典样式下行距与配色也不对 | C2 |
| §13 | #468 可以给缓存失败加个提醒吗 | B1 |
| §14 | #467 首页推荐加标题/标签屏蔽词 | E1 |
| §15 | #464 视频卡片标题行间距太大 | C3 |
| §16 | #463 纯赞美，无技术点 | H1 |
| §17 | #462 空间投稿 / 历史记录按年份筛选 | E3 |
| §18 | #461 MD3 开关打开后太「跳」 | D3 |
| §19 | #460 设置里加一键静音，所有东西不发声 | D5 |
| §20 | #459 未开圆屏时，观看报告 / 反馈统计的顶栏贴在右上角 | C4 |
| §21 | #458 短视频底部工具栏超出屏幕范围 | A7 |
| §22 | #456 反馈统计页标题位置不对（重复项，并入 C4） | C5 |
| §23 | #455 M3 开关按钮太大 | D2 |
| §24 | #454 短视频不跟随「解码方式」设置 | A5 |
| §25 | #453 播放器按钮布局在手錶上用不了（含睡眠定时单成员组 / 下载 / 跳过广告） | A3 |
| §26 | #452 玩具页禁用右划返回的设置项 | D6 |
| §27 | #450 缓存路径被改废后怎么找回默认值 | B2 |
| §28 | #449 能不能添加阻尼进度条，调整进度可以精准很多，并且调整期间 UI 不自动隐藏 | A4 |
| §29 | #447 M3 开关一拨就整页重建，过渡动画被吞掉 | D1 |
| §30 | #446 圆屏顶部的栏目应该移到中间 | C6 |
| §31 | #488 希望加浏览器授权登录（账号密码 / 手机号 / 验证码 / 第三方） | F1 |
| §32 | #490 私信页面名字凭空消失 | F3 |
| §33 | #489 两倍及以上时音画加速倍率不一致 | A6 |
| §34 | #485 找不到「存储权限」、看不了本地视频 | B3 |
| §35 | #484 别的 App 下载的视频在哪看 | B4 |

> 旧稿 `docs/review/feedback-triage-2612.md` 保持原样，作为讨论流水（含 §5 空档与 #477 跳过记录）；本文件是它的重排版交付件。

## 口径

- 一条反馈一节，**每条都要单独验收**（用户说过「验收通过」才落笔），不合并成主题批次。
- 只写能落到源码的判断；注释与文档都可能过时，结论以当前代码为准。
- 「不做什么」是本节的一部分：把明确排除的选项与原因写下，避免下一轮重复讨论。
- 验证分三级：L0 静态（`./gradlew.bat :app:assembleDebug` + 相关单测）、L1 设备可观测（日志/控件树/
  文件）、L2 人工验收（看画面 / 听声音 / 判手感）。**没跑过的检查不许写成已通过。**
- 标了「待验收」的节 = 方案还在讨论，别照着改代码。
- 章节号与「进度」表序号一一对应（#477 已跳过，所以没有#477（旧第 5 节，已跳过））。

## 并行派单与文件冲突

同一张派单卡内部按「改法」顺序串行做。下面这些文件被**超过一节**点到，派活时把它们交给同一个人，或者排成前后两波，别两个人同时改同一个文件。计数是「正文里提到过」的口径，真要不要动以该节「源码定位」表为准。

| 文件 | 涉及小节 | 条数 |
| --- | --- | --- |
| `SettingsKeys.kt` | A1、A2、A4、A5、B1、B2、C1、C3、C6、C7、D4、D5、D6、F3、G1 | 15 |
| `PlayerActivity.kt` | A1、A2、A3、A4、A5、A6、D1、D5、D6、E4、G1 | 11 |
| `SettingGroupActivity.kt` | A2、B1、B2、C1、C3、C7、D1、D4、E1、E2、F3 | 11 |
| `BaseActivity.kt` | C1、C3、C4、C5、C6、D1、D6、F3 | 8 |
| `AndroidManifest.xml` | A1、A2、B3、B5、F1、G1 | 6 |
| `ShortVideoPlayerActivity.kt` | A5、A6、A7、D5、G1 | 5 |
| `AppearanceTree.kt` | C1、C3、C7、D4、F3 | 5 |
| `styles_m3_pages.xml` | C2、C3、D1、D2、D3 | 5 |
| `PlayerSettingsGroups.kt` | A1、A4、A5、G1 | 4 |
| `SharedPreferencesUtil.java` | A2、D4、F2、F3 | 4 |

剩下的文件各自只属于一节，可以放心并行：A 组（播放器）与 C 组（外观）碰的地方完全不重叠，两波同时开工最省时间。

## 组 A · 播放器

> 起播 / 横屏 / 按钮布局 / 进度 / 倍速 / 解码 / 短视频底栏。本组 7 条：A1 #476、A2 #473、A3 #453、A4 #449、A5 #454、A6 #489、A7 #458。

### A1 · #476 后台播放视频时经常停止

- 反馈：HUAWEI（HWGLL），26.12.07，品类 suggestion，正文「后台播放视频时经常停止，建议增加后台保活策略」。
- 对话要点：维护者先让用户「打开通知权限后打开后台通知播放条和后台/息屏播放这两个按钮」→ 用户回
  「没用，播了 3 分钟又自动停止进程了」→ 维护者「我再优化一下吧」→ 用户「可不可以用无障碍权限来
  保活？我手表上的无障碍管理器能保活」→ 维护者「可以，我试试无障碍服务」。
- 定案（2026-12-07 用户选择）：**做内置无障碍保活服务**（默认关，只提示引导），工程缺口四项全做；
  不做「把播放核心搬进 Service」。

![A1 · #476 图示](assets/a1-476.png)

#### 判读

「播了 3 分钟又自动停止进程」不是本应用主动停止，而是**播放器进程被 ROM 掐掉**。关键事实是：
视频解码与播放都在 `PlayerActivity` 里，`PlaybackService` 只做「前台服务 + 通知栏遥控」，
拿到的播放页引用是弱引用（`PlaybackService.kt:334` 的 `player() = playerRef?.get()`）。所以
无论服务怎样保活，进程一死播放就没了——保活的实际目标只能是「降低进程被掐的概率 + 让用户看得懂
发生了什么」，而不是「服务侧续播」。

#### 源码定位

| 事实 | 位置 |
| --- | --- |
| 前台服务声明与类型（已齐备，无需补） | `app/src/main/AndroidManifest.xml:87-88`（`android:foregroundServiceType="mediaPlayback"`） |
| 相关权限（已齐备） | `app/src/main/AndroidManifest.xml:28-32`（POST_NOTIFICATIONS / FOREGROUND_SERVICE / FOREGROUND_SERVICE_MEDIA_PLAYBACK）、`:39`（WAKE_LOCK） |
| 服务启动入口，唯一调用点是 `PlayerActivity.onPause` | `app/src/main/java/com/RobinNotBad/BiliClient/service/PlaybackService.kt:149`、`activity/player/PlayerActivity.kt:6330` |
| 启动命令与自恢复策略 | `PlaybackService.kt:278-310`（三条退出路径都是 `return START_NOT_STICKY`：`:286` `:294` `:309`） |
| 从最近任务划掉即自尽 | `PlaybackService.kt:312-317`（`onTaskRemoved` 里 `stopSelf()`） |
| 进前台与失败兜底 | `PlaybackService.kt:369-392`（失败只记日志并返回 false，不抛给用户） |
| 唤醒锁按「服务活着且在播」持有 | `PlaybackService.kt:425-431`、`util/PlaybackWakeLockPolicy.kt:16` |
| 后台播放开关（默认 false） | `player/PlayerSettingsGroups.kt:211-212`（`SettingsKeys.PLAYER_BACKGROUND`） |
| 「后台播放通知条」开关（默认 true） | `player/PlayerSettingsGroups.kt:215-217`（`SettingsKeys.PLAYBACK_NOTIFICATION`，键定义在 `util/SettingsKeys.kt:377`） |
| 退后台三态决策 | `util/PlaybackNotificationPolicy.kt:50-59` |
| 通知渠道「后台播放」 | `PlaybackService.kt:260` |
| 通知权限检查现成写法（可复用） | `activity/video/info/DownloadNotificationGate.kt:23`、`:48`、`:63`、`:71`；`util/MsgNotifier.kt:61`（`areNotificationsEnabled()`） |
| SDK 口径（决定要不要运行时申请通知权限） | `app/build.gradle:60`（compileSdk 34）、`:86`（minSdk 19）、`:87`（targetSdk 34） |

#### 改法

1. **开「后台/熄屏继续播放」时自查通知权限**。挂在 `PlayerSettingsGroups.kt:211-212` 那个开关的回调上
   （开关写在 `SettingsKeys.PLAYER_BACKGROUND`）：打开时先查 `NotificationManagerCompat.areNotificationsEnabled()`
   与（33+）`ContextCompat.checkSelfPermission(POST_NOTIFICATIONS)`，缺了就按 `DownloadNotificationGate.kt:48-71`
   那套写法当场申请，拒绝则用 `MsgUtil.showMsg` 提示去系统设置里开。**不阻塞开关本身**：开关照常置位，
   提示只说明「没有通知就看不到播放条、也没法从通知栏恢复」。
2. **首次开启时弹一次「电池优化 + 自启动」白名单引导**。新增 `util/PlaybackKeepAliveGuide.kt`：
   - 判定用 `PowerManager.isIgnoringBatteryOptimizations(packageName)`（API 23+），已放行则不再提示；
   - 跳转优先 `ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`（清单需补 `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`
     权限，属安全敏感项，改动要在 `docs/agents/security.md` 里记一句理由），不可用时回落
     `ACTION_IGNORE_BATTERY_OPTIMIZATION_SETTINGS`；
   - 厂商「自启动/后台活动」没有标准 Intent，只给文案（HUAWEI 应用启动管理、OPPO 允许后台活动、小米自启动）；
   - 只弹一次：`SharedPreferencesUtil` 存 `playback_keepalive_guide_shown`，且仅当开关第一次被打开时弹。
3. **后台播放被掐断后给可见提示**。`PlaybackService` 的每秒 tick（`startUpdateTimer()`，`PlaybackService.kt:433`
   起）在「服务活着 + 确实在播」时把活命标记写盘（键 `playback_alive_marker`，值为时间戳），
   正常结束路径（`onDestroy`，`PlaybackService.kt:319-332`）清掉标记。`PlayerActivity` 回到前台时发现
   标记残留 → 提示「上次后台播放被系统中断」。**这是启发式**：进程被 SIGKILL 时来不及清标记，所以
   标记残留才代表异常；文档、代码注释与回评话术都要如实说明这条局限，不许写成「能准确记录中断原因」。
4. **`START_NOT_STICKY` → `START_STICKY`**（`PlaybackService.kt:286` `:294` `:309`）。收益有限但用户要求做：
   进程被回收后系统会尝试重建服务，而重建时 `player()` 为 null，定时器一秒内就 `stopSelf()`
   （`PlaybackService.kt:443-444` 的收尾分支），不会留下空转的服务。改完要在注释里写清这个「收益有限」
   的判断，避免以后有人以为靠它就能续播。
5. **新增内置无障碍保活服务**（默认关，只在需要时引导用户去开）：
   - `service/PlaybackKeepAliveAccessibilityService.kt`：继承 `AccessibilityService`，`onAccessibilityEvent` /
     `onInterrupt` 空实现（只借系统把本进程列为「无障碍服务宿主」的提升，不读任何界面内容，
     `canRetrieveWindowContent="false"`）；
   - `app/src/main/res/xml/playback_keepalive_accessibility.xml`：事件类型只留
     `typeWindowStateChanged`，`feedbackType` 不设、`notificationTimeout` 给个大值，减少唤醒；
   - 清单声明 `android:exported="true"` + `android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"`
     ＋ `BIND_ACCESSIBILITY_SERVICE` 的 intent-filter。**这是「Release 包只有 3 个导出组件」红线的新增例外**
     （2026-12-07 用户批准），必须在 `docs/agents/security.md` 补一条理由：无障碍服务被系统绑定，
     该权限是签名级保护，外部应用无法直接拉起；
   - 是否已启用用 `Settings.Secure.getString(ENABLED_ACCESSIBILITY_SERVICES)` 判包含关系，未启用时用
     `ACTION_ACCESSIBILITY_SETTINGS` 引导；**从不自动开启**，也不在未开启时反复提示（同一进程只提示一次）。

#### 不做什么

- 不把播放核心（ExoPlayer 与其状态）搬进 `PlaybackService`——那是「服务侧真续播」的工程，跨到 #345
  「没有后台听声音的功能」，本轮不做。
- 不改 `PlaybackWakeLockPolicy.shouldHold` 的判据（2026-11-29 已拍板：服务活着且在播才持锁）。
- 不改 `onTaskRemoved` 的 `stopSelf()`：用户主动划掉任务就是要停，这里不能保活。

#### 验证

- L0：`./gradlew.bat :app:testStandardDebugUnitTest` + `./gradlew.bat :app:assembleDebug`；新增
  `PlaybackKeepAliveGuide` 的纯函数单测（是否该提示、提示过没有、是否已在白名单）。
- L1：Debug 包装机，开后台播放后退桌面，`adb logcat` 里确认 `PlaybackService.enterForeground` 成功、
  活命标记按秒写盘、`stop` 后标记被清；再用 `adb shell am force-stop` 模拟被掐，回到播放页应出现提示。
- L2（交人工）：OPPO / HUAWEI 真机息屏播放 10 分钟以上不复停；开了无障碍保活后同样测一遍。

#### 回评话术

> 后台播放被系统掐断这件事，这版做了三件事：一是开「后台/熄屏继续播放」时会帮你检查通知权限，
> 没有就当场申请；二是第一次打开会引导你把本应用加进电池优化白名单和自启动白名单（这两项是手表
> 系统掐后台的主因）；三是如果你愿意，可以在系统设置里启用本应用的「后台播放保活」无障碍服务，
> 进一步提高进程优先级。它只是提升优先级，不是绝对保活，这一点得说清楚。

#### 派单卡 A1

```text
目标：#476 后台播放视频时经常停止
状态：已定案，可直接开工（已定案 · 2026-12-07 验收通过）
要碰的文件：PlaybackService.kt:334、AndroidManifest.xml:87-88、AndroidManifest.xml:28-32、PlaybackService.kt:149、PlayerActivity.kt:6330、PlaybackService.kt:278-310、PlaybackService.kt:312-317、PlaybackService.kt:369-392、PlaybackService.kt:425-431、PlaybackWakeLockPolicy.kt:16
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### A2 · #473 无法将视频切换到横屏 / 点击横屏按钮后没有反应

- 反馈：Spreadtrum `s870_v`，sdk 19（Android 4.4.2，armv7a），26.12.07（`version_code=26120701`），
  品类 bug，正文「无法将视频切换到横屏」「点击横屏按钮后没有反应」。
- 日志：只有 SponsorBlock 与高能进度条两条 `SSLHandshakeException … sslv3 alert handshake failure`——
  4.4 的 TLS 栈连不上现在的 CDN，属另一件事；**没有任何旋屏相关行**（点按钮只写了
  `Logu.v("点击旋转按钮")`，`PlayerActivity.kt:6940`，v 级在默认档位不落盘）。
- 维护者回复（公告 921）：「打开播放器旋屏兼容方案这个设置试试，去设置里搜索」。
- 定案（2026-12-08 验收通过）：
  - 方向取值**不动**：验收卡上选的是「不动这个」，`SCREEN_ORIENTATION_SENSOR_LANDSCAPE`
    （`PlayerActivity.kt:1610` / `:3779` / `:6943`）三处保持现状。
  - 修复走**软件旋屏这条开箱可用**：开启兼容方案但当前是表面视图时，提示 + 直接把「显示方式」
    改写为纹理视图；说明文案补前置条件；点旋转补结构化日志。

![A2 · #473 图示](assets/a2-473.png)

#### 判读

三条事实叠在一起才是「点了没反应」：

1. **按钮请求的是「跟随传感器的横屏」，不是「横屏」**。`PlayerActivity.kt:6943` 取
   `ActivityInfo.SCREEN_ORIENTATION_SENSOR_LANDSCAPE`：这个值的语义是「横屏，但左右由设备方向
   传感器决定」，系统还要看「自动旋转」开关。廉价手表上传感器不可靠、系统常把自动旋转锁死，
   这种请求会被系统直接忽略——界面一动不动，用户看到的就是「没反应」。同一取值还出现在
   `PlayerActivity.kt:1610`（按默认横屏进页面）与 `:3779`（「按视频分辨率」自动横屏），三处一起哑。
2. **维护者给的解法有隐形前置**。软件旋屏把根布局整体旋转 90°（`PlayerActivity.kt:5796`
   `rootLayout.rotation = 90f`），但 **SurfaceView 的画面画在独立图层上，不跟随父布局的旋转变换**，
   只有 TextureView（`PlayerActivity.kt:5797-5802` 对纹理层单独处理）才转得动。所以
   `PlayerActivity.kt:5751-5752` 在非纹理视图时只弹一句「请切换为TextureView才能支持软件旋屏！」，
   画面照旧不动。
3. **这个前置没写进任何用户能看到的地方**。设置项说明 `res/values/strings.xml:1119` 只讲了
   「极少数手表（如小米手表）显示不全」，没提「显示方式必须是纹理视图」；提示语本身还是硬编码中文
   （`PlayerActivity.kt:5752`，与「用户可见文案进 `strings.xml`」的约定不符）。

一条反向佐证：4.4 上「显示方式」默认**就是**纹理视图（`player/PlayerDisplayModePolicy.kt:34` 的
`sdkInt < 26` 分支），所以 `s870_v` 只要没手动选过表面视图，兼容方案本该开箱能用。用户仍然
「没反应」，说明当时多半**没开**那个开关，撞上的就是第 1 条的死路——这也是把「引导 + 让兼容方案
一次点通」当作本轮修法的原因。

#### 源码定位

| 事实 | 位置 |
| --- | --- |
| 旋转按钮：翻状态后按开关分流 | `activity/player/PlayerActivity.kt:6939-6945` |
| ↑ 无兼容方案时请求 `SENSOR_LANDSCAPE` / `PORTRAIT` | `PlayerActivity.kt:6943`、`:6944` |
| 同一取值的另两处（默认横屏进页面 / 按分辨率自动横屏） | `PlayerActivity.kt:1610`、`:3779` |
| 兼容方案开启时走软件旋屏 | `PlayerActivity.kt:6942` → `:5745-5755` |
| 非纹理视图时只弹一句提示（硬编码） | `PlayerActivity.kt:5751-5752` |
| 软件旋屏只对纹理层有效 | `PlayerActivity.kt:5787-5803`（`:5796` 根布局旋转，`:5797-5802` 纹理层） |
| 「显示方式」解析（字符串存档，sdk<26 默认纹理视图） | `player/PlayerDisplayModePolicy.kt:45-54`、`:34`、`:22` |
| 「显示方式」存档键 / 规范取值 / 写回 | `util/SettingsKeys.kt:386`、`PlayerDisplayModePolicy.kt:22`、`:58` |
| 存档写入 API | `util/SharedPreferencesUtil.java:186`（`putString`）、`:349`（`putStringSync`） |
| 兼容方案开关与说明 | `activity/settings/SettingGroupActivity.kt:1150-1151`、`res/values/strings.xml:1119` |
| 文案映射 | `activity/settings/SettingText.kt:55`、`:217` |
| 播放页清单（`configChanges` 含 orientation，不重建；无方向锁） | `app/src/main/AndroidManifest.xml:325-330` |
| 建控件时按存档选纹理/表面视图 | `PlayerActivity.kt:6926-6937` |

#### 改法

1. **软件旋屏缺前置时自动补齐**（主改动）。`PlayerActivity.kt:5745-5755` 的 `softwareRotate()`：
   在 `if (!usesTextureView())` 分支里，除了提示之外把「显示方式」直接写成纹理视图——
   `SharedPreferencesUtil.putString(SettingsKeys.PLAYER_DISPLAY, PlayerDisplayModePolicy.valueOf(true))`
   （取值口径见 `player/PlayerDisplayModePolicy.kt:58`），提示改成「已切换为纹理视图，重新进入播放器生效」。
   不在播放中重建控件：换渲染控件等于换 surface，必然黑屏或闪断，交给下次进页面
   （`PlayerActivity.kt:6926-6937` 建控件时按新存档走）。
2. **文案**：`res/values/strings.xml:1119` 的 `desc_player_rotate_software` 补前置条件与代价（需要
   「显示方式」为纹理视图；用表面视图时画面不会跟着转；开启后点旋转会自动把显示方式改成纹理视图）。
   新增提示语 key 放 `strings.xml`，`PlayerActivity.kt:5752` 改读它；既有的 `SettingText.kt:55`/`:217`
   是设置项标题与说明，不受影响。
3. **日志**：把 `PlayerActivity.kt:6940` 的 `Logu.v("点击旋转按钮")` 换成 `Logu.d("screen", …)`，一行写全：
   目标方向、兼容方案开关、`usesTextureView()`、点击后的 `requestedOrientation`、
   `resources.configuration.orientation`、`windowManager.defaultDisplay.rotation`、
   `packageManager.hasSystemFeature(PackageManager.FEATURE_SENSOR_ACCELEROMETER)`（只查系统特性，
   不注册传感器监听——本工程目前没有任何传感器代码，不为此引入）。
4. **纯函数 + 单测**：新增 `player/PlayerSoftwareRotatePolicy.kt`，把「开了兼容方案但当前不是纹理视图」
   这个判定从 Activity 里拿出来（形如 `needsTextureViewSwitch(enabled, useTextureView)`），
   `PlayerActivity.kt:5745-5755` 调它，单测覆盖「开关关闭 / 已是纹理视图 / 需要切换」三种组合。

#### 不做什么

- **不改 `SCREEN_ORIENTATION_SENSOR_LANDSCAPE`**（`PlayerActivity.kt:1610` / `:3779` / `:6943`）：
  用户验收卡上选「不动这个」。将来若要改，必须连同「横屏后左右是否跟随手腕」一起定。
- 不在播放中重建视频控件来换渲染方式（会黑屏或闪断），只写存档、下次进页面生效。
- 不为这条引入传感器监听或「设备是否支持横屏」探测：`SENSOR_LANDSCAPE` 为何在本机不生效，
  应用侧没有可靠判据，宁可用软件旋屏绕开。
- 不碰「玩家界面横屏」总闸 `ui_landscape`（`PlayerActivity.kt:6470`）——那是 #453 的口径，另案。

#### 验证

- L0：`./gradlew.bat :app:testStandardDebugUnitTest`（`PlayerSoftwareRotatePolicyTest` 新增 3-4 例）+
  `./gradlew.bat :app:assembleDebug`。
- L1（Debug 包 + `adb`，模拟器可完成；API 26+ 默认就是表面视图，正好能复现）：
  1. 开「播放器旋屏兼容方案」，把「显示方式」选成**表面视图** → 进播放页点旋转 → 日志有新的
     `screen` 行、弹出「已切换为纹理视图…」、`player_display` 存档变成 `TextureView`；
  2. 退出重进播放页 → 点旋转 → 画面整体转 90°（截图可判）；
  3. 把「显示方式」改回纹理视图再点一次 → 不再弹提示、直接转（回归检查）。
- L2（人工，交用户/维护者）：`s870_v`（Android 4.4.2）上开兼容方案后点旋转能横过来；不开兼容方案
  时仍无反应的现状如实告知。台账 `docs/review/fix-progress.md` 记「未验证（L2）：4.4.2 真机软件旋屏」。

#### 回评话术

> 横屏点不动，是因为按钮请求的是「跟随传感器的横屏」，手表把自动旋转锁掉时系统就不理这次请求。
> 你开的「播放器旋屏兼容方案」方向是对的：这条路不经过系统旋转，但它要求「显示方式」是纹理视图，
> 否则只有一句提示、画面不动。这次改成：开了兼容方案后点旋转，如果当前是表面视图，会直接把显示方式
> 切到纹理视图并提示重进播放器，之后就能横过来；设置项说明里也补上了这个前置条件。

#### 派单卡 A2

```text
目标：#473 无法将视频切换到横屏 / 点击横屏按钮后没有反应
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：PlayerActivity.kt:6940、PlayerActivity.kt:1610、PlayerActivity.kt:6943、PlayerActivity.kt:5796、PlayerActivity.kt:5797-5802、PlayerActivity.kt:5751-5752、PlayerActivity.kt:5752、PlayerDisplayModePolicy.kt:34、PlayerActivity.kt:6939-6945、PlayerActivity.kt:6942
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### A3 · #453 播放器按钮布局在手錶上用不了（含睡眠定时单成员组 / 下载 / 跳过广告）

![A3 · #453 图示](assets/a3-453.png)

反馈设备 3gtc G79、sdk 25、26.12.07，同一个工单里连着报了四件事（用户原话，错别字照录）：

> 建议加上一个听视频或者是视频界面的定时暂停方便晚上拿来当 MP3用
> 我改了一下，如果在一个组里只加一个睡眠定时，那那个组就会变成棍木如果只加一个睡眠镜时那还是变成棍木
> 那个修改播放器页面还是有问题虽然说是有新功能但是不显示……播放器的就是在看视频的时候，顶上的标题和底下的按钮也会挡住你在右边设置的一组按钮所以说还是只能固定一侧，最多加三个按钮吧
> 并且下载也用不了根本不显示就这些实验功能，基本没有几个能生效的……跳过广告也是跳过不了

#### 判读（一条主因，三条连带）

1. **主因：列容量是写死的常量，与屏幕高度无关。** 左右两列各 5 格、底部两侧各 3 格（`PlayerUiLayout.Region`），格子 28dp（左右）/ 32×37dp（底部）也是常量。手表中间那条可用高度只放得下约 3 格，多出来的格子被顶部标题栏与底部控制栏压住——表现就是用户说的「加了不显示、也点不到」，所以下载按钮也跟着「不显示」。
2. **单成员组看着像一条空棍**：组在播放页渲染成一个「更多」格，展开条里只放一颗按钮，横向一条窄条看着就是个空壳。
3. **下载按钮**与第 1 条同源：它没有单独的显隐 bug，是格子被压到屏幕外。
4. **跳过广告**是另一回事：广告片段来自社区标注（SponsorBlock），没有标注就没有片段可跳，按钮点了当然没反应——维护者当时也是这么解释的，这条只补提示，不改匹配算法。

#### 源码定位

| 环节 | 文件:行 | 现状 |
| --- | --- | --- |
| 容量常量 | `app/src/main/java/com/RobinNotBad/BiliClient/player/PlayerUiLayout.kt:56-60` | `enum class Region(val capacity: Int)`：`LEFT(5)` `RIGHT(5)` `BOTTOM_LEFT(3)` `BOTTOM_RIGHT(3)`，与屏幕尺寸无关 |
| 容量用点 | `app/src/main/java/com/RobinNotBad/BiliClient/player/PlayerUiLayout.kt:114` / `:227-230` | `isFull()` 判满；`sanitize` 时 `take(Region.*.capacity)`，超出的槽位直接被截掉 |
| 渲染裁剪 | `app/src/main/java/com/RobinNotBad/BiliClient/player/PlayerButtonSlots.kt:128-150` | `render()` 里 `if (index >= regionKey.capacity) break` —— 多出来的槽位连 View 都不建 |
| 格子尺寸 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/player/PlayerActivity.kt:2023-2045` | 左右列 `28f, 28f`；底部 `32f, 37f`；注释 `:2024` 写明「与 11.02 一致」 |
| 顶部标题栏 | `app/src/main/res/layout/activity_player.xml:169-175` | `@+id/top`，`layout_height="wrap_content"`、`layout_alignParentTop` |
| 底部控制栏 | `app/src/main/res/layout/activity_player.xml:213-221` | `@+id/bottom_control`，`wrap_content`、`layout_alignParentBottom` |
| 右列容器 | `app/src/main/res/layout/activity_player.xml:368-374` | `@+id/right_column_slots`，`wrap_content` + `gravity="center"`，垂直居中在父容器里 |
| 左列容器 | `app/src/main/res/layout/activity_player.xml:1326-1331` | `@+id/left_column_slots`，同上（外层 `:1319-1324` 是 `centerVertical`） |
| 组格渲染 | `app/src/main/java/com/RobinNotBad/BiliClient/player/PlayerButtonSlots.kt:299-320` / `:322-349` | `moreButton()` 建「更多」格；`toggleGroup()` 把成员搬进同侧展开条 |
| 空组格判定 | `app/src/main/java/com/RobinNotBad/BiliClient/player/PlayerButtonSlots.kt:177-191` | `refreshEmptyGroups()` 只在「组内没有一个可见按钮」时藏格——单成员组不命中，照样显示 |
| 收纳内容来源 | `app/src/main/java/com/RobinNotBad/BiliClient/player/PlayerButtonSlots.kt:152-161` | `overflowKeys()`：没摆进任何槽位、且还有真身的按钮 |
| 设置页标题 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/settings/SettingPlayerUiActivity.kt:122-138` | 区标题走 `R.string.setting_player_ui_region_title`，容量参数就是硬编码的 `region.capacity` |
| 睡眠定时按钮 | `app/src/main/java/com/RobinNotBad/BiliClient/player/PlayerButtons.kt:63` / `:146` | `SLEEP_TIMER = "sleep_timer"`，图标 `R.drawable.icon_time` |
| 睡眠定时实现 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/player/PlayerActivity.kt:2992-3030` | 卡片 + 定时任务，已实现（26.11.15），不需要新做 |
| 广告片段状态机 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/player/PlayerActivity.kt:1214-1219` / `:7371-7428` | 广告片段来自社区标注，`skipDecider.segments` 为空时不会有任何可跳区间 |

#### 改法（用户定三条：按屏高算格数 / 单成员组直接显示按钮 / 下载随主因修 + 广告只补提示）

1. **容量抽成纯函数**（`PlayerUiLayout.kt`，紧跟 `:56-60` 的枚举）：新增

```kotlin
/** 这台机器上这个区实际能放几格：硬上限与「按可用尺寸算出来的」取小，至少 1 格。 */
fun capacityFor(region: Region, availableDp: Float, cellDp: Float): Int {
    if (cellDp <= 0f) return region.capacity
    val fits = floor(availableDp / cellDp).toInt()
    return fits.coerceIn(1, region.capacity)
}
```

   左右两列按高度算（`availableDp` = 屏高 − 顶部标题栏 − 底部控制栏 − 上下各 8dp），底部两区按宽度算（`availableDp` = (屏宽 − 中间播放键) / 2 × 0.9）。两者都遵守「不超过原来的硬上限」，所以手机 / 平板行为不变。
2. **播放页测一次真实高度**（`PlayerActivity.kt:2023-2045` 绑定之后、`applyPlayerButtonLayout()` 之前）：`top.height`、`bottom_control.height` 都是 `wrap_content`（`activity_player.xml:169-175` / `:213-221`），首帧可能是 0，所以在 `button_pool.post { }` 里读一次，读到有效值（两个都大于 0）才算数，把结果按区写进 `SharedPreferencesUtil`（键 `player_ui_cap_<region>`），然后重摆一次；用一个 `capacityResolved` 布尔挡住重复重摆。这一步**不回到 26.11.08 撤掉的那套**（`PlayerButtonSlots.kt:120-127`）：被撤掉的是「量完容器高度再把格子放大」，这里格子仍是 28dp / 32×37dp，只改「这个区放几格」。
3. **render 用算出来的容量裁剪**（`PlayerButtonSlots.kt:135`）：`if (index >= capacity) break` 改成读 `effectiveCapacity(regionKey)`；被裁掉的槽位**不丢数据**——它们本来就在 `PlayerUiLayout` 里，`overflowKeys()`（`:152-161`）会自然把它们收进收纳格，用户点「更多」还能用。
4. **设置页显示真实容量**（`SettingPlayerUiActivity.kt:122-138`）：区标题的容量参数从 `region.capacity` 改成「读缓存，没有缓存时回落到 3」，并给被裁掉的槽位行补一句「本机放不下，已收进「更多」」。设置页不去自己量屏——两边共用一个数字，避免设置页说 5、播放页只放 3。
5. **单成员组直接显示按钮**（`PlayerButtonSlots.kt:138-145`）：`Slot.Group` 且 `keys.size == 1` 时走 `placeButton(region, regionKey, keys.first())`，不再建「更多」格；数据层不变（存档里仍是组），所以不需要迁移。设置页的组行描述补一句「只有一个成员时，播放页直接显示它」。
6. **下载按钮**：不做专门逻辑，第 1 条的容量修好后它就能显示；顺手在 `PlayerButtonSlots` 的 `placeButton` 里补一条 `Logu.d("slots", "place $key")`，以后再有「不显示」能直接看日志定位。
7. **跳过广告提示**（`PlayerActivity.kt:7371-7428` 附近）：起播 5 秒后，若用户开了跳过广告、而 `skipDecider.segments.isEmpty()`，弹一次轻提示「本条没有社区标注的广告点，跳不过属正常」。每条视频只提示一次，同一 P 内不重复。

#### 不做什么

- **不恢复「按容器高度放大格子」**：那是 26.11.08 被真机否掉的方案（`PlayerButtonSlots.kt:120-127` 记了原因），本次只改格数，不改格子尺寸。
- **不改 `PLAYER_UI_LAYOUT` 的存档格式**：单成员组在渲染层折叠，JSON 结构不动，老存档照读。
- **不改 SponsorBlock 的匹配与数据源**：跳不过的根因是没人标注，改算法只会把「没有片段」变成「错误片段」。
- **不给底部两区硬加新格子**：它们受宽度限制，容量公式会自己算出来；手机上一格都不少（`capacityFor` 上限仍是 3）。
- **不动睡眠定时本身**（`PlayerActivity.kt:2992-3030`）：它已经能用，这次只解决「放进组里看不见」。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug`；新增 `capacityFor` 的 JVM 单测（屏高 215dp→3、300dp→5、屏高 60dp→1，cellDp ≤ 0 时回落硬上限）。
- **L1 设备可观测**：`adb logcat -s slots` 应看到每格 `place <key>`；把右侧布局存成 5 格后进播放页，`uiautomator dump` 读 `right_column_slots` 的 bounds 应完全落在 `top` 与 `bottom_control` 之间，且第 4/5 格不再出现（进了「更多」）；点「更多」后展开条里能找到它们。
- **L2 人工验收**：G79 上按用户原话场景复现一遍——右列加 5 个按钮 + 一个只含「睡眠定时」的组，确认①一个格子都不被标题/底栏压住 ②睡眠定时直接是那颗按钮、不用点「更多」 ③下载按钮能看见能点；正常手表（OPPO Watch 2）上确认按钮数量与位置没有变化。

#### 回评话术

> 三件事分开说：
> 一、播放器右边那列「加了不显示」是真 bug——格子数是写死的 5 格，没算手表屏幕只剩多高，多出来的被标题栏和底栏压住了，下载按钮也是被压在下面就看不见。现在格数按你这台机器实际能放几格来算，放不下的自动收进「更多」，一个都不丢。
> 二、只放一个睡眠定时的组，以前会多一层「更多」，看着像一条空棍；现在只有一个成员就直接显示那颗按钮。
> 三、跳过广告跳不过是因为这条视频没有社区标注的广告点，不是按钮坏了——以后遇到会在起播时提示一句，不让你以为是功能失效。

#### 派单卡 A3

```text
目标：#453 播放器按钮布局在手錶上用不了（含睡眠定时单成员组 / 下载 / 跳过广告）
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：PlayerUiLayout.kt:56-60、PlayerUiLayout.kt:114、PlayerButtonSlots.kt:128-150、PlayerActivity.kt:2023-2045、activity_player.xml:169-175、activity_player.xml:213-221、activity_player.xml:368-374、activity_player.xml:1326-1331、PlayerButtonSlots.kt:299-320、PlayerButtonSlots.kt:177-191
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### A4 · #449 能不能添加阻尼进度条，调整进度可以精准很多，并且调整期间 UI 不自动隐藏

![A4 · #449 图示](assets/a4-449.png)
![A4 · #449 附图](assets/a4-449-1.png)

反馈设备：OPPO OWW251、sdk 30、26.12.07、suggestion。原文：

> 能不能添加一个阻尼进度条，调整进度可以精准很多，并且调整期间ui不会自动隐蔽打断调整

维护者回「可以的」。用户在方案讨论时又追加了一条：

> 以及加上取消滑动进度条的区间

#### 判读

1. **精度不是手感问题，是映射方式问题**：进度条与弧都按手指的绝对位置算进度，手指落在哪、进度就在哪。手表 1 小时视频，整片被摊在一条 264dp 的弧上（半径 108dp × 140° = 264dp），平均 **13.6 秒/dp**；方屏轨道（233dp 参考宽 − 左右 padding 28dp ≈ 205dp）约 **17.6 秒/dp**。想调 3 秒要挪 0.2dp，不到一个像素——屏幕上没有可操作性。
2. **打断是真 bug**：拖动开始时（`PlayerActivity.kt:7090-7093`）只置了 `isSeeking` 与预览，**没有取消 `hidecon`**；4 秒一到 `hidecon`（`:2532-2571`）在经典界面分支把 `seekbar_progress` 直接 `View.GONE`（`:2550`）——触摸流被切断，`onStopTrackingTouch` 再也不回调，`isSeeking` 永远停在 true，进度文字也停在原处。用户看到的「调整到一半自己收起来、然后不动了」就是这三件事叠在一起。
3. **现网只有经典界面这一条路**：新版播放界面的总闸 `player/PlayerUiSwitch.kt:21` `EXPERIMENT_ENABLED = false`，所以 `newPlayerUi == null`、`PlayerArcProgressView` 那条弧的拖动链路**不可达**。本次不碰它，只留挂点（见「不做什么」）。
4. **圆屏也走同一根进度条**：经典界面下圆屏没把 `seekbar_progress` 藏掉（只有新版控制层才藏它改画弧），所以改这一处两屏形都受益。

#### 源码定位

| 环节 | 文件:行 | 现状 |
| --- | --- | --- |
| 进度条控件 | `app/src/main/res/layout/activity_player.xml:229-240` | `HighEnergyProgressBar` id `videoprogress`，`match_parent` × 20dp，`paddingStart/End = 14dp`，`thumbOffset = 8dp` |
| 底栏容器 | `app/src/main/res/layout/activity_player.xml:213-221` | ```+id/bottom_control`，`layout_alignParentBottom`；取消胶囊加在它之后、同一层 |
| 拖动监听 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/player/PlayerActivity.kt:7079-7107` | `initSeekbars()` 里的 `OnSeekBarChangeListener` |
| 拖动开始 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/player/PlayerActivity.kt:7090-7093` | 只置 `isSeeking = true` + `setSeekPreview(true, …)`，没取消 `hidecon` |
| 松手 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/player/PlayerActivity.kt:7095-7106` | `seekToVideo(progress)` + `autohideReset()` |
| 自动隐藏 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/player/PlayerActivity.kt:2532-2571` | `hidecon`；`:2550` 把 `seekbar_progress` 置 GONE |
| 重新计时 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/player/PlayerActivity.kt:2431-2434` | `autohideReset()` = `removeCallbacks(hidecon)` + 4 秒后执行 |
| 立刻收起先例 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/player/PlayerActivity.kt:2445-2446` | `newPlayerUi?.requestManualHide(); hidecon.run()`（单击收起的写法） |
| 正确先例 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/player/PlayerActivity.kt:5523-5547` | 无极调音滑条在 `onProgressChanged` 里 `autohideReset()`，注释写明「否则 4s 一到 hidecon 会连面板一起收掉」 |
| 新版界面总闸 | `app/src/main/java/com/RobinNotBad/BiliClient/player/PlayerUiSwitch.kt:21` | `EXPERIMENT_ENABLED = false` → 弧链路不可达 |
| 弧的绝对映射 | `app/src/main/java/com/RobinNotBad/BiliClient/player/PlayerArcProgressView.kt:288-337` | 触点角度 → fraction → `onSeek`；开闸时要补同样阻尼 |
| 设置键 | `app/src/main/java/com/RobinNotBad/BiliClient/util/SettingsKeys.kt:387` | `PLAYER_CODEC` 附近加 `"player_seek_damping"` |
| 设置页 | `app/src/main/java/com/RobinNotBad/BiliClient/player/PlayerSettingsGroups.kt:183-184` | 手势分组里「左右滑动控制进度」，开关加在它下一行 |
| 短视频对照 | `app/src/main/java/com/RobinNotBad/BiliClient/ui/shortvideo/ShortVideoNewUi.kt:196-212` | 短视频已有「拖动即 onInteraction」抑制自动隐藏，本次不碰 |

#### 改法（用户选：平方曲线 + 开关默认开 + 只做长视频 + 松手立刻收起；取消胶囊只挂在「横划调进度」上）

1. 新增纯函数 `app/src/main/java/com/RobinNotBad/BiliClient/player/PlayerSeekDamping.kt`——全节唯一有算法的地方，其余都是接线：

```kotlin
object PlayerSeekDamping {
    /** 位移小于该值视为点按，仍按「点哪跳哪」处理。 */
    const val TAP_SLOP_DP = 3f

    /** 位移比 → 进度变化比：平方曲线，符号跟随方向。 */
    fun offset(ratio: Float): Float {
        val r = ratio.coerceIn(-1f, 1f)
        return if (r < 0f) -(r * r) else r * r
    }

    /** 锚点（按下那一刻的进度）+ 阻尼后的位移比，结果钳在 0..1。 */
    fun fraction(anchor: Float, ratio: Float): Float =
        (anchor + offset(ratio)).coerceIn(0f, 1f)
}
```

   配套单测只测这两个函数：单调性（等位移越推越快）、对称性（往左与往右同量）、钳位（拖出轨道不越界）、锚点（ratio=0 时不动）。

2. `util/SettingsKeys.kt:387` 之后加 `const val PLAYER_SEEK_DAMPING = "player_seek_damping"`；`player/PlayerSettingsGroups.kt:184`（「左右滑动控制进度」）之后加一行：

```kotlin
SettingSection("switch", context.getString(R.string.setting_player_seek_damping),
    SettingsKeys.PLAYER_SEEK_DAMPING,
    context.getString(R.string.desc_player_seek_damping), "true")
```

3. `PlayerActivity.kt:7079` `initSeekbars()` 开头按开关决定是否接管触摸：开关开 → `attachDampedSeek(seekbar_progress)`，开关关 → 什么都不装（完全保持现在的原生绝对拖动，等于一键退回旧手感）。

```kotlin
private fun attachDampedSeek(bar: HighEnergyProgressBar) {
    var anchor = 0          // 按下那一刻的进度
    var downX = 0f
    var trackPx = 1f        // 可拖跨度：width - paddingStart - paddingEnd
    var tapTarget = 0       // 点按目标（绝对位置）

    bar.setOnTouchListener { _, event ->
        when (event.actionMasked) {
            MotionEvent.ACTION_DOWN -> {
                anchor = bar.progress
                downX = event.x
                trackPx = (bar.width - bar.paddingStart - bar.paddingEnd).coerceAtLeast(1).toFloat()
                tapTarget = (((event.x - bar.paddingStart) / trackPx).coerceIn(0f, 1f) * bar.max).toInt()
                startSeekDrag()
                true
            }
            MotionEvent.ACTION_MOVE -> {
                val slop = ToolsUtil.dp2px(PlayerSeekDamping.TAP_SLOP_DP)
                if (kotlin.math.abs(event.x - downX) < slop) return@setOnTouchListener true
                val ratio = ((event.x - downX) / trackPx).coerceIn(-1f, 1f)
                val fraction = PlayerSeekDamping.fraction(anchor / bar.max.toFloat(), ratio)
                // 直接改 progress：SeekBar 自己会回调 onProgressChanged(fromUser = false)，
                // 进度文字与新版预览都在那条回调里刷（PlayerActivity.kt:7082-7088），不用再手刷
                bar.progress = (fraction * bar.max).toInt()
                true
            }
            MotionEvent.ACTION_UP, MotionEvent.ACTION_CANCEL -> {
                val isTap = kotlin.math.abs(event.x - downX) < ToolsUtil.dp2px(PlayerSeekDamping.TAP_SLOP_DP)
                stopSeekDrag(if (isTap) tapTarget else bar.progress)
                true
            }
            else -> false
        }
    }
}
```

   三个要点：①接管后 `SeekBar` 自己的 tracking 回调（`onStartTrackingTouch` / `onStopTrackingTouch`，`PlayerActivity.kt:7090-7106`）不会再来，所以 `isSeeking`、预览与「松手 seek」都改由 `startSeekDrag()` / `stopSeekDrag()` 负责（第 6 步）；②点按（位移 < 3dp）**保留**现在的「点哪跳哪」，阻尼只作用于拖动；③这条**不带取消**——按用户 2026-12-08 的追加口径「取消逻辑只有横划调进度」，进度条拖动只负责「调得准」和「不被打断」，取消做在第 4、5 步。

4. 取消胶囊的控件。在 `res/layout/activity_player.xml:110-116` 的 `control_layout` 里、`@+id/bottom_control`（`:213-221`）之后加：

```xml
<TextView
    android:id="@+id/seek_cancel_hint"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_alignParentBottom="true"
    android:layout_centerHorizontal="true"
    android:layout_marginBottom="20dp"
    android:background="@drawable/bg_seek_cancel_hint"
    android:paddingHorizontal="14dp"
    android:paddingVertical="6dp"
    android:text="@string/player_seek_cancel"
    android:textColor="#FFFFB4C8"
    android:textSize="12sp"
    android:visibility="gone" />
```

   `drawable/bg_seek_cancel_hint.xml` 是半透明深底 + 1dp 描边的胶囊（`<shape>` + `<corners android:radius="14dp"/>`，不用 MaterialCardView，屏小、层级越少越好）。用 `alignParentBottom` 而不是 `layout_above="@id/bottom_control"`：横划激活时底栏已被 `hidecon.run()` 收起（`PlayerActivity.kt:8035`），贴着 GONE 的容器对齐，胶囊位置会跟着底栏高度飘；而浮层 `@id/swipe_seek_overlay`（`:118-144`）已经占住底栏上方那一行，胶囊落屏幕底部正中反倒不打架。

5. 横划调进度接取消（`PlayerActivity.kt:7996-8066 handleSwipeSeekTouch`）。字段：接在 `swipeSeekTarget`（`:889`）后面；`Rect` 当前没 import，要在 `:20` 的 `android.graphics.drawable.Drawable` 之前补一行 `import android.graphics.Rect`。

```kotlin
private var swipeSeekCancelled = false      // 本次横划是否已进入取消区
private val swipeSeekCancelRect = Rect()
```

   `ACTION_DOWN`（`:8013-8019`）补 `swipeSeekCancelled = false`；激活块（`:8022-8037`）末尾补 `swipeSeekCancelled = false` 与 `seek_cancel_hint.visibility = View.VISIBLE`；`ACTION_MOVE` 的 `if (swipeSeekActive)` 整段（`:8038-8049`）换成：

```kotlin
if (swipeSeekActive) {
    val width = layout_control.width.toFloat().coerceAtLeast(1f)
    val duration = ijkPlayer!!.duration
    val target = PlayerSwipeSeekScalePolicy.targetMs(
        swipeSeekStartPos, deltaX, width, duration, swipeSeekScale
    )
    // 手指进没进底部那颗胶囊：getGlobalVisibleRect 顺带判可见，GONE 时返回 false
    val nowInZone = seek_cancel_hint.getGlobalVisibleRect(swipeSeekCancelRect) &&
        swipeSeekCancelRect.contains(event.rawX.toInt(), event.rawY.toInt())
    if (nowInZone != swipeSeekCancelled) {
        swipeSeekCancelled = nowInZone
        seek_cancel_hint.setText(
            if (nowInZone) R.string.player_seek_cancel_release else R.string.player_seek_cancel
        )
    }
    // 进区：条与浮层一起退回锚点；滑出区下一帧按位移重算，天然恢复跟手
    val shown = if (swipeSeekCancelled) swipeSeekStartPos else target
    swipeSeekTarget = shown
    seekbar_progress.progress = shown.toInt()   // 触发 onProgressChanged(fromUser = false) 刷进度文字
    updateSwipeSeekOverlay(shown, duration)
    return true
}
```

   `ACTION_UP / ACTION_CANCEL`（`:8052-8063`）换成：

```kotlin
MotionEvent.ACTION_UP, MotionEvent.ACTION_CANCEL -> {
    if (swipeSeekActive) {
        swipeSeekActive = false
        swipe_seek_overlay.visibility = View.GONE
        seek_cancel_hint.visibility = View.GONE
        if (swipeSeekCancelled) {
            swipeSeekCancelled = false
            seekbar_progress.progress = swipeSeekStartPos.toInt()   // 双保险：条回锚点
            MsgUtil.showMsg(UiText.of(getString(R.string.player_seek_cancelled)))
        } else if (isPrepared && ijkPlayer != null) {
            seekToPosition(swipeSeekTarget)
        }
        autohideReset()
        return true
    }
    return false
}
```

   锚点天然存在：`swipeSeekStartPos` 在激活那一刻（`:8024`）被重设成当时的 `video_now`，就是「这次横划开始前的位置」，不必另存一份。

6. 进度条拖动的生命周期收进两个小函数（只管阻尼这条，不带取消）：

```kotlin
private fun startSeekDrag() {
    isSeeking = true
    layout_control.removeCallbacks(hidecon)                     // 关键：拖动期间不自动隐藏
    newPlayerUi?.setSeekPreview(true, seekbar_progress.progress.toLong(), video_now.toLong(), video_all.toLong())
}

private fun stopSeekDrag(target: Int) {
    isSeeking = false
    newPlayerUi?.setSeekPreview(false, 0L, 0L, 0L)
    if (isPrepared && !destroyed) {
        seekbar_progress.progress = target
        seekToVideo(target.toLong())
    }
    // 用户口径「松手立刻收起」：不等 4 秒
    newPlayerUi?.requestManualHide()
    hidecon.run()
}
```

7. `hidecon` 兜底：`PlayerActivity.kt:2532` 的 `Runnable` 开头、`PlayerLockPolicy.isLocked` 那行之后加 `if (isSeeking) return@Runnable`。这样即便有别的路径（切后台回来、旋转重摆、短视频回跳）在拖动中触发隐藏，也收不走进度条。

8. 收起态清理只落在横划那条：`cancelSwipeSeekIfActive()`（`PlayerActivity.kt:8278-8283`）里补 `swipeSeekCancelled = false` 与 `seek_cancel_hint.visibility = View.GONE`——门闸关闭（捏合缩放、长按加速、直播）时那条提前 return 的路径会走到它，不补的话胶囊会一直挂在画面上。`hidecon` / `showcon`（`:2478`、`:2532`）不用管胶囊：它只在横划期间显示，与控制栏显隐无关。

9. `res/values/strings.xml` 新增五条：`setting_player_seek_damping` =「进度条阻尼微调」；`desc_player_seek_damping` =「拖动进度条时慢速起步、越推越快，方便调准位置；关掉恢复「点哪跳哪」」；`player_seek_cancel` =「取消」；`player_seek_cancel_release` =「松开取消」；`player_seek_cancelled` =「已取消调整」。

#### 精度账（改完之后的实际手感）

设整片时长 `T`，手指位移 `d`、可拖跨度 `D`，进度变化 `Δt = T × (d / D)²`。以 1 小时视频、圆屏 `D = 264dp` 为例：

| 手指位移 | 占比 | 进度变化 |
| --- | --- | --- |
| 1dp | 0.4% | ≈ 0.05 秒 |
| 10dp（约 2.5 毫米） | 3.8% | ≈ 5.2 秒 |
| 26dp（约 6 毫米） | 10% | ≈ 36 秒 |
| 66dp | 25% | ≈ 3.75 分钟 |
| 132dp（半程） | 50% | ≈ 15 分钟 |
| 264dp（拖满） | 100% | 全片 |

方屏 205dp 轨道按同一公式换算，比例一致。**手不必离屏**：一次拖动先微调、再继续推就是大跳，不用在「粗调 / 细调」之间切模式——这是选平方曲线而不是两段式的理由。

#### 取消态的判据（只在横划调进度时）

- **进区即认输**：手指进胶囊，进度条与浮层时间一起退回锚点（`swipeSeekStartPos`）——让用户看见「松手就等于没动过」。
- **不松手就还是滑动**：滑出胶囊的下一帧按位移重算，立刻恢复跟手，可以继续左右划；取消态不是终点，只是预告。
- **松手才分晓**：在胶囊里松手 → 不 `seekToPosition`、弹「已取消调整」；在手势区松手 → 正常 seek。两条路都仍走 `autohideReset()`（横划激活时底栏本来就已收起，这里只是复位计时）。
- **为什么只给横划**：用户 2026-12-08 的追加口径是「取消逻辑只有横划调进度实现」。横划是「空降」——一次位移可能跳过几分钟，最容易跳错；进度条拖动有了平方阻尼本来就能停准，再加一层取消等于要在小屏上多比划一下。

胶囊只在横划激活期间出现（与 `swipe_seek_overlay` 同时），松手后 `GONE`：不占画面、不吃触摸（`GONE` 的 View 不参与命中）。

#### 不做什么

- **不改圆屏弧**（`app/src/main/java/com/RobinNotBad/BiliClient/player/PlayerArcProgressView.kt:288-337`）：新版总闸 `PlayerUiSwitch.kt:21` 是 `false`，这条链路现在走不到，改了就是死代码。**留挂点**：将来开闸时，`update()` 里把 `fraction = swept / SWEEP_DEGREE` 换成「按下弧度 = 锚点、其后按位移平方换算」，并复用 `PlayerSeekDamping`。
- **不改短视频**（`app/src/main/java/com/RobinNotBad/BiliClient/ui/shortvideo/ShortVideoNewUi.kt:196-212`）：它已有 `onInteraction` 抑制自动隐藏，且拖完才 `seekTo`，没有本条的打断问题；短视频只有几十秒，阻尼收益也小。用户选的就是只做长视频。
- **不给进度条拖动加取消**：用户口径是取消只做横划；进度条这条只做阻尼与不被打断，拖错了照样点一下跳或再拖回去。
- **不加「强度三档」**：指数固定 2.0，先看真实手感；要调档再单开一条。
- **不改点按语义**：点一下仍按绝对位置跳，阻尼只作用于拖动——不然想跳到片尾得多拖三个来回。
- **不动 `seekToVideo` / 精确 seek 本身**：本条只改「手指怎么映射成进度」，落地跳转链路一条不改。
- **不改存档格式**：新键 `player_seek_damping` 是普通布尔，缺省按 `true` 读，老存档无感。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug`；新增 `PlayerSeekDampingTest`（`:app:testStandardDebugUnitTest` / `:app:testCoexistDebugUnitTest` 都跑）覆盖偏移函数与钳位。
- **L1 设备可观测**：Debug 包分两条读日志——进度条那条 `adb logcat -s seek`：按下打印 `anchor=… track=…dp`，每次 MOVE 打印 `ratio=… fraction=… progress=…`，松手打印 `commit target=…`；横划那条同 tag 打印 `swipe active start=… scale=…` / `swipe move target=… zone=…` / `swipe commit|cancel`。同时确认拖动超过 4 秒后 `hidecon`（`PlayerActivity.kt:2550` 的 GONE）没有执行，松手后底栏立即收起；横划结束后 `seek_cancel_hint` 在 `adb shell uiautomator dump` 里回到未出现。
- **L2 人工验收**：①1 小时视频上把进度从 24:31 调到 24:34，手指只挪一点点就到位；②一直按住不放超过 5 秒，进度条不会被收走；③在画面上横划调进度，把手指拖进屏幕底部中央的「取消」胶囊，进度条与浮层时间一起回落、胶囊文字变「松开取消」，松手弹「已取消调整」且画面不动；④拖进胶囊再滑出来，进度立刻跟手继续；⑤关掉「进度条阻尼微调」后手感回到现在的「点哪跳哪」；⑥点一下进度条仍能直接跳。

#### 回评话术

> 做了，分的三块：
> 一、精度：进度条拖动改成平方阻尼——按下那一刻是锚点，手指挪得少就动得少（1 小时视频，挪 10dp 大约 5 秒），越推越快直到拖满全片，不用切模式；设置里「手势与滑动 → 进度条阻尼微调」可以关掉，关了就回到「点哪跳哪」。点一下进度条仍然是直接跳，没改。
> 二、打断：原来拖动开始时没取消那个 4 秒自动隐藏，计时一到进度条被藏起来，触摸断了、松手回调也不触发，所以会「调到一半自己收起来然后不动」。现在拖动期间不隐藏，松手时立刻收起。
> 三、取消：横划调进度时屏幕底部中央会出现「取消」，手指拖进去，进度就回到这次横划的起点（胶囊文字变「松开取消」），这时松手算取消、画面不动；不松手滑出来还能继续划。进度条拖动那条只做阻尼与不被打断，没加取消。

#### 派单卡 A4

```text
目标：#449 能不能添加阻尼进度条，调整进度可以精准很多，并且调整期间 UI 不自动隐藏
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：PlayerActivity.kt:7090-7093、PlayerUiSwitch.kt:21、activity_player.xml:229-240、activity_player.xml:213-221、PlayerActivity.kt:7079-7107、PlayerActivity.kt:7095-7106、PlayerActivity.kt:2532-2571、PlayerActivity.kt:2431-2434、PlayerActivity.kt:2445-2446、PlayerActivity.kt:5523-5547
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### A5 · #454 短视频不跟随「解码方式」设置

![A5 · #454 图示](assets/a5-454.png)

反馈设备：3gtc G79、sdk 25、26.12.07、bug。原文：

> 不支持软件解码的手表在播放短视频的时候不会自动开启硬件解码，请修复

用户随后自己补了一句「我说反了，但是不知道别的只支持硬件解码的是不是也是这个情况」，维护者回「反正我懂你意思」。方向说反不影响结论——真正可核实的事实是：**短视频的解码方式根本不看设置**。

#### 判读

1. 长视频有两条判据链：用户在「渲染与解码 → 解码方式」里的选择（`SettingsKeys.PLAYER_CODEC`），以及首次启动时按厂商写入的默认值（华为 / 荣耀 / 鸿蒙默认软解）。这两条最后都汇到 `PlayerActivity.hardwareDecodeEnabled()`，再喂进 `mediacodec` 选项。
2. 短视频走的是另一份**写死的静态选项表**，`mediacodec` 恒为 1，与 `PLAYER_CODEC` 完全无关：设置里切到「软件解码」，长视频会软解，短视频照样硬解。
3. 于是在硬解起不来的设备上，长视频能靠设置自救，短视频救不回来（黑屏 / 花屏 / 一直转圈）；反过来的设备上则永远退不回软解。用户报的正是第一种。

#### 源码定位

| 环节 | 文件:行 | 现状 |
| --- | --- | --- |
| 设置项定义 | `app/src/main/java/com/RobinNotBad/BiliClient/util/SettingsKeys.kt:387` | `PLAYER_CODEC = "player_codec"`，布尔，默认 true = 硬解 |
| 设置项 UI | `app/src/main/java/com/RobinNotBad/BiliClient/activity/settings/PlayerSettingsGroups.kt:407-410` | 默认 `"true"`，选项文案 `setting_player_option_codec_hw` / `setting_player_option_codec_sw`，说明 `desc_videocodec` |
| 首次启动设备默认 | `app/src/main/java/com/RobinNotBad/BiliClient/player/IjkNativeLibs.kt:176-178` | `PLAYER_CODEC` 未被写过时，命中 `PlayerCompatPolicy.SOFTWARE_CODEC_KEYWORDS`（`player/PlayerCompatPolicy.kt:34` = huawei / honor / harmony）就写 false |
| 长视频读取点 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/player/PlayerActivity.kt:9363-9364` | `hardwareDecodeEnabled()` = `SharedPreferencesUtil.getBoolean(SettingsKeys.PLAYER_CODEC, true)`；注释 `:9354-9361` 明确禁止再加「按设备性能自动软解」 |
| 长视频应用点 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/player/PlayerActivity.kt:3410-3411` | `setOption(OPT_CATEGORY_PLAYER, "mediacodec", if (hardwareDecodeEnabled()) 1 else 0)` |
| 短视频选项表 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/video/ShortVideoPlayerActivity.kt:2100-2132` | `private val shortVideoOptions`（companion 里的静态列表），`:2101-2104` 四条 mediacodec 相关**恒为 1**，没有任何设置读取 |
| 短视频建播放器 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/video/ShortVideoPlayerActivity.kt:1501` | `playerBridge.createPlayer(activity, shortVideoOptions)`（`initPlayer(item)` 自 `:1485` 起，`:1486` 有 `if (playerReady) return` 早退） |
| 选项落地点 | `app/src/main/java/com/RobinNotBad/BiliClient/player/IjkPlayerBridge.kt:77-113` | `createPlayer(context, options)`：`options == null` 时用默认集，非空时逐条 `setOption`（Long / Int / String 三型） |
| 错误钩子 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/video/ShortVideoPlayerActivity.kt:623-637` | `IjkPlayerBridge(onError = { what, _ -> ... })`：目前只做日志 + 收 buffering + 复位 `isPlaying` / 播放图标 + 弹「播放错误」 |

#### 改法（用户选：跟随设置 + 硬解起播失败自动回落软解一次）

1. `ShortVideoPlayerActivity.kt:2100-2132`：`shortVideoOptions` 由 `private val` 改成 `private fun shortVideoOptions(useHardware: Boolean): List<IjkOption>`，只改两行的值——`"mediacodec"` 与 `"mediacodec-all-videos"` 都写 `if (useHardware) 1 else 0`。`mediacodec-auto-rotate` / `mediacodec-handle-resolution-change` 与其余条目逐字不动（软解时这两条不起作用，留着不会有害）。
2. `ShortVideoPlayerActivity.kt:1501` 调用点改成按当前状态取值：`playerBridge.createPlayer(activity, shortVideoOptions(useHardware = !codecFallbackTried && userPrefersHardware()))`。
3. 在 `ShortVideoPagerAdapter`（`:435`）里、`initPlayer` 上方补两个成员：

```kotlin
// 与 PlayerActivity.kt:9363-9364 同口径、同默认值（true = 硬解）
private fun userPrefersHardware(): Boolean =
    SharedPreferencesUtil.getBoolean(SettingsKeys.PLAYER_CODEC, true)

// 适配器级的一次性标记：本次进入短视频页最多回退一次；
// 离开页面适配器重建，下次进来重新试硬解。
private var codecFallbackTried = false
```

4. `ShortVideoPlayerActivity.kt:623-637` 的 `onError` 里加回退分支——命中条件三件全真：还没回退过、用户当前选的是硬解、`what == IjkMediaPlayer.MEDIA_ERROR_UNKNOWN`（服务端断开那类不是解码问题，不触发）：

```kotlin
private val playerBridge = IjkPlayerBridge(onError = { what, _ ->
    Logu.e("ShortVideo", "Player error: $what")
    if (!codecFallbackTried && userPrefersHardware() &&
        what == IjkMediaPlayer.MEDIA_ERROR_UNKNOWN) {
        codecFallbackTried = true
        Logu.w("ShortVideo", "hardware decode failed, retry with software")
        mainHandler.post {
            // initPlayer 开头有 if (playerReady) return，必须先放开
            playerReady = false
            lastBufferingVisible = false
            bufferingIndicator.visibility = View.GONE
            currentItem?.let { initPlayer(it) }
            MsgUtil.showMsg(UiText.of(activity.getString(R.string.msg_codec_fallback_software)))
        }
    } else {
        // ……原有那套：收 buffering、复位 isPlaying / playIcon、newUi?.syncPlayback()、弹「播放错误」
    }
})
```

5. `app/src/main/res/values/strings.xml` 新增 `msg_codec_fallback_software` =「硬解不可用，已切换软解」。
6. 顺手把 `desc_videocodec`（解码方式的说明文案）尾巴补一句「短视频同样生效」，让设置项与行为对得上。

#### 回退不写盘

`codecFallbackTried` 只活在适配器里，**不把 `PLAYER_CODEC` 写成 false**：一次解码失败不等于这台设备不能硬解（也可能只是这一条视频的编码档位），写盘会把用户在设置里显式选的硬解永久改掉，下次还得自己改回来。

#### 回退后从头播

`initPlayer` 会重建 TextureView 与播放器，该条视频从 0 开始。不做断点续播：短视频本身几十秒，seek 回去要等 `onPrepared` 再补一次跳转，回调链还得断开重接，收益不抵风险。

#### 不做什么

- **不改长视频的解码链路**（`PlayerActivity.kt:3410-3411` 已经按设置走）。给长视频也加自动回落是另一件事，要谈就单独开一条，别顺手扩大改动面。
- **不动 `IjkNativeLibs.kt:176-178` 的厂商默认软解**：那是「首次启动按厂商写一次」，与运行期回落不冲突，两者叠加只会让华为设备更早走软解。
- **不动 `PlayerCompatPolicy` 的 ABI 判据**（`shouldUsePlatformMediaPlayer`）：那是「根本不加载 ijk、直接用系统播放器」的另一条路，与解码方式无关。
- **不给短视频加「解码方式」快捷开关**：用户这次选的是「跟随设置 + 自动回落」，控制层已经挤（见 A7），不再往里塞图标。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug` 通过；`./gradlew.bat :app:testStandardDebugUnitTest` 里与本次相关的只有 `PlayerCompatPolicyTest`（判据没动，应全绿）。
- **L1 设备可观测**：在硬解不可用的设备（或人为把 `player_codec` 设为硬解 + 选一条 HEVC 小视频）上起播短视频，`adb logcat -s ShortVideo` 应先出现 `Player error: 1`，紧接着 `hardware decode failed, retry with software`，之后能出画面；同一次会话里再滑到别的视频，日志里不应再出现 `Player error`。
- **L2 人工验收**：3gtc G79（反馈设备）上滑几条短视频，确认从「黑屏 / 一直转圈」变成「慢一点但能看」，且只弹一次「硬解不可用，已切换软解」；在正常手表（如 OPPO Watch 2）上确认仍走硬解、无明显变化。

#### 回评话术

> 修好了。短视频以前是一张写死的选项表，`mediacodec` 恒为 1，设置里的「解码方式」对它完全没用——所以你这台只有硬解的设备，切软解也救不回来。
> 现在短视频会先按设置来；硬解起播失败会自动用软解重试一次，并提示一句「硬解不可用，已切换软解」，不会再是一屏黑。这次回退不写进设置，你显式选的硬解不会被悄悄改掉。

#### 派单卡 A5

```text
目标：#454 短视频不跟随「解码方式」设置
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：SettingsKeys.kt:387、PlayerSettingsGroups.kt:407-410、IjkNativeLibs.kt:176-178、PlayerCompatPolicy.kt:34、PlayerActivity.kt:9363-9364、PlayerActivity.kt:3410-3411、ShortVideoPlayerActivity.kt:2100-2132、ShortVideoPlayerActivity.kt:1501、IjkPlayerBridge.kt:77-113、ShortVideoPlayerActivity.kt:623-637
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### A6 · #489 两倍及以上时音画加速倍率不一致

- 反馈：HUAWEI（`Simba-AL00`），26.12.0x（`version_code` 26120701），品类 bug，无日志无截图，正文「开启两倍数及以上时，音频和视频画面加速倍率不一致」。
- 维护者已回一条「emmm，我看看吧」。本条 26.12.08 定案：**认作随包内核限制，本轮不改代码**。

![A6 · #489 图示](assets/a6-489.png)

#### 判读

- **不是内核选错**：这是 ijk。`ExoPlayer` / `exoplayer` / `media3` / `PlaybackParameters` / `DefaultLoadControl` 在公开与私有两侧全部 0 命中，播放器只有一个 `IjkMediaPlayer`（`activity/player/PlayerActivity.kt:211`）。
- **不是「没开 soundtouch」**：`PlayerActivity.kt:3422` 与短视频 `activity/video/ShortVideoPlayerActivity.kt:2112` 都开了；而且扫随包 `.so` 的字符串，`libijkplayer.so` 里确有 `soundtouch` / `SoundTouch`（`libijkffmpeg.so`、`libijksdl.so` 没有）——说明变速实现真编进了内核，有音轨的片源会被真拉伸。
- **不是「App 少下发了一次 setSpeed」**：全仓只有一个倍速出口 `applySpeed()`（`PlayerActivity.kt:3810-3819`），滑条、自定义数值、长按加速（`:2405-2428`）最后都落在同一个 `ijkPlayer.setSpeed`，没有第二条通路。
- **不是外挂音轨那条路**：本地 DASH 双文件在外部音轨起播后会被锁 1x 并弹一条提示（`:8316-8329`），不存在「音轨 1x、画面 2x」的中间态；在线侧 26.10.31 末已经不再挂外挂音轨。
- **剩下的是内核侧能力边界**：ijk 的变速靠「音轨时钟 + soundtouch 拉伸」带整条时间轴。画面要靠解码按倍率出帧，弱设备上解码跟不上，画面就落后于声音——`framedrop = 4`（`:3419`）只能靠丢帧止血。同源缺陷在台账里早有记载：`docs/review/l2-pending.md:891`（随包 `.so` 是上游 stock，缺「纯视频流 `compute_target_delay` 补丁」）、`docs/review/fix-progress.md:4198-4201`（§3.88 模拟器实测：纯视频流上 `setSpeed(2.0)` 不生效，10.6s 墙钟只前进 10.6s，恒 1.0000x）。

#### 源码定位

| 位置 | 事实 |
| --- | --- |
| `activity/player/PlayerActivity.kt:211` | `private var ijkPlayer: IjkMediaPlayer?`——只有这一套内核 |
| `:3419` | `framedrop = 4`，已是 ijk 最激进的丢帧策略 |
| `:3422` | `soundtouch = 1`，倍速靠它拉伸音轨 |
| `:3810-3819` | `applySpeed()` 是唯一出口：`clamp` → `ijkPlayer.setSpeed`（`:3816`）+ `danmakuManager.setSpeed`（`:3817`） |
| `:2405-2428` | 长按加速同样只调 `ijkPlayer.setSpeed` |
| `:8316-8329` | 外挂音轨锁 1x 并提示，杜绝「两边倍率不同」 |
| `:9363-9364` | 硬解默认开；`:9357-9361` 注释记着实测「同一台 1GB 手表软解 720P 只有 14~17fps」 |
| `player/PlayerSpeedPolicy.kt:17-19` | 倍速区间 0.25~4.0，上限由弹幕 `MediaClockSync` 的 1000ms 不连续判据定 |
| `app/libs/{arm64-v8a,armeabi-v7a,x86}/libijkplayer.so` | 含 `soundtouch` / `SoundTouch` 符号 |
| `docs/review/l2-pending.md:891` | 随包 `.so` 是上游 stock，缺 `compute_target_delay` 纯视频流补丁；26.11.14 已决定不排期 |
| `docs/review/fix-progress.md:4198-4201` | §3.88 实测：纯视频流上 `setSpeed` 不生效，音轨领先、音画不同步 |
| `docs/architecture-map.md:814-816` | 26.10.31 末回退：`ijkpatch/` 撤出、`.so` 回上游 stock |

#### 为什么不修

- **根治要自编内核**：让「画面跟着倍率走」的正是 `compute_target_delay` 那处补丁，而 `ijkpatch/` 在 26.10.31 末已整体撤出、`.so` 回到上游（`docs/architecture-map.md:814-816`）。当年补丁版三 ABI 合计 23.04 MB（上游 17.48 MB），而且它本身就是「装包后完全播放不了视频」的根因（`docs/review/fix-progress.md:4214-4215`）。
- **应用层没有第二个旋钮**：倍速只有一个出口且下发链正确（`:3810-3819`）；`framedrop` 已到顶（`:3419`）；硬解已默认开，软解只会更慢（`:9357-9361`）。再加一层「倍速自检失败就回退」只会在弱机上把用户选的 2x 又按回 1x，等于用「功能没了」掩盖「跟不上」，不如如实说明。
- **影响面窄**：只有「≥2x 且解码吃力」同时成立才明显，1x~1.5x 不受影响；反馈库里同类只有这一条。
- **用户口径**（26.12.08）：认作 stock 内核限制，不回评要求对方补片源信息，直接给缓解办法。

#### 回评口径（给用户的可操作缓解）

- 优先降到 **1.5x**：8 档里这一档绝大多数设备跟得上，是「还看得出内容又不卡」的折中。
- 非 ≥2x 不可时，先把清晰度降到**较低档**再开倍速（在线合一 MP4 天花板本就是 720P）：解码压力下来，画面才追得上声音。
- 长按加速（默认 3x）是同一现象、同一原因——它不是「更快」，只是更容易音画不同步，别当主力。
- 一句话结论：不是设置错了，是随包内核在这类设备上的能力边界；根治要重新自编内核，已记档、暂不排期。

#### 不做什么

- 不改倍速区间（`player/PlayerSpeedPolicy.kt:17-19`）：上限 4x 是弹幕「不连续」判据定的，与本条无关。
- 不加「按设备自动限速」：没有证据说明哪些机型需要，等于拿用户体验赌一张设备表。
- 不加「≥2x 自动降清晰度」：会和用户显式选的档位打架，把「我自己选的画质怎么被改了」变成新反馈。
- 不动 `ijkpatch/`、不重建 `.so`、不新增设置项或开关。

#### 验证

- **L0 静态**：本条无代码改动，不涉及构建与单测。
- **L1 设备可观测**（日后复核用）：2x 播放时对比「位置推进」与墙钟——若 1s 内 `currentPosition` 只前进 ~1s 而不是 ~2s，即内核没跟上；需要日志时在 `applySpeed()` 里临时打一条 `Logu.d("speed", ...)`，本条不改代码。
- **L2 人工验收**：2x 播两分钟看音画是否只是偶发错位。本条不改代码，故没有待验收项。

#### 什么时候再翻这条

- 重新把 `ijkpatch/` 纳入构建、或换掉随包 `.so` 时（那时这条天然消失）。
- 同类反馈累计到 3 条以上，说明不是个例，值得排期。
- 有设备侧数据证明是应用层没下发（日志里 `speed` 落值与位置推进对不上）——那才是应用层的锅。

#### 派单卡 A6

```text
目标：#489 两倍及以上时音画加速倍率不一致
状态：已定案，可直接开工（已定案 · 2026-12-08，不修）
要碰的文件：PlayerActivity.kt:211、PlayerActivity.kt:3422、ShortVideoPlayerActivity.kt:2112、PlayerActivity.kt:3810-3819、PlayerSpeedPolicy.kt:17-19
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### A7 · #458 短视频底部工具栏超出屏幕范围

- 反馈：OPPO OW20W2（Watch 2 42mm），sdk 27，26.12.07，品类 bug，正文「还有短视频下面的工具栏大小也有问题，会超出屏幕范围（用的 oppo watch2 42mm，屏幕缩放 1X）」。维护者回「等我新版播放器落地」。
- 判读：这条不该等新版播放器。反馈说得很清楚是**尺寸超框**，不是手感或功能问题：底栏那一行按钮按固定 dp 排，合计比这块屏还宽，居中摆放后两端各被切掉一截。屏宽小（186dp）且用户没开缩放，就必然出现。

![A7 · #458 图示](assets/a7-458.png)

#### 现状取证

1. **走的是老版界面**：短视频有两套布局，新版的实验总闸在 `app/src/main/java/com/RobinNotBad/BiliClient/player/PlayerUiSwitch.kt:21` 写死 `EXPERIMENT_ENABLED = false`（26.11.22 起「下线观察」），所以 26.12.07 一律加载 `fragment_short_video_page.xml`（`ShortVideoPlayerActivity.kt:487` 的判据）。
2. **底栏那一行**：`app/src/main/res/layout/fragment_short_video_page.xml:120-216` 的 `bottom_buttons` 里，内层 `LinearLayout` 是 `wrap_content` + `layout_centerInParent`，五颗可见按钮：
   - 音量- / 播放 / 音量+ / 弹幕：各 `32dp`（:147/:156/:167/:192）；
   - 倍速 `TextView`：`wrap_content` + 左右各 `8dp` padding，文本 `14sp`（:178-190），「1.0x」约 47dp；
   - 间距：`6dp` × 4（:138/:160/:171/:182/:207 那几处 margin）。
   合计 ≈ 32×4 + 6×4 + 47 ≈ **199dp**。
3. **屏有多宽**：OPPO Watch 2 42mm 是 372×430 像素、密度 2.0 → **186dp**。199dp 的行塞进 186dp，居中后左右各溢出约 7dp。用户说的「屏幕缩放 1X」就是基准档，没有缩放到的小尺寸可躲。
4. **屏幕缩放不是解法**：调缩放会让所有页面一起变小，拿它救一个底栏是本末倒置，所以改布局本身。

#### 改法（用户选：等分压缩）

1. `fragment_short_video_page.xml:127-132` 的内层 `LinearLayout`：`layout_width` 从 `wrap_content` 改 `match_parent`，加 `android:paddingHorizontal="4dp"`。
2. 五颗按钮（`button_sound_cut` / `button_video` / `button_sound_add` / `button_danmaku`，以及默认 `gone` 的 `button_quality` / `button_page_selector`）：
   - `layout_width` 改 `0dp`，加 `android:layout_weight="1"`；
   - 加 `android:minWidth="24dp"`（再窄的屏也不至于缩成按不到的一条）；
   - 间距 `6dp` 统一降到 `4dp`（`layout_marginStart` / `layout_marginEnd` 各一处）。
3. 倍速 `TextView`（:178-190）保持 `wrap_content` 不动——它是唯一有可变文本的格子，「1.0x」不能等分；缩到极限时让图标先缩。
4. 高度不变（`37dp`）：这一行的问题是横向超框，纵向没报过。

#### 不做什么

- **不恢复 / 不修新版界面**：`EXPERIMENT_ENABLED = false` 是有意下线（见 `PlayerUiSwitch.kt:9-17` 的注释），用户要的是现在能用的界面。
- **不动 `activity_player.xml` 的按钮池**：普通播放器的按钮先住在 `R.id.button_pool` 里，视觉位置由 `player/PlayerButtonSlots.kt` 按用户布局搬进槽位，压根不是这一行的写法；短视频这行是全仓唯一一处硬写 dp 的底栏。
- **不改「屏幕缩放」默认值**：那是全局观感设置，不该为个别页面背锅。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug` 通过（纯布局改动；行宽的自适应特性没有 JVM 单测可写）。
- **L1 设备可观测**：进短视频页跑 `adb shell uiautomator dump /sdcard/s.xml` 后取 `bottom_buttons` 子节点，读第一个与最后一个 ImageButton 的 `bounds`：改后最左 `x1` 与最右 `x2` 都必须落在 `[0, 屏宽]` 内（改前会越界），且五颗按钮宽度两两之差 ≤ 1px。
- **L2 人工验收**：OPPO Watch 2 42mm 或同等窄屏上打开短视频，看底栏五颗按钮是否完整、都能点到；再在大屏 / 手机上确认没有变得过分松散。

#### 回评话术

> 修了。短视频底栏那排按钮是按固定尺寸排的，五颗加起来比 42mm 手表还宽，所以两端被切掉。
> 现在改成按屏幕宽度等分：屏窄就每颗窄一点，屏宽就恢复正常大小，都能完整显示。

#### 派单卡 A7

```text
目标：#458 短视频底部工具栏超出屏幕范围
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：PlayerUiSwitch.kt:21、fragment_short_video_page.xml、ShortVideoPlayerActivity.kt:487、fragment_short_video_page.xml:120-216、fragment_short_video_page.xml:127-132、PlayerUiSwitch.kt:9-17、activity_player.xml、PlayerButtonSlots.kt、s.xml
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

## 组 B · 缓存 · 文件 · 本地视频 · 链接

> 缓存失败提醒 / 存储路径 / 本地视频入口 / 短链解析。本组 5 条：B1 #468、B2 #450、B3 #485、B4 #484、B5 #478。

### B1 · #468 可以给缓存失败加个提醒吗

#### 反馈原文

- 反馈：Xiaomi（baiji），sdk 28，26.11.18-beta.1，品类 suggestion，未登录（mid = 0），日志为空。
- 正文：「可以给缓存失败加个提醒吗」。
- 对话：维护者「好的」→「具体是我这边报错还是网络问题呢……」→ 无后续技术信息。
- 用户 2026-12-08 的验收：**通过**，并追加一条要求——「通知设置写一个按钮-缓存失败提示」，即这个提示
  必须能在设置里关（默认开）。

![B1 · #468 图示](assets/b1-468.png)

#### 判读

1. **失败本来就有通知，只是从头到尾静音**：下载通道是 `DownloadNotifier.kt:39-47` 建的
   `IMPORTANCE_DEFAULT` 通道，后面紧跟 `channel.setSound(null, null)` 与
   `channel.enableVibration(false)`；两条 Builder（`:51-59` 的 statusBuilder、
   `:61-68` 的 completionBuilder）又各 `.setSound(null)`.setVibrate(null)`。
   `git log -S"enableVibration(false)"` 只命中初始提交 4d34790f 与后续搬家的 18f4961f / 3cdf02c7 / 71d64110，
   也就是说**从有下载通知那天起就没响过**。用户说「加个提醒」，实际要的是「让我知道它失败了」。
2. **单任务失败的通知会被下一条顶掉**：失败时 `DownloadService.kt:1240` 与 `:1282-1283`
   调 `notifier.notifyCompletion(..., id)`，而 `notifyCompletion`（`DownloadNotifier.kt:114-118`）
   只是把内容塞进同一个 completionBuilder、用 `id % 100 + 100` 的 id 发一条；连续失败会互相覆盖，
   用户看完一眼就没了，也没有「共有几个失败」。
3. **批次收尾同样只是一条静音通知**：`DownloadService.kt:930-942` 在批次结束时生成
   `exitMessage`（有失败时是 `text_download_some_failed` 的「N 个失败」），`:2822-2832` 交给
   `notifyExit`（`DownloadNotifier.kt:104-111`，固定 id 2）——仍然是同一个静音通道。
4. **失败原因其实已经能看**：DB 里有 `fail_reason`（`helper/sql/DownloadSqlHelper.kt:25`、
   `:58` 的 ALTER），`service/DownloadRepository.kt:181-190` 负责落库，`model/DownloadSection.java:29` /
   `:79-82` 是字段，`adapter/video/DownloadAdapter.kt:140-148` 已经渲染「下载出错：原因」
   （`R.string.text_download_fail_prefix`，`strings.xml:1222`）。所以缺的不是数据，是「主动告知」。
5. **缓存页入口行是唯一能挂计数的地方**：`CacheListAdapter.kt:73` 定义了 `TYPE_GOTO_DOWNLOAD`，
   `:345` 加进 flatItems、`:517-519` inflate `cell_goto.xml`、`:788-796`
   的 `GotoHolder.show` 里写死 `textView.text = UiText.of("下载列表")`（文案在
   `strings.xml:1885` 的 `uitext_cachelistadapter_001`）；`cell_goto.xml:10-20` 只有一个
   TextView，35dp 高。重试入口也早就有了：`DownloadListActivity.kt:395-413`（`error` → 置
   `none` 再 `start`）。
6. **还有两处静默到连通知都没有**：`adapter/video/VideoQuickCache.kt:67-88` 的 highest 分支在
   `qnValues` 为空时直接 return（什么都不做），`:89-114` 的 audio_only 同理；入队失败也只有
   `DownloadService.kt:713` 的 `Logu.e("start", ...)`。用户点「缓存」后列表里没条目、也没提示，
   这类「失败」连静音通知都拿不到。
7. **没有按状态计数的现成 API**：只有 `DownloadService.kt:303` 的 `getAll()`；状态字符串是
   `"error"` / `"none"` / `"paused"` / `"downloading"`（见
   `DownloadAdapter.kt:140-156`），其中「下载中断」= state 是 `downloading` 但服务没在跑
   （`DownloadService.started`，`DownloadAdapter.kt:151-154`）。计数要新增一个纯函数。
8. **开关有现成的写法可抄**：`SettingGroupActivity.kt:917-923` 的 `buildNotifyGroup()` 已经有两个
   switch（键 `PRIVATE_MSG_NOTIFY_ENABLE` / `BANGUMI_UPDATE_NOTIFY_ENABLE`，`SettingsKeys.kt:240` /
   `:252`，默认都是 true、无迁移），第三个直接照抄即可。

#### 源码定位

| 位置 | 事实 |
| --- | --- |
| `service/download/DownloadNotifier.kt:39-47` | 下载通道 `IMPORTANCE_DEFAULT` + `setSound(null, null)` + `enableVibration(false)` |
| `DownloadNotifier.kt:51-59` / `:61-68` | statusBuilder / completionBuilder 各 `.setSound(null)`.setVibrate(null)` |
| `DownloadNotifier.kt:104-111` | `notifyExit`：撤前台通知 + 固定 id 2 的收尾通知 |
| `DownloadNotifier.kt:114-118` | `notifyCompletion`：id 用 `id % 100 + 100`，覆盖同一条通知 |
| `service/DownloadService.kt:1240` / `:1282-1283` | 单任务失败的调用点（`text_download_link_failed`） |
| `DownloadService.kt:930-942` / `:2822-2832` | 批次收尾：`exitMessage`（有失败时「N 个失败」）→ `notifyExit` |
| `DownloadService.kt:303` | `getAll()` 是唯一的列表来源，没有按状态计数 |
| `DownloadService.kt:713` | 入队失败只有 `Logu.e("start", "启动下载服务失败")` |
| `adapter/video/VideoQuickCache.kt:67-88` / `:89-114` | highest / audio_only 拿不到流时直接 return，无任何提示 |
| `adapter/video/DownloadAdapter.kt:140-156` | `error` 显示「下载出错：原因」；`downloading` 且服务未跑显示「下载中断」 |
| `helper/sql/DownloadSqlHelper.kt:25` / `:58` | `fail_reason` 字段与 ALTER（失败原因已落库） |
| `service/DownloadRepository.kt:181-190` | 写 `fail_reason` 的地方 |
| `activity/video/local/DownloadListActivity.kt:395-413` | 重试入口：error → none → start |
| `adapter/video/CacheListAdapter.kt:73` / `:345` / `:517-519` / `:788-796` | 缓存页底部「下载列表」入口行的定义、加入、布局与文案 |
| `res/layout/cell_goto.xml:10-20` | 入口行只有一个 TextView，35dp 高 |
| `strings.xml:1885` | `uitext_cachelistadapter_001` =「下载列表」 |
| `activity/settings/SettingGroupActivity.kt:917-923` | `buildNotifyGroup()` 现有两个通知开关 |
| `util/SettingsKeys.kt:240` / `:252` | `PRIVATE_MSG_NOTIFY_ENABLE` / `BANGUMI_UPDATE_NOTIFY_ENABLE`（均默认 true） |
| `strings.xml:1222` | `text_download_fail_prefix` =「下载出错：%1$s」 |

#### 改法

1. **新增开关键**：`util/SettingsKeys.kt` 在 `:252` 那条之后加
   `const val DOWNLOAD_FAIL_NOTIFY_ENABLE = "download_fail_notify_enable"`，默认 `true`；
   在 `SettingGroupActivity.kt:917-923` 的 `buildNotifyGroup()` 里加第三个
   `switch("缓存失败提示", getString(R.string.desc_download_fail_notify), SettingsKeys.DOWNLOAD_FAIL_NOTIFY_ENABLE, true)`。
2. **新建失败通道**：`DownloadNotifier.kt:36-47` 里按同一套写法再建一条
   `NOTIFICATION_CHANNEL_ID_FAIL`，这次是 `IMPORTANCE_HIGH`，`setSound(Settings.System.DEFAULT_NOTIFICATION_URI,`
   `AudioAttributes.Builder().setUsage(USAGE_NOTIFICATION).build())` + `enableVibration(true)`。
   开关关掉时**不创建也不发送**，免得用户在系统设置里还留着一条会响的通道。
3. **新增失败通知**：给 `DownloadNotifier` 加 `fun notifyFailure(content: String, failId: Int)`，用
   失败通道、独立 id（`900 + failId % 100`，避开前台 id 与 id 2）、`.setAutoCancel(true)`；
   内容带条数（见第 5 步），点击仍进 `DownloadListActivity`。
4. **接到失败点上**：`DownloadService.kt:1240` 与 `:1282-1283` 改调 `notifyFailure`（成功仍调
   `notifyCompletion`）；批次收尾 `:930-942` 在 `batchStats.failed > 0` 时同样走
   `notifyFailure`，成功收尾仍走原来的静音 `notifyExit`。
5. **缓存页入口行带计数**：新增纯函数 `util/DownloadFailSummary.kt`，签名为
   `fun count(list: List<DownloadSection>, started: Boolean): Summary(failed: Int, interrupted: Int)`，
   口径：`state == "error"` 计失败、`state == "downloading" && !started` 计中断；
   在 `CacheListAdapter.kt:788-796` 的 `GotoHolder.show` 里把计数拼到「下载列表」后面
   （`uitext_cachelistadapter_001` 保持原文案，新增 `text_cache_entry_fail` =「下载列表 · %1$d 个失败」），
   计数为 0 时不改文案。
6. **补两处静默分支**：`VideoQuickCache.kt:67-88` / `:89-114` 的「拿不到清晰度 / 音频流」改成
   `MsgUtil.showMsg` 说明原因（新增 `msg_quick_cache_no_stream` / `msg_quick_cache_no_audio`），
   同时把 `DownloadService.kt:713` 的入队失败补一条 `MsgUtil.showMsg`（日志保留）。
7. **单测**：新增 `DownloadFailSummaryTest`（纯 JVM，覆盖 `error` / `downloading+started` /
   `downloading+!started` / `paused` / `none` 五种），与 `CoinAmountPolicy`、`SplashTextPolicy`
   一样只跑 JVM、不需要 Context。

#### 不做什么

- 不给成功通知加声音：用户只提「失败提醒」，成功保持静音，避免每次下载都响一声。
- 不动前台通知 id（`FOREGROUND_ID`）与收尾 id 2，这是已有行为，改了系统侧通知会残留。
- 不动 `fail_reason` 的落库与「下载出错：原因」的展示，只加「主动告知」这一层。
- 不新增批量重试按钮：重试入口已有（`DownloadListActivity.kt:395-413`），不在这条里扩。
- 不把开关做成「一键关掉所有下载通知」：只关失败提示，进度与收尾通知保持原样。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug` + `:app:testStandardDebugUnitTest`（含新单测）；
  `:app:testCoexistDebugUnitTest` 一并跑，确认两个 flavor 都过。
- **L1 设备可观测**：Debug 包故意制造失败（断网后点缓存，或把测试任务指向 404），然后
  `adb shell dumpsys notification --noredact` 查：①是否出现失败通道的通知；②该通知的 sound / vibrate 字段是否非空；
  `③关掉「缓存失败提示」后同样的失败不再产生通知；④缓存页入口行的 text 里是否出现「N 个失败」（uiautomator dump）。
- **L2 人工验收**：手表上①失败时能听到提示音或感到振动；②缓存页底部入口行写着几个失败；③设置 → 通知开关里
  有「缓存失败提示」且能关；④关掉后失败不再响；⑤成功下载仍然安静。

#### 回评话术

> 失败其实一直有一条通知，但它的通道从第一天起就是静音的（通道和两条 Builder 都把声音、振动关掉了），所以体感是「没提醒」。这一版给失败单独开一条会响的通道（开关默认开，能在设置 → 通知开关里关掉），缓存页底部的「下载列表」入口会直接写清有几个失败、几个中断，原来点了缓存却毫无反应的两处（拿不到清晰度 / 音频流）也补上了提示。失败原因本来就会显示在下载列表里，这次只是让它主动叫你一声。

#### 派单卡 B1

```text
目标：#468 可以给缓存失败加个提醒吗
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：DownloadNotifier.kt:39-47、DownloadService.kt:1240、DownloadNotifier.kt:114-118、DownloadService.kt:930-942、DownloadNotifier.kt:104-111、DownloadSqlHelper.kt:25、DownloadRepository.kt:181-190、DownloadSection.java:29、DownloadAdapter.kt:140-148、CacheListAdapter.kt:73
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### B2 · #450 缓存路径被改废后怎么找回默认值

![B2 · #450 图示](assets/b2-450.png)

反馈设备 samsung fresh7ul、sdk 34、26.12.07、其他。原文：

> 对了请问能再给我下视频默认的缓存路径嘛 我改废了()

维护者给了两条路径（普通版 / 共存版各一条），并回了「下个版本加入一个重置按钮专门处理这种情况吧」，这条按那句话交付。

#### 判读

1. 用户要的是**默认值**，但默认值不是常量：`FileUtil.getConfiguredVideoDownloadPath()` 每次按系统版本现算（`FileUtil.java:336-343`），所以「告诉他一条路径」本身在别的设备上就是错的，必须由 App 自己算出来给他看。
2. 设置页现在只显示「用户填了什么」，从不显示「默认是什么」（`SettingGroupActivity.kt:1043` / `:1047` 的 `default` 参数只在**没有**这个键时露出来）。用户改废之后，界面上没有任何地方能看到正确值。
3. 空串在两条链路上都等价于「没配置」，所以「恢复默认」在语义上只需把键恢复成「未配置」或写回默认路径：`StoragePathPolicy.chooseVideoDir`（`StoragePathPolicy.kt:60-69`）遇到空白配置走默认分支，`PictureSavePolicy.cleanConfiguredPath`（`PictureSavePolicy.kt:45-48`）把空串归一成 null。
4. 但**界面**不吃这一套：`SettingsAdapter.InputHolder.bind`（`SettingsAdapter.kt:448-451`）是 `getString(key, default)`，键存在而值为空串时输入框显示**空白**。所以重置要写默认路径，不是清键。

#### 默认值怎么算（这是用户真正想要的第二半答案）

| 目标 | 入口 | 规则 |
| --- | --- | --- |
| 视频 | `FileUtil.java:336-343` → `util/StoragePathPolicy.kt:33-43` | API 21+：`Android/media/<包名>/`；API 19/20：`getExternalFilesDir("video")`，取不到再退 `filesDir/video` |
| 图片 | `FileUtil.java:461-467` → `util/PictureSavePolicy.kt:34-35` | API 29+：应用专属 `getExternalFilesDir("Pictures")`（写完由 `PictureMediaStore.publishToGallery` 发布进相册）；更老：公共 `Pictures/哔哩终端/` |
| 用户配置 | `util/SettingsKeys.kt:262` / `:265` | `save_path_video` / `save_path_pictures` |
| 上次实际用的根 | `util/SettingsKeys.kt:264` | `save_path_video_active`，降级/搬回判据（反馈 #187） |

#### 源码定位

| 环节 | 文件:行 | 现状 |
| --- | --- | --- |
| 配置视频目录 | `app/src/main/java/com/RobinNotBad/BiliClient/util/FileUtil.java:336-343` | `chooseVideoDir(configured, mediaDir, legacyHasContent, defaultPath)`，默认值内联在方法里、没有对外暴露 |
| 配置图片目录 | `app/src/main/java/com/RobinNotBad/BiliClient/util/FileUtil.java:449-454` | `cleanConfiguredPath(getString(SAVE_PATH_PICTURES, ""))`，null 时回落 `getDefaultPictureDownloadPath()` |
| 默认图片目录 | `app/src/main/java/com/RobinNotBad/BiliClient/util/FileUtil.java:461-467` | 已单独成方法，可直接复用 |
| 设置项（视频） | `app/src/main/java/com/RobinNotBad/BiliClient/activity/settings/SettingGroupActivity.kt:1043` | `input("缓存路径", getString(R.string.setting_lab_path_video), SAVE_PATH_VIDEO, "input_string", FileUtil.getConfiguredVideoDownloadPath().toString())` |
| 设置项（图片） | `app/src/main/java/com/RobinNotBad/BiliClient/activity/settings/SettingGroupActivity.kt:1047` | 同上，键为 `SAVE_PATH_PICTURES` |
| 输入框取值 | `app/src/main/java/com/RobinNotBad/BiliClient/adapter/SettingsAdapter.kt:448-451` | `getString(id, defaultValue)`，空串会显示成空框 |
| 按钮封装 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/settings/SettingGroupActivity.kt:282-284` | `button(text, onClick)`，写 `SettingSection("button", …)` |

#### 改法

1. `util/FileUtil.java` 新增默认视频目录的公开入口，把 `:338-339` 那段计算原样提出来（**不改** `getConfiguredVideoDownloadPath` 的语义）：

```java
/** 本机的默认视频缓存目录（不含用户配置、不含运行时降级），设置页「恢复默认」与说明文案用它。 */
public static File getDefaultVideoDownloadPath() {
    return new File(StoragePathPolicy.defaultVideoDir(
            Build.VERSION.SDK_INT, legacyMediaDir(), appExternalPath("video"), internalPath("video")));
}
```

2. `SettingGroupActivity.kt:1043` / `:1047`：描述里追加本机默认路径，用户不用点按钮也能看见、能抄：

```kotlin
input("缓存路径",
    getString(R.string.setting_lab_path_video) + "\n本机默认：" + FileUtil.getDefaultVideoDownloadPath(),
    SettingsKeys.SAVE_PATH_VIDEO, "input_string", FileUtil.getConfiguredVideoDownloadPath().toString())
```

图片一行同理，默认值取 `FileUtil.getDefaultPictureDownloadPath()`。

3. 两个 `input` 之后加一个按钮（视频 + 图片一起恢复，屏小不做两个）：

```kotlin
button(getString(R.string.setting_reset_storage_path)) {
    SharedPreferencesUtil.putString(SettingsKeys.SAVE_PATH_VIDEO, FileUtil.getDefaultVideoDownloadPath().toString())
    SharedPreferencesUtil.putString(SettingsKeys.SAVE_PATH_PICTURES, FileUtil.getDefaultPictureDownloadPath().toString())
    SharedPreferencesUtil.putString(SettingsKeys.SAVE_PATH_VIDEO_ACTIVE, "")
    MsgUtil.showMsgLong(getString(R.string.msg_reset_storage_path,
        FileUtil.getDefaultVideoDownloadPath().toString(), FileUtil.getDefaultPictureDownloadPath().toString()))
    refresh()
}
```

4. `strings.xml` 新增三条：`setting_reset_storage_path` =「恢复默认存储路径」；`msg_reset_storage_path` =「已恢复默认\n缓存：%1$s\n图片：%2$s」；`desc_reset_storage_path`（按钮说明，可选）=「只改设置，已下载的文件不会移动」。
5. **写默认值而不是清空键**：`SettingsAdapter.kt:448-451` 遇空串会显示空白输入框，用户会以为又改坏了。

#### 代价与不做什么

- **代价**：API 19/20 上如果老默认目录（`Android/media/<包名>/`）里还有缓存、而用户配置被改废，`chooseVideoDir` 的第 2 条分支（「没配置过但老目录有货就继续用老目录」）在重置后不再命中——因为此时变成了「显式配置成默认目录」。API 21+ 的默认目录**就是**那个 legacy 目录，所以主流设备上不存在这个差异。
- **不迁移文件**：只改配置，已下载的文件仍在原处，需要搬自行用文件管理器（与设置项原有说明一致）。
- **不动降级逻辑**：`FileUtil.resolveVideoDownloadDir`（`:374-418`）与 `save_path_video_active` 的搬回机制保持原样；重置只是把这条记录清空，让下次启动重新判定。
- **不在「存储空间」页加同类按钮**：那里是统计与清理，配置入口留在设置页一处。
- **不做路径合法性校验**：现在也没有，恢复默认不需要顺带引入。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug`；`FileUtil.getDefaultVideoDownloadPath()` 的纯计算部分有单测覆盖（`StoragePathPolicy.defaultVideoDir` 已有 API 分档测试，补一条「getDefault 与 choose(未配置) 一致」的断言）。
- **L1 设备可观测**：改坏路径 → 点「恢复默认」→ `adb logcat` 里下一行 `storage-perm` 日志应打印恢复后的正式目录；`adb shell run-as <包名> cat shared_prefs/*.xml` 能看到 `save_path_video` 已是默认值、`save_path_video_active` 为空。
- **L2 人工验收**：①设置页两个输入框下面都能看到「本机默认：…」且路径与文件管理器里一致；②把缓存路径改成 `/storage/emulated/0/不存在的目录`，点「恢复默认存储路径」，toast 念出两条路径、输入框回到默认；③进缓存页，之前下的视频还在列表里；④下载一个新视频落进默认目录。

#### 回评话术

> 默认路径是**按系统版本算出来的**，不是一句固定话，所以我把它直接显示在设置页上了：缓存与下载 → 存储路径，两个输入框下面都有「本机默认：…」。
> 另外加了「恢复默认存储路径」按钮，点一下视频和图片两条都回到默认，并弹出恢复后的路径给你核对。已经下好的文件不会被移动，只改设置。

#### 派单卡 B2

```text
目标：#450 缓存路径被改废后怎么找回默认值
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：FileUtil.java:336-343、SettingGroupActivity.kt:1043、StoragePathPolicy.kt:60-69、PictureSavePolicy.kt:45-48、SettingsAdapter.kt:448-451、StoragePathPolicy.kt:33-43、FileUtil.java:461-467、PictureSavePolicy.kt:34-35、SettingsKeys.kt:262、SettingsKeys.kt:264
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### B3 · #485 找不到「存储权限」、看不了本地视频

- 反馈（#485，bug，OPPO，SDK 30 / Android 11，vc 26120701，无附件）：正文「我的oppoX3没有选项给
  哔哩哔哩提供内存权限怎么办？没办法在哔哩哔哩上看本地视频」；维护者已回「我记得有个软件他可以做到，
  让我搜一下」。
- 同机同日 #484（已 closed）：「在哪里看在其他地方下载的本地视频，」；维护者答「从设置的文件管理器进去，
  沿着存储路径点到视频即可！」。两条是同一个缺口，本条一并回答。
- 定案口径（2026-12-08 用户拍板）：①修权限引导；②新增「本机视频」页，列系统媒体库里的视频，点开即播；
  ③入口放在缓存页；④**不**往清单里加 `READ_MEDIA_VIDEO`（只靠已有的 `READ_EXTERNAL_STORAGE`）。

![B3 · #485 图示](assets/b3-485.png)

#### 判读

1. **用户在 ColorOS 上找不到的是「系统机制」，不是本应用的漏项。** Android 11 起「存储」这个运行时权限对
   targetSdk ≥ 30 的应用不再出现，等价物是特殊权限「所有文件访问」。清单里 `MANAGE_EXTERNAL_STORAGE` 早就
   声明了（`app/src/main/AndroidManifest.xml:12-14`），但 Honor / ColorOS / 各家手表 ROM 的权限页把它收在
   「特殊权限」下，用户在「权限」列表里翻不到，自然会问「怎么没有给内存权限的选项」。
2. **现有引导的最后一级给的是错的路径。** `util/FileUtil.java:276-291` 只有三级：带包名直达本应用
   「所有文件访问」页 → 通用「所有文件访问」列表页 → 一句 toast。那句 toast（`:286`）写的是「请手动到
   设置 → 应用 → 权限 里授予本应用存储权限」——在 ColorOS 上这条路走不通（那里没有「存储」这一项），
   等于把用户又推回同一个死胡同。缺的正是「应用详情页」这一级兜底。
3. **看本地视频本来不需要全盘权限。** 全盘权限（All files access）是给「浏览整个存储」用的；播放一个视频
   只需要「能读到那一个文件」。系统媒体库里的视频用 `READ_EXTERNAL_STORAGE`（≤ 12）就能列，点开交给现有的
   `util/IncomingMediaResolver.kt:53` 转成播放器能吃的路径即可。
4. **真正的缺口是「没有一条不依赖全盘权限的播放路径」。** 现在唯一的播放入口是文件管理页
   （`activity/file/FileBrowserActivity.kt`），它没有 All-files 权限时只列应用自己的目录
   （`initialDir() :186-189` 退回「存储位置」层、`needsAllFilesAccess() :359-361`），所以用户即使能翻到
   `Movies/`，也点不进去。缓存页只管自己下载的东西，也不构成替代。
5. **系统文件选择器（SAF）是唯一「零权限」的路。** `ActivityResultContracts.OpenDocument` 让用户在系统
   选择器里挑一个文件，系统把**那一个** Uri 的读权限授给本应用，全程不需要任何存储权限——ColorOS 上也不需要。
   拿到的 `content://` 正是 `IncomingMediaResolver.resolve()` 吃得下的形状。

#### 源码定位

| 内容 | 位置 |
| --- | --- |
| 全盘权限声明（早就有，别再加） | `app/src/main/AndroidManifest.xml:12-14` |
| 现有读权限声明（≤ 12 用；**`READ_MEDIA_VIDEO` 不存在**） | `app/src/main/AndroidManifest.xml:15` / `:19` |
| 三级降级 + 那句错路径的 toast | `util/FileUtil.java:276-291`（toast 在 `:286`） |
| 拉起设置页并吞异常（复用它做第 4 级） | `util/FileUtil.java:301-309` |
| 文件管理页的权限行 / 不可读行 | `activity/file/FileBrowserActivity.kt:341-348` / `:350-357` |
| 没有全盘权限时只列应用目录 | `activity/file/FileBrowserActivity.kt:186-189` / `:359-361` |
| 现有读权限判断（第三处口径，可提炼） | `activity/file/FileBrowserActivity.kt:363-368` |
| 播放器的启动形状（照抄） | `activity/file/FileBrowserActivity.kt:422-434` |
| 外部 Uri → 可播路径的解析（content:// 全流程） | `util/IncomingMediaResolver.kt:53-127` |
| 临时目录 / TTL / 余量 / 复制上限 | `util/IncomingMediaResolver.kt:27` / `:30` / `:33` / `:41` |
| MediaStore 查询写法与「个别 ROM 会抛」的处理 | `activity/ImagePickerActivity.kt:101-122` / `:125-135` |
| 缓存页底栏（要多一枚按钮的布局） | `app/src/main/res/layout/activity_simple_main_refresh.xml:82-241` |
| 缓存页底栏按钮的字段与接线 | `activity/video/local/LocalListActivity.kt:355-358` / `:1952-1973` |
| 缓存页底栏三态显隐（新按钮必须三个分支都写） | `activity/video/local/LocalListActivity.kt:2007-2022` / `:2023-2036` / `:2038-2057` |
| 缓存页顶栏那个「菜单」其实是全局主菜单 | `activity/video/local/LocalListActivity.kt:405-407` + `activity/base/InstanceActivity.kt:16-25` |
| 往全局菜单加一项要动的五处 | `util/MenuConfig.kt:14-18` / `:86` / `:89-106` + `activity/MenuActivity.kt:80-101` / `:697-721` |
| 清单里同类页面的声明写法 | `app/src/main/AndroidManifest.xml:386-390` |

#### 改法

**第 1 步：引导补到四级（`util/FileUtil.java`）。** 在 `:283-285` 的通用列表页之后、`:286` 的 toast 之前
插一级「本应用详情页」：`startSettings(activity, new Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS,
Uri.parse("package:" + activity.getPackageName())))`。它和上面两级共用同一个 `startSettings()`（`:301-309`），
ROM 没有这个页面就继续往下走，不会崩——26.10.14 那次 `ActivityNotFoundException` 的教训（`:268-274` 注释）
继续守着。应用详情页是 ColorOS / HarmonyOS / 手表 ROM 上最稳的一级，从那里总能摸到「特殊权限」。

**第 2 步：那句 toast 改口径（`util/FileUtil.java:286`）。** 不再教用户去「设置 → 应用 → 权限」，改成
「看本地视频不用这个权限：缓存页底栏「本机」即可」+ 真要浏览整个存储时才提「特殊权限」。Java 侧用户可见文案
照现状走 `UiText.of(...)`，键值进 `strings.xml`（见第 9 步）。这条文案是本次#485 的核心答案：**把「要授权」
改成「不授权也能看」**。

**第 3 步：把读权限判断收成一处（`util/FileUtil.java`）。** 新增 `hasReadStorage()`：API ≥ 33 恒返回
`false`（清单没声明 `READ_MEDIA_VIDEO`，见「不做什么」），API 29–32 查 `READ_EXTERNAL_STORAGE`，API ≤ 28 同。
`FileBrowserActivity.kt:363-368` 改为调用它，避免第三份口径漂移。

**第 4 步：新增「本机视频」页（`activity/video/local/DeviceVideoListActivity.kt`）。** 继承
`InstanceActivity`（与缓存页同基类，顶栏与返回手势一致），布局单独一份
`app/src/main/res/layout/activity_device_video.xml`：顶栏沿用同款、中间 `RecyclerView`、底部一枚「选片」按钮
常驻。清单声明照 `:386-390` 的写法加在缓存页 `LocalListActivity` 之后：`android:exported="false"` +
`android:screenOrientation="locked"` + 新 `@string/device_video_title`（安全红线：新增 Activity 一律不导出）。

**第 5 步：列表数据来自系统媒体库。** `CenterThreadPool.run { }` 里查
`MediaStore.Video.Media.EXTERNAL_CONTENT_URI`，projection 用 `_ID` / `DISPLAY_NAME` / `DURATION` / `SIZE` /
`DATE_MODIFIED`，排序 `DATE_ADDED DESC`；异常按 `ImagePickerActivity.kt:105-109` 的写法接住（个别 ROM 的
MediaStore 不完整会直接抛），退化成「列表空了但选片按钮还能用」。列表项显示「标题 · 时长 · 大小 · 修改时间」，
与缓存页卡片的信息量对齐但不共用适配器——`adapter/video/CacheListAdapter.kt` 绑死了缓存目录、文件夹、
下载入口这些语义，套在媒体库上会带出一堆无关分支。

**第 6 步：点条目播放。** 用 `ContentUris.withAppendedId(...)` 拼出 `content://` Uri →
`IncomingMediaResolver.resolve(context, uri)`（`:53`）拿到 `Resolved.path` → 照
`FileBrowserActivity.kt:422-434` 起 `PlayerActivity`（extras `"url"` / `"title"` / `"danmaku"=""`）。
**`resolve()` 可能在复制**：`content://` 拿不到可读真实路径时会整份拷到 `cacheDir/incoming_video/`
（`:92-126`，单次上限 4 GiB `:41`、留 64 MiB 余量 `:33`、一天后清 `:30`），所以必须在后台线程做，并弹一个
带「正在准备…」的不可取消进度提示；失败按 `IOException` 的文案原样提示（`:59` / `:72` / `:96` / `:101` /
`:114` 各有分工，这正是它不返回 `null` 的理由）。

**第 7 步：底部「选片」按钮走 SAF（零权限兜底）。** `registerForActivityResult(ActivityResultContracts
.OpenDocument())` + `arrayOf("video/*")`，拿回来的 Uri 直接走第 6 步。这条路径**不需要任何存储权限**，
是 ColorOS / Android 13+ 上真正不会卡住的那一条；也顺手回答了 #484「别的 App 下载的视频在哪看」。

**第 8 步：缓存页底栏加第 4 枚按钮「本机」。** 用户原话是「缓存页右上菜单里加一项」，但缓存页顶栏那颗
「菜单」是全局主菜单（`LocalListActivity.kt:405-407` → `InstanceActivity.kt:16-25`），往那里加一项要同时动
`MenuConfig` 的 17 键表、`MenuActivity.btnNames` / `iconFor`、菜单设置页和单测（`util/MenuConfig.kt:14-18` /
`:86` / `:89-106`，`activity/MenuActivity.kt:80-101` / `:697-721`），改动面远大于收益。所以落成底栏第 4 枚：

- 布局在 `btnSearchClear`（`activity_simple_main_refresh.xml:227-239`）之后插 `@+id/btnDeviceVideo`，
  属性照抄同排，**默认 `android:visibility="gone"`**——这份布局被热门 / 排行 / 精选 / 首页共用，
  不默认藏起来就会在别的页面冒出一个点了没反应的按钮；
- `LocalListActivity.kt:355-358` 补字段、`:1952-1973` 补 `findViewById` 与点击（`startActivity(Intent(this,
  DeviceVideoListActivity::class.java))`）；
- `updateSelectionBar()` 三个分支都要显隐：拖动模式 `:2007-2022` 加 `GONE`、非多选 `:2023-2036` 加
  `if (canSelect) VISIBLE else GONE`、多选 `:2038-2057` 加 `GONE`。漏一个就会在拖动 / 多选态误触。

**第 9 步：文案进 `strings.xml`。** 新增 `device_video_title`（本机视频）、`btn_device_video`（本机）、
`device_video_empty`（没找到视频，点下面「选片」从系统里挑）、`device_video_limited_hint`（Android 13 起本应用
只能列出自己保存的视频；要看其它应用下载的，点「选片」）、`device_video_pick`（选片）、
`device_video_preparing`（正在准备视频…），以及第 2 步那句权限提示的新键。**注意「本机」两字与同排「排序 / 拖动 /
搜索」等宽**（手表 42 mm 上底栏最多容 5 枚按钮，`dimen/action_bar_text` 与 `action_bar_item_padding_h` 都别动）。

#### 权限与降级矩阵（用户拍板不加 `READ_MEDIA_VIDEO` 的后果）

| 系统 | 能拿到什么 | 页面表现 |
| --- | --- | --- |
| ≤ Android 10（API ≤ 29） | 有 `READ_EXTERNAL_STORAGE` 即全量 | 全量列表 |
| Android 11 / 12（API 30–32） | 运行时授予 `READ_EXTERNAL_STORAGE` 后全量 | 首次进页先申请一次读权限，拒绝也给全量之外的提示 |
| Android 13+（API ≥ 33） | 只返回本应用自己产出的视频（清单没有 `READ_MEDIA_VIDEO`） | 列表通常是空的 → 显示 `device_video_limited_hint`，主按钮「选片」顶到显眼位置 |
| 任何版本 | SAF 选片恒可用（不需要权限） | 底部「选片」常驻 |

这一格是本次定案的已知代价：13+ 上「本机视频」列表接近空表。要补全只有两条路——加 `READ_MEDIA_VIDEO`
（会多一条权限、多一次申请弹窗，用户本轮明确选了不加），或者干脆不做列表全靠 SAF（列表本来就不是必需品，
但用户选的是「列表 + 引导」）。所以列表与选片并存，空表时把用户导向选片。

#### 不做什么

- **不加 `READ_MEDIA_VIDEO`**（用户拍板）：清单不动，`AndroidManifest.xml:15` 那条 `READ_EXTERNAL_STORAGE`
  也不动。代价见上一节的矩阵。
- **不做自动授权**：不申请「所有文件访问」以外的任何特殊权限，也不引导用户开无障碍。All-files 只由用户
  在文件管理页主动点。
- **不改缓存页顶栏菜单**（理由与行号见第 8 步）：全局菜单是 17 键的可自定义表，加一项要动五处还要补单测，
  为一条入口不值当。
- **不动文件管理页的目录浏览逻辑**：它是「浏览整个存储」的正路（翻文件夹、挑字体），本机视频页只是
  「看随便哪个视频」的捷径，两者不合并。
- **不把外部视频搬进缓存目录**：只放 `cacheDir/incoming_video/`（TTL 一天 `IncomingMediaResolver.kt:30`），
  不进缓存页的列表，也不参与缓存清理规则的讨论。
- **不做视频缩略图**：媒体库里取缩略图要额外解码，手表端列表一屏也就 4–5 条，先用文字行跑起来；真需要再补。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug` + `./gradlew.bat :app:testStandardDebugUnitTest`。纯函数只在
  `IncomingMediaResolver` 一侧（`titleOf` / `extensionOf` / `enoughSpace`），跟本轮改动不重叠，所以 L0 的意义
  是「没编译坏」+「`hasReadStorage()` 的三档分支有单测」。
- **L1 设备可观测**：Debug 包 + `adb logcat -s ExternalVideo` 打点——① 点底栏「本机」能看到
  `DeviceVideoListActivity` 起来了、查询返回条数；② 点一条 30 秒以内的视频，看 `resolve` 是走 DATA 列还是
  复制的分支（`:125` 会打「已复制到临时文件」）；③ ColorOS / Android 13+ 上确认列表为空时提示出现、
  「选片」拉得起系统选择器；④ 权限引导四级：在打不开「所有文件访问」页的设备上确认落到应用详情页、
  退回时不再出现「设置 → 应用 → 权限」那句错路径。
- **L2 人工验收**（只能看画面）：① 42 mm 圆屏上底栏 5 枚按钮不被截断、不难按；② 本机视频页在表上的
  字号 / 行高是否与缓存页一致；③ 选中一个 500 MB 左右的视频，看「正在准备…」的等待是否可接受；
  ④ 播放器里标题是否显示为文件名（不带扩展名）。

#### 回评话术（#485 / #484）

1. 先答「找不到权限」这件事本身：Android 11 起这个 App 不需要「存储权限」也能看视频，系统把这一项收进
   了「特殊权限 → 所有文件访问」，所以在「权限」列表里翻不到，不是漏给。
2. 再给新路：缓存页底栏最右边多了一个「本机」，点进去就是全机视频列表，点一条直接播；列表空的话点
   「选片」，从系统自带的文件选择器里挑——**这条不需要任何权限**。
3. 想看别的 App 下载在哪个文件夹（#484）：同上，选片时在系统选择器里翻「下载 / Movies / 相册」都行，
   选中即播，不用先搬进本应用目录。
4. 真要「浏览整个存储」（比如把字体文件挑出来）：设置 → 文件管理，那里会引导开「所有文件访问」；
   开不起来就跳本应用详情页，从「特殊权限」里摸。

#### 派单卡 B3

```text
目标：#485 找不到「存储权限」、看不了本地视频
状态：已定案，可直接开工（已定案 · 2026-12-08）
要碰的文件：AndroidManifest.xml:12-14、FileUtil.java:276-291、IncomingMediaResolver.kt:53、FileBrowserActivity.kt、AndroidManifest.xml:15、FileUtil.java:301-309、FileBrowserActivity.kt:341-348、FileBrowserActivity.kt:186-189、FileBrowserActivity.kt:363-368、FileBrowserActivity.kt:422-434
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### B4 · #484 别的 App 下载的视频在哪看

- 反馈：#484，OPPO（与 #485 同一台机器、同一天），正文「在哪里看在其他地方下载的本地视频，」；
  控制台里已标 closed。
- 维护者原回复：「从设置的文件管理器进去，沿着存储路径点到视频即可！」
- 取数说明：本轮控制台接口连不上（`fetch failed`），本节依据此前读到的原文与回复，未重新拉取日志与截图；
  这条本来也没有技术取证价值（见判读）。

![B4 · #484 图示（与 B3 同一张）](assets/b4-484.png)

#### 判读

1. **这不是缺陷，是找不到入口。** 用户在问「在哪儿看」，不是在报「看了打不开」。
2. **维护者那句回答在 #485 那台机器上正是走不通的那条。** 文件管理页没有「所有文件访问」时只列应用目录
   （`activity/file/FileBrowserActivity.kt:186-189` / `:359-361`），用户沿着存储路径点到 `Movies/` 会看到
   一片不可读行（`:350-357`），点进去弹的是权限引导——回到 #485 的死胡同。
3. **同一个缺口，不必两套改法。** B3 已经把「不依赖全盘权限就能播」这件事做出来了：缓存页底栏「本机」
   → 本机视频页 → 点条目播放，或者直接「选片」拉系统选择器。这条就是 #484 的答案。

#### 结论：重复项，并入 B3

本节不重复写改法，只留一张「用户到底该从哪里看」的对照表，回评照着说即可：

| 用户想看的 | 走哪条路 | 要不要权限 | 依据 |
| --- | --- | --- | --- |
| 本应用缓存下来的视频 | 缓存页（默认入口） | 不要 | `activity/video/local/LocalListActivity.kt` |
| 全机 / 别的 App 下载的视频 | 缓存页底栏「本机」→ 列表点条目 | 13+ 列表会不全，见 B3 矩阵 | B3 第 4–6 步 |
| 不知道在哪个文件夹、只想随便挑一个 | 底栏「本机」→ 右下「选片」（系统选择器） | **不要** | B3 第 7 步 |
| 要浏览整个存储（挑字体、翻目录） | 设置 → 文件管理 | 要「所有文件访问」，开不起来会跳应用详情页 | `util/FileUtil.java:276-291` |

#### 回评话术

1. 先在「缓存」页最底下那排按钮里点最右边的「本机」，进去就是全机视频列表，点一条直接播。
2. 列表里没有就点右下角「选片」，从系统自带的文件选择器里翻——下载、Movies、相册都在里面，选中即播，
   不用先把文件搬进本应用。
3. 只有「想浏览整个存储」才需要「所有文件访问」：设置 → 文件管理，那里会引导；导不过去会自动跳到
   本应用的详情页，从「特殊权限」里找。

#### 派单卡 B4

```text
目标：#484 别的 App 下载的视频在哪看
状态：已结案，不派单（已结案 · 2026-12-08 验收通过，重复项并入 §34）
要碰的文件：FileBrowserActivity.kt:186-189、LocalListActivity.kt、FileUtil.java:276-291
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### B5 · #478 bili2233.cn 直链无法解析

- 反馈：FuRuiMi（`uws6137_1h10_64b`，sdk 27），26.12.07（`version_code=26120701`），品类 bug，
  正文「bili2233.cn直链无法解析」。日志里**没有任何链接解析记录**（只有缓存页 `loadData` 条目数 19
  与一条「全部已读」对话框），整条深链链路在日志层面是黑盒。
- 版本判别：反馈版本就是当前私有主线版本（`app/build.gradle:16` `appVersionDate = "26.12.07"`），
  不是「老包白干」。
- 定案（2026-12-08 用户验收通过）：
  - scope = **只补动态路由**：`t.bilibili.com/<id>` 与 `/dynamic/<id>` 落到动态详情页；课程 `/cheese/`、
    文集、活动 H5 维持「暂时无法识别这个链接」。
  - 失败口径 = **提示 + 日志**：拿不到跳转地址时提示「链接可能已失效或无法识别」并写日志，不静默，
    也不交系统浏览器（维持 26.11.29 那轮「深链入口不兜浏览器」的裁决）。

![B5 · #478 图示](assets/b5-478.png)

#### 判读

接入的前四层是齐的，所以「点了没反应」不是没接住链接：清单 `app/src/main/AndroidManifest.xml:254-283`
对 5 个短链域各写了 http/https 两条 `data`（`:251-253` 注释明写「白名单与这里必须同改」），
`util/DeepLinkPolicy.kt:33` 的 `SHORT_LINK_HOSTS` 同 5 域，`util/NetWorkUtil.java:263` 的拦截器调的是
`DeepLinkPolicy.isShortLinkHost(...)`，入口 `activity/GetIntentActivity.kt:38-49` 也把判定交给
`DeepLinkPolicy.decisionOf` + `DeepLinkDispatcher.open(..., false)`。问题全在**拿到 / 没拿到 Location 之后**：

1. **拿不到 Location 时彻底静默**。`util/DeepLinkDispatcher.kt:132-147` 的 `followShortLink` 只依赖
   `NetWorkUtil.get(url, webHeaders) { location -> … }` 这一个回调；回调由 `util/NetWorkUtil.java:263`
   在「短链域 + `response.isRedirect()` + `Location != null`」三条同时成立时才触发。实测伪造短码
   （`b23.tv/zzzzzzzz`、`b23.tv/3yWEfRT`、`bili2233.cn/2c9AbC`）返回的是 **200 + body
   `{"code":-404,"message":"啥都木有","ttl":1}`（40 字节）**，没有 `Location` → 回调不触发 →
   `open()` 早已 `return true`（`:31-32` 的契约是「已交给短链解析」）→ `GetIntentActivity.kt:43` 那个
   `if (!open(...))` 提示也不会走 → **点了什么都不发生**。这是「无法解析」最直接的表现。
2. **短链落到动态时必然失败**。路由表 `util/DeepLinkRoute.kt:207-270` 只认 toy / btoy / video / read /
   opus / bangumi / story 七种首段；`resolveWeb`（`:185-203`）只给 `space.` / `live.` / `search.`
   三个子域开了分支。动态分享短链的落点 `t.bilibili.com/<动态号>` 与 `/dynamic/<id>` 都没有分支 →
   `resolve` 返回 null → 提示「暂时无法识别这个链接」。动态详情页是现成的：
   `activity/dynamic/DynamicInfoActivity.kt:33-36`（读 `seekReply` 与 `id`）、`:42`
   `TerminalContext.getDynamicById(id)`、`api/DynamicApi.java:820`（`x/polymer/web-dynamic/v1/detail?id=`）；
   另一处打开写法在 `activity/article/OpusInfoActivity.kt:90-93`（旧版动态转跳，`putExtra("id")` +
   `putExtra("seekReply")`）。
3. **第四个同步点漏了 4 个短链域**。`util/NetWorkUtil.java:438-447` 的 `isBilibiliHost` 里短链只写了
   `h.equals("b23.tv")`，bili22.cn / bili23.cn / bili33.cn / bili2233.cn 都不在；而拦截器 `:269-272`
   对手动跟随分支做的是「目标主机不在白名单就**原样返回这枚 3xx**」。b23.tv 会做同域 http→https 升级
   （实测 `http://b23.tv/BV…` → 302 到 `https://b23.tv/BV…`），那一步被 `:246-258` 的 `isSslRedirect`
   放过了；另外 4 个域一旦也升级，就会卡在 `return response`，回调永远不触发——和第 1 条一起表现为静默。
4. **异步跳转用的是一个已经 `finish()` 的 Activity 当 Context**。`GetIntentActivity.kt:49` 在 `onCreate`
   里同步 `finish()`，而 `followShortLink`（`DeepLinkDispatcher.kt:132-147`）与 `openBangumi`
   （`:99-120`，ep/ss 反查 media_id）都在 `CenterThreadPool.run` 里异步落点；落点
   `util/TerminalContext.java:89-102` 是裸的 `context.startActivity(intent)`，不带
   `FLAG_ACTIVITY_NEW_TASK`（`BiliTerminal.kt:393-413` 的 `jumpToVideo` / `jumpToUser` 同）。仓库对这类
   问题的既有结论在 `docs/architecture-map.md:1680`（用 Activity 当 context 会 `BadTokenException`，
   Intent 要带 `NEW_TASK`）；`DeepLinkDispatcher.kt:164` 的 `openExternally` 已经是正确写法，可直接照抄。

版本侧的另一条佐证：台账 `docs/review/fix-progress.md:907` 记着 26.11.29 那批短链改动「未验证（L2，
交人工）：从浏览器分别点开 5 个短链域」，`docs/review/fix-progress.md:3335` 也记着「深链白名单真机未验证」
——5 个短链域**从来没在真机上验过**，所以这条不是回归，而是首次暴露。

#### 源码定位

| 事实 | 位置 |
| --- | --- |
| 清单里 5 个短链域 × http/https（齐备） | `app/src/main/AndroidManifest.xml:254-283`，说明 `:251-253` |
| 白名单单一事实源 | `util/DeepLinkPolicy.kt:33`（`SHORT_LINK_HOSTS`）、`:96-100`（`isShortLinkHost`） |
| 短链回调的触发条件 | `util/NetWorkUtil.java:260-263` |
| 同域 https 升级的例外 | `util/NetWorkUtil.java:246-258`（`isSslRedirect`） |
| 手动跟随的白名单门槛（缺陷 3） | `util/NetWorkUtil.java:269-272` |
| 白名单函数（缺陷 3） | `util/NetWorkUtil.java:438-447`（`isBilibiliHost`，短链只认 `b23.tv`） |
| 带 `RedirectHandler` 的 GET | `util/NetWorkUtil.java:680-689`（tag 挂 handler）、`:691-708`（`executeWithDoctypeRetry`） |
| 短链跟随（缺陷 1、4） | `util/DeepLinkDispatcher.kt:132-147` |
| 番剧异步反查（缺陷 4） | `util/DeepLinkDispatcher.kt:99-124` |
| 非 Activity 补 `NEW_TASK` 的既有写法 | `util/DeepLinkDispatcher.kt:156-169`（`:164`） |
| 路由目标定义 | `util/DeepLinkRoute.kt:21-66`（`sealed class Target`） |
| 子域分支 | `util/DeepLinkRoute.kt:185-203`（`when (host)`） |
| 主站路径表（缺陷 2） | `util/DeepLinkRoute.kt:207-270`（`resolveMainSitePath`；`mobile` 前缀在 `:209-213` 剥） |
| 站内域判定（`t.bilibili.com` 已被 `endsWith(".bilibili.com")` 覆盖） | `util/DeepLinkRoute.kt:285-286` |
| 分派表 | `util/DeepLinkDispatcher.kt:41-90` |
| 动态详情页契约 | `activity/dynamic/DynamicInfoActivity.kt:33-36`、`:42`；`api/DynamicApi.java:820` |
| 动态页的另一处打开写法 | `activity/article/OpusInfoActivity.kt:90-93` |
| 异步落点（不带 `NEW_TASK`） | `util/TerminalContext.java:89-102`、`BiliTerminal.kt:393-413` |
| 深链入口 | `activity/GetIntentActivity.kt:38-49` |
| 已有结论（context 与 flag） | `docs/architecture-map.md:1680` |
| 真机未验证的记录 | `docs/review/fix-progress.md:907`、`docs/review/fix-progress.md:3335` |

#### 改法

1. **路由：新增 `Target.Dynamic(id)`**。`util/DeepLinkRoute.kt:21-66` 里紧跟 `Opus`（`:29`）之后加
   `data class Dynamic(val id: Long) : Target()`；`resolveWeb` 的 `when (host)`（`:185-203`）加
   `"t.bilibili.com" -> positiveLong(segmentsOf(parsed.path).firstOrNull())?.let { Target.Dynamic(it) }`；
   `resolveMainSitePath`（`:217`）加 `"dynamic" -> positiveLong(second)?.let { Target.Dynamic(it) }`
   ——后者同时覆盖 `/dynamic/123` 与 `/mobile/dynamic/123`（`:209-213` 已剥 `mobile` 前缀）。
2. **分派：`Target.Dynamic`**。`util/DeepLinkDispatcher.kt:41-90` 加分支：`Intent(context,
   DynamicInfoActivity::class.java)`，`putExtra("id", target.id)` + `putExtra("seekReply", -1L)`，
   再 `startActivity`（`seekReply` 显式给 -1，与 `DynamicInfoActivity.kt:33` 的读法对齐；需新增 import）。
3. **短链失败不再静默**（缺陷 1）。`followShortLink`（`:132-147`）改成显式判活：本地 `var followed = false`，
   回调里置 true；`NetWorkUtil.get(...)` 的返回值改为 `response?.close()`；`!followed` 时在 UI 线程
   提示「链接可能已失效或无法识别」并 `Logu.w("deeplink", …)`。既有 `catch` 分支（`:142-145`）保留，
   文案同换新句。
4. **白名单补齐 4 个短链域**（缺陷 3）。`util/NetWorkUtil.java:441` 的 `h.equals("b23.tv")` 换成
   `DeepLinkPolicy.isShortLinkHost(h)`（`:263` 已在 Java 侧静态调用，可用），让短链白名单只剩
   `DeepLinkPolicy.SHORT_LINK_HOSTS` 一处事实源。
5. **异步跳转改用 application context**（缺陷 4）。`followShortLink` / `openBangumi` 两条异步路径统一用
   `BiliTerminal.context`（`:5` 已 import）；并给落点补 flag：`util/TerminalContext.java` 新增
   `private static void startActivitySafely(Context context, Intent intent)`，内容为
   `if (!(context instanceof Activity)) intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);` + `context.startActivity(intent);`，
   把 `:101`（`enterVideoDetailPage`）与 `enterArticleDetailPage` 里的同类调用换成它；
   `BiliTerminal.kt:393-413` 的 `jumpToVideo` / `jumpToUser` 加同样判断。不改 `GetIntentActivity`
   的「立即 finish」——那会让入口多挂一屏空白。
6. **补埋点**。整条链路现在 0 条日志。`Logu`（tag 统一 `deeplink`）四处：`open()` 入口（url + 判定结果）、
   `dispatch` 命中分支（目标类型与 id）、`followShortLink`（响应码 / Location / 未触发）、
   `Target.Dynamic` 跳转前（id）。日志只记类型与 id，不记任何账号信息。
7. **文案与单测**。`res/values/strings.xml` 新增「链接可能已失效或无法识别」，并在 `util/UiText.kt:23` 的
   `MAP` 里登记（字面量当键，约定见 `:14-19`）；`app/src/test/java/com/RobinNotBad/BiliClient/util/DeepLinkRouteTest.kt`
   增 5 例：`https://t.bilibili.com/123456` → `Dynamic(123456)`、`https://www.bilibili.com/dynamic/123456`、
   `https://m.bilibili.com/dynamic/123456`、`https://t.bilibili.com/`（空段 → null）、
   `https://t.bilibili.com/abc`（非数字 → null）。

#### 不做什么

- 不补课程 `/cheese/`、文集、活动 H5 的路由（用户口径：只补动态），它们继续提示「暂时无法识别这个链接」。
- 不改「深链入口不兜系统浏览器」的口径（`GetIntentActivity.kt:41-42` 那条 #322 的理由仍成立）。
- 不动 `openExternally` 的「排除本应用自己」逻辑（`DeepLinkDispatcher.kt:149-169`）。
- 不把 `GetIntentActivity` 改成延迟 finish，也不把所有短链都交浏览器（那会让站内跳转能力倒退）。

#### 验证

- L0：`./gradlew.bat :app:testStandardDebugUnitTest`（`DeepLinkRouteTest` 新增 5 例）+
  `./gradlew.bat :app:assembleDebug`。
- L1（Debug 包 + logcat，模拟器可完成）：
  1. `adb shell am start -a android.intent.action.VIEW -d "https://t.bilibili.com/<真实动态号>"` → 打开动态详情页，
     日志有 `deeplink` 的路由行与跳转行；
  2. 同上换成伪造短码 `https://b23.tv/zzzzzzzz` → 提示「链接可能已失效或无法识别」，日志有
     「短链未返回可跟随的 Location」；
  3. `https://bili2233.cn/BV1GJ411x7h7`（实测有效）→ 仍打开视频页（回归检查）；
  4. 5 个短链域各点一次，确认没有「点了没反应」。
- L2（人工，交用户）：手表上从浏览器「在应用中打开」点 5 个域的真实分享链接，动态链接要能进动态详情。
  台账 `docs/review/fix-progress.md:907` 那条「未验证」在这次修完后一并划掉。

#### 回评话术

> 短链解析修了四处：拿不到跳转地址时以前是彻底没反应，现在会提示「链接可能已失效或无法识别」；
> 短链或直链指向动态的（`t.bilibili.com/…`、`/dynamic/…`）以前一律识别不了，现在会进动态详情页；
> 另外 4 个短链域的跟随白名单补齐了；异步跳转也不会再因为入口页已经关掉而丢掉目标。
> 课程、文集这类链接仍然打不开，会明确提示识别不了。

#### 派单卡 B5

```text
目标：#478 bili2233.cn 直链无法解析
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：AndroidManifest.xml:254-283、DeepLinkPolicy.kt:33、NetWorkUtil.java:263、GetIntentActivity.kt:38-49、DeepLinkDispatcher.kt:132-147、GetIntentActivity.kt:43、DeepLinkRoute.kt:207-270、DynamicInfoActivity.kt:33-36、DynamicApi.java:820、OpusInfoActivity.kt:90-93
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

## 组 C · 界面外观：字号 · 行距 · 边距 · 布局 · 圆屏

> 纯视觉与排版的观感类问题。本组 7 条：C1 #480、C2 #469、C3 #464、C4 #459、C5 #456、C6 #446、C7 #481。

### C1 · #480 大 R 角挡住时间和左上角，想要「只应用上边距」

- 反馈：#480，XNM（`uws6137_1h10_64b`，sdk 27），26.12.07，品类 suggestion，正文「建议在界面边距的功能
  详细一些，华强北手表那个大R角挡住时间和左上角的内容，能弄一个只应用上面边距的选项吗」。
- 对话：维护者已回「可以的」，用户在等这个选项。
- 定案（2026-12-07 用户选择）：**把「界面边距」拆成 横 / 上 / 下 三格**，旧「纵向」值在迁移时同时
  填给上、下（老用户观感不变）；新增 `paddingTop_percent` / `paddingBottom_percent` 两个键。

![C1 · #480 图示](assets/c1-480.png)

#### 判读

现在的「界面边距」是一对百分比：横向同时作用于左右，纵向同时作用于上下。大 R 角手表上用户真正需要
的是「往下让一截，别把宽度也削掉」——横向留白对圆角没有帮助，只是白白损失横向内容宽度。好消息是
渲染层**早就不对称支持**：`BaseActivity` 里有独立的 `userPaddingT` / `userPaddingB` 两个字段
（`BaseActivity.kt:201-203`、`applyUserPadding()` 里各用各的），只差「算法给上下不同值」和「设置项
能分别输入」。所以这是一次**上层的模型升级**，不是布局改造。

#### 源码定位

| 事实 | 位置 |
| --- | --- |
| 设置项声明（横向键 + 第二个键 = 纵向） | `app/src/main/java/com/RobinNotBad/BiliClient/activity/settings/AppearanceTree.kt:235-239`（`Kind.PAIR_INT`、`SettingsKeys.PADDING_H`、`key2 = SettingsKeys.PADDING_V`、`Effect.PADDING_PAIR`） |
| 设置行的构建（一行两框） | `activity/settings/SettingGroupActivity.kt:415-422`（`"pair_input"` + `SettingsAdapter.PairInputExtra`） |
| 输入落盘与夹取（0~30，越界静默丢弃） | `activity/settings/SettingGroupActivity.kt:581-586`（`if (value !in 0..30) return`） |
| 两个键的定义 | `util/SettingsKeys.kt:24-25`（`PADDING_H = "paddingH_percent"`、`PADDING_V = "paddingV_percent"`） |
| 边距算法（纵向上下同值） | `util/view/RoundInsets.kt:47-58`：`val v = screenHeightPx * padVPercent...`，`Insets(left = h, top = v, right = h, bottom = v + extraBottom)` |
| 百分比上限常量 | `util/view/RoundInsets.kt:24-25`（`MAX_PADDING_PERCENT = 30`） |
| 圆屏额外让底 | `util/view/RoundInsets.kt:22`（`ROUND_EXTRA_BOTTOM_RATIO = 0.03f`）、`:56` |
| 应用点 1：普通页面 | `activity/base/BaseActivity.kt:186-210`（`RoundInsets.compute(...)` → `userPaddingH/T/B`） |
| 应用点 1 的落地（T/B 本就分开） | `activity/base/BaseActivity.kt:263-271`（`content.setPadding(userPaddingH, userPaddingT, userPaddingH, userPaddingB)`） |
| 应用点 2：伪装页 | `activity/disguise/DisguiseRoundPadding.kt:33-34` |
| 应用点 3：终端弹窗 | `util/TerminalDialog.kt:944-945` |
| 圆屏预设（写死 横向 5 / 纵向 3） | `activity/settings/SettingGroupActivity.kt:636-640`（`applyRoundMode`） |
| 恢复默认（清两个键） | `activity/settings/SettingGroupActivity.kt:614-626`（`resetLayout`） |
| 一行两框的适配器实现（三框要照它抄） | `adapter/SettingsAdapter.kt:89`（`PairInputExtra` 注释）、`:131-132`（`TYPE_PAIR_INPUT` 建 holder）、`:224-225`（类型号 11）、`:243`（`"pair_input" to TYPE_PAIR_INPUT`）；布局 `app/src/main/res/layout/cell_setting_pair_input.xml` |
| 相关文案 | `app/src/main/res/values/strings.xml:42`（`desc_setup_ui_padding`）、`:60`（`setting_ui_padding_pair`「界面边距」）、`:1431-1432`（`settingtext_settinggroupactivity_016/017` 横向 / 纵向） |

#### 改法

1. **键**：在 `util/SettingsKeys.kt:24-25` 旁新增 `PADDING_TOP = "paddingTop_percent"`、
   `PADDING_BOTTOM = "paddingBottom_percent"`。`PADDING_V` **保留但降级为迁移来源**，不再作为主键写。
2. **算法**：`RoundInsets.compute` 签名改成
   `compute(screenWidthPx, screenHeightPx, padHPercent, padTopPercent, padBottomPercent, round)`，
   `top = padTopPercent 夹取后换算`、`bottom = padBottomPercent 换算 + extraBottom`；`MAX_PADDING_PERCENT`
   不变，仍夹 0~30。`RoundInsetsTest` 补齐四组用例：只上行、只下行、上下不等、越界夹取。
3. **三处调用同步改**：`BaseActivity.kt:186-192`、`DisguiseRoundPadding.kt:33-34`、`TerminalDialog.kt:944-945`。
   三处都改成读（横 / 上 / 下）三个键——**别再各写一份读取逻辑**，在 `RoundInsets` 里加一个
   `readPercents(getInt)` 之类的薄封装，把「旧 `PADDING_V` 迁移」只实现一次。
4. **迁移**：读取封装首次运行发现 `paddingTop_percent` / `paddingBottom_percent` 都不存在、而旧
   `paddingV_percent` 有值 → 把旧值同时写进上、下，之后只读新键。这样老用户升级后观感逐像素不变，
   只有去设置页才会看到「纵向」变成了「上 / 下」两格。
5. **设置项**：`AppearanceTree.Kind` 加 `TRIPLE_INT("triple_input")`（Node 增加 `key3`），
   `SettingsAdapter` 照 pair 抄一套：`TYPE_TRIPLE_INPUT` + `TripleInputHolder` + 新布局
   `cell_setting_triple_input.xml`；`SettingGroupActivity` 里 `Kind.TRIPLE_INT ->` 构建三框行，
   沿用 0~30 夹取。若三框在手表窄屏上挤，**回落方案**：拆成「横向」「上边距」「下边距」三个独立
   `INPUT_INT` 行，零适配器改动。
6. **预设与默认**：`applyRoundMode`（`SettingGroupActivity.kt:636-640`）改成 横 5 / 上 3 / 下 0
   （底部 3% 仍由 `ROUND_EXTRA_BOTTOM_RATIO` 补）；`resetLayout`（`:614-626`）把三个键一起清 0。
7. **文案**：`desc_setup_ui_padding`（`strings.xml:42`）改成「第一个横向、第二个上边距、第三个下边距，
   单位百分比，超过 30 不会保存」；`settingtext_settinggroupactivity_016/017` 补「（上）」「（下）」
   并新增下边距标题；`AppearanceTree.kt:238` 的 keywords 补「上边距 顶部 下边距 底部 R角 圆角」。

#### 不做什么

- 不做「纵向只作用于顶部」的语义替换（那是另一个选项，会改变所有现有用户的观感，已否）。
- 不动 `applySystemBarInsets()`（`BaseActivity.kt:284` 起）：那是系统栏避让，与用户边距互不覆盖。
- 不动 `ROUND_EXTRA_BOTTOM_RATIO` 的 3%：圆屏底部补偿与「下边距」是两个概念。
- 不给「顶栏高度」（`SettingsKeys.TOPBAR_HEIGHT`）加联动：用户被挡的是整块内容，不是单条顶栏。

#### 验证

- L0：`./gradlew.bat :app:testStandardDebugUnitTest`（`RoundInsetsTest` 新增用例）+ `./gradlew.bat :app:assembleDebug`。
- L1：Debug 包装机，进「设置 → 布局与尺寸 → 界面边距」只改上边距为 10，返回列表页看
  `adb logcat` 里 `BaseActivity` 的「界面边距已应用到内容容器：h=… t=… b=…」（`BaseActivity.kt:267-270`），
  确认 h 不变、t 变大、b 不变；再验证老存档升级后 t=b=旧值。
- L2（交人工）：华强北那类大 R 角真机上把上边距调到能避开时间的位置，看左上角内容与时间是否不再互压；
  圆屏表盘上确认底部没有多出一截空白。

#### 回评话术

> 界面边距现在拆成「横向 / 上边距 / 下边距」三项了，你可以只把上边距调大，横向不用动——大 R 角挡住的
> 那块内容就能整体往下让开，同时不损失左右宽度。原来设过的纵向边距会自动同时算到上下，看不出变化。

#### 派单卡 C1

```text
目标：#480 大 R 角挡住时间和左上角，想要「只应用上边距」
状态：已定案，可直接开工（已定案 · 2026-12-07 验收通过）
要碰的文件：BaseActivity.kt:201-203、AppearanceTree.kt:235-239、SettingGroupActivity.kt:415-422、SettingGroupActivity.kt:581-586、SettingsKeys.kt:24-25、RoundInsets.kt:47-58、RoundInsets.kt:24-25、RoundInsets.kt:22、BaseActivity.kt:186-210、BaseActivity.kt:263-271
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### C2 · #469 新版本字号太大显示重叠，经典样式下行距与配色也不对

- 反馈：OPPO（OWW211），sdk 30，26.12.01，品类 bug，正文「新版本字号太大显示重叠看不清」。
- 对话要点：维护者「emm 有图片吗」→ 用户「我用的手表 屏幕太小 行数间隔太大 截不了图」→
  维护者「好的，可以尝试切换到经典样式」→ 用户「经典配色不对啊，推荐动态这行不是灰色吗」→
  维护者「确实，当时验收的时候没注意，等下版本修复」→ 用户「能退回上版本吗 现在用的有点难受」
  「不对，经典行距还是太大了」→ 维护者「可以尝试开一下玻璃质感来缓解，若还是不好看可一下一个
  普通版本的旧版本下载」「尽力修复（」。
- 用户 2026-12-08 的验收选择：**字号** = 给受影响的元素补 `android:textSize="?attr/reBiliTextSize*"`，
  跟着界面风格走；**行高** = `wrap_content` + `android:minHeight="20dp"`；**颜色** = 按源码全量排查，
  凡是被压成主文字色的次要行统一改回灰色。
- 用户另补两条：① 经典模式 + 经典菜单 + 经典配色下，**菜单是粉色的按钮**，而「全经典的菜单是纯文字」；
  ② 经典下**卡片背景色发黑**，理应是灰色（「你看 git 历史就知道」）。强调色本身经查证从未改过，
  用户 2026-12-08 决定**保持 #FF6699 不动**，只修被它拖下水的两处（见判读 8、9 与后两节）。

![C2 · #469 图示](assets/c2-469.png)

#### 判读

1. **字号不是某次发版改大的，是主题默认值一直在压着它**：`res/values/styles.xml:104-106` 的
   `TextViewStyle` 只写了一条 `android:textSize="14sp"`，它被 `res/values/themes.xml:51` 挂成
   `android:textViewStyle`。`textViewStyle` 是 TextView 的 defStyle，解析出来的 textSize 会被当成
   「这个控件自己写的 textSize」，**压过 `android:textAppearance` 里的字号**。本项目已经实测过这条：
   `docs/review/fix-progress.md:325-333` 记录「textViewStyle 的 textSize 会压过 textAppearance」，
   当时的修法就是给那两行补 `android:textSize="?attr/reBiliTextSizeCardCaption"`。
2. **七套配色各有一份 `TextViewStyle*`，全部写 14sp**：`TextViewStyleZhihu`（`themes.xml:243-246`）、
   `TextViewStyleIQIYI`（`:364-367`）、`TextViewStylePurpleFantasy`（`:485-488`）、
   `TextViewStyleRainbow`（`:606-609`）、`TextViewStyleClassicGray`（`:727-730`）、
   `TextViewStyleTerminal`（`:844-847`），挂载点 `themes.xml:99` / `:196` / `:317` / `:438` /
   `:559` / `:680` / `:808`。所以这不是某一套配色的问题，是全站性的。
3. **影响面（脚本扫 `app/src/main/res/layout` 全量统计）：112 个元素 / 58 个布局写了
   `android:textAppearance="@style/TextAppearance.ReBili.*"` 却没写 `android:textSize`，
   逐个渲染成 14sp。按角色分：`PageTitle` 51（设计就是 14sp，视觉无差）、`PageClock` 50、
   `CardTitle` 7、`SegmentedLabel` 4。**真正被放大的是后三类共 61 处**，其中非顶栏的 11 处是：
   `activity_bangumi.xml:71` / `:81` / `:91` / `:104`（分段条，设计 12sp）、
   `cell_dynamic.xml:25`（动态卡作者名）、`cell_file_entry.xml:37`、`cell_setting_input.xml:23`、
   `cell_setting_nav.xml:29`、`cell_setting_pair_input.xml:30`、`cell_up_list.xml:32`、
   `fragment_video_info.xml:55`（设计 13sp / 经典 11sp），其余 50 处是各页顶栏时钟（设计 11sp）。
4. **「经典行距还是太大」是同一个机制**：`res/values/themes_ui_style.xml:95-107` 里经典覆盖层压的是
   `reBiliTextSize*` 这些属性，而它们只被 `TextAppearance.ReBili.*`（`styles_m3_pages.xml:5-52`）
   引用；字号被 `textViewStyle` 压掉之后，压缩属性的作用就消失了——**经典与 Material 3 渲染出来是同
   一个 14sp**，于是「切到经典也没变小」。
5. **「经典配色不对，这行不灰」是同一机制的颜色面**：`PageClock` / `CardCaption` / `SegmentedLabel`
   三个角色在 `styles_m3_pages.xml:17` / `:41` / `:48` 写的是 `?attr/colorOnSurfaceVariant`（次要色），
   而六套 `TextViewStyle*` 里还写了 `android:textColor`（各自的主文字色，如 `themes.xml:244` 的
   `@color/zhihu_text_primary_dark`、`:729` 的 `@color/classic_gray_text_primary_dark`、`:845` 的
   `@color/terminal_textwhite`），同样压过 textAppearance 的颜色 → 该灰的行显示成主文字色。
   基座 `TextViewStyle`（`styles.xml:104`）没有 textColor，所以默认粉色档不受颜色这半影响。
6. **不能靠删样式解决颜色**：布局里 688 个 `TextView` 元素，其中 401 个既没写 `android:textColor` 也没写
   `android:textAppearance`，全靠 `TextViewStyle*` 的 textColor 兜底。删掉会把 401 处的颜色一起变掉，
   所以颜色只做「给该灰的 54 处补显式 textColor」。
7. **「重叠看不清」的直接来源是固定行高**：动态卡底部动作行四行都是
   `android:layout_height="20dp"`（`cell_dynamic.xml:140` / `:158` / `:172` / `:187`），配的是
   `textSize="14sp"`（`:146` / `:164` / `:181` / `:196`）——14sp 的字塞进 20dp 的框，
   系统字体再放大就裁字。
8. **菜单被主色铺满，是覆盖层把主题自带的按钮样式顶掉了**：经典菜单一直是**纯文字行**——
   `MenuStyle.kt:82-86` 让「跟随界面风格」在经典下解析成 `TEXT`，`MenuActivity.kt:730-731`
   据此走 `textRow()`（`:746` 的 `MaterialButton(this)`，不带图标）。它看着「没底」是因为主题
   按钮默认底色本来就极暗：`themes.xml:860-863` 的 `ButtonStyleTerminal` 用
   `backgroundTint=@color/wear_button_terminal`，而 `res/color/wear_button_terminal.xml:3-6`
   的默认态是 `@color/terminal_card_bg`（`colors.xml:494` = `#cc262626`），压在纯黑上约 `#1F1F1F`。
   变粉发生在 `a9f61fee` 之后：`themes_ui_style.xml:61` 把 `materialButtonStyle` 换成
   `@style/ButtonStyle.Classic`，而它（`:39-51`）的 `backgroundTint=?attr/colorPrimary`，
   经典调色板（`:257-276`）又把 `colorPrimary` 定成 `terminal_accent` `#FF6699`。
9. **卡片底发黑，是「跟随配色」时拿到一个带透明度的角色**：卡片底原本写死 `@color/card_dark`
   （`colors.xml:39` = `#2A2A35`，不透明，见 `1606d94a` 的 `CardStyle.Classic`）；`a9f61fee`
   为了「换配色时卡片跟着变」把它改成 `?attr/colorSurfaceContainer`（`themes_ui_style.xml:20`）。
   该角色在经典终端这套调色板里是 `@color/terminal_card_bg`（`:270`）= `#cc262626`，**带 80% 不透明度**，
   叠在 `terminal_bgblack` `#000000` 上约 `#1F1F1F`，于是卡片像没有背景。其余六套配色的同一角色
   都是不透明灰（`card_dark` / `zhihu_card_dark` / `classic_gray_card_dark` …），所以只有
   「经典 + 经典终端」这一格会黑。
10. **强调色本身不动**：git 取证见后一节，`#FF6699` 自落地起没变过，用户 2026-12-08 明确「不改，保持
    #FF6699」。本批只修它拖下水的两处（菜单铺满、卡片发黑），不碰任何色值。

#### 源码定位

| 位置 | 事实 |
| --- | --- |
| `res/values/styles.xml:104-106` | 基座 `TextViewStyle` 只写 `android:textSize="14sp"`，父样式 `Widget.AppCompat.TextView` |
| `res/values/themes.xml:51` | `android:textViewStyle` 指向 `@style/TextViewStyle`（其余六个挂载点见判读 2） |
| `res/values/stylethub.xml` → `res/values/themes.xml:243-246` 等六处 | 六套配色的 `TextViewStyle*`：14sp + 写死的主文字色 |
| `res/values/styles_m3_pages.xml:5-52` | 六个 `TextAppearance.ReBili.*`：字号指 `?attr/reBiliTextSize*`，次要色指 `?attr/colorOnSurfaceVariant` |
| `res/values/attrs_ui_style.xml:43-65` | `reBiliTextSize*` 等属性的声明 |
| `res/values/themes_base.xml:29-42` / `values-notnight/themes_base.xml:32-38` | Material 3 侧的字号默认值 |
| `res/values/themes_ui_style.xml:95-107` | 经典覆盖层压的六档字号与 `reBiliCardMetaAlpha` |
| `res/values/dimens.xml:22-26` / `values-w300dp/dimens.xml:5-9` | `text_topbar` 14 / `text_title` 15 / `text_subtitle` 13 / `text_body` 12 / `text_caption` 11sp（宽表 +1） |
| `res/values/cell_dynamic.xml:140` / `:158` / `:172` / `:187` | 动作行四行固定 `layout_height="20dp"` |
| `res/values/cell_dynamic.xml:146` / `:164` / `:181` / `:196` | 同一四行的 `android:textSize="14sp"` |
| `docs/review/fix-progress.md:325-333` | 本项目对「textViewStyle 压过 textAppearance」的既有实测与修法 |
| `ui/appearance/UiStyle.kt:89-95` | 经典风格只在 `BaseActivity.onCreate` 里叠一次覆盖层，不改布局 |
| `ui/appearance/MenuStyle.kt:82-86` | 「跟随界面风格」在经典下解析成 `TEXT`（纯文字行，无图标） |
| `activity/MenuActivity.kt:730-731` / `:746` | `menuRow()` 按档位选 `navigationRow()` 或 `textRow()`；`textRow()` 就是不带图标的 `MaterialButton(this)` |
| `themes_ui_style.xml:61` | 经典覆盖层把 `materialButtonStyle` 换成 `@style/ButtonStyle.Classic` |
| `themes_ui_style.xml:39-51` | `ButtonStyle.Classic`：`backgroundTint=?attr/colorPrimary`、文字 `?attr/colorOnPrimary` |
| `themes.xml:860-863` | 主题自带的 `ButtonStyleTerminal`：`backgroundTint=@color/wear_button_terminal` |
| `res/color/wear_button_terminal.xml:3-6` | 默认态 `@color/terminal_card_bg`、选中态 `@color/wear_pink_primary_container` |
| `colors.xml:494` | `terminal_card_bg` = `#cc262626`（80% 不透明） |
| `themes_ui_style.xml:20` | `CardStyle.Classic` 的 `cardBackgroundColor=?attr/colorSurfaceContainer`（`a9f61fee` 改的） |
| `themes_ui_style.xml:270` | 经典终端调色板把 `colorSurfaceContainer` 定成 `@color/terminal_card_bg`（半透明） |
| `colors.xml:39` | `card_dark` = `#2A2A35`：`1606d94a` 时期经典卡片的底色 |

#### 改法

1. **补字号（61 处）**：给 `PageClock`（50 处）补 `android:textSize="?attr/reBiliTextSizePageClock"`、
   给 `CardTitle`（7 处）补 `?attr/reBiliTextSizeCardTitle`、给 `SegmentedLabel`（4 处）补
   `?attr/reBiliTextSizeSegmentedLabel`。`PageTitle` 的 51 处不动：它设计就是 14sp（`themes_base.xml:29-42` 与
   `themes_ui_style.xml:98` 都是 `text_topbar`），补了也不变，白添改动。
2. **补次要色（54 处）**：给 `PageClock` 与 `SegmentedLabel` 这两类元素补
   `android:textColor="?attr/colorOnSurfaceVariant"`，与 `styles_m3_pages.xml:17` / `:48` 的设计值对齐。
   `CardTitle` 的设计色是 `?attr/colorOnSurface`（主文字色），现状本来就是对的，不补。
3. **行高**：`cell_dynamic.xml` 那四行动作行改 `android:layout_height="wrap_content"` 并加
   `android:minHeight="20dp"`；同一文件里 `:36-48` 的时间行、`cell_video_list.xml` 的元信息行已经是
   自带 `textSize` 的，只在 L1 复核有没有同类固定高度。
4. **回归护栏**：在 `tools/` 下加一个静态检查脚本（与 `tools/appearance/gen_light_mode.py` 同目录），
   扫描 `res/layout` 并要求「写了 `TextAppearance.ReBili.*` 就必须写 `android:textSize`」的例外清单为空
   （`PageTitle` 51 处进白名单），接入 `docs/agents/testing.md` 的 L0 步骤。
5. **文案**：本节不新增用户可见字符串——字号与颜色没有面向用户的字面量。
6. **经典菜单改回纯文字**：删掉 `themes_ui_style.xml:61` 那一行（不再把 `materialButtonStyle` 换成
   `ButtonStyle.Classic`），按钮回到主题自带的 `ButtonStyleTerminal` / 各配色自带的 `ButtonStyle*`，
   默认底就回到 `#1F1F1F` 那一档「近无底」；同时给 `textRow()`（`MenuActivity.kt:746`）补
   `gravity = Gravity.CENTER` + `textAlignment = View.TEXT_ALIGNMENT_CENTER`，让文字居中。
   不改 `item_menu_destination.xml`（那是图标行的布局），也不新增菜单档位。
7. **卡片底回到不透明灰**：`CardStyle.Classic` 的 `cardBackgroundColor` 不再取
   `?attr/colorSurfaceContainer`，改回固定的 `@color/card_dark`（`#2A2A35`）；描边仍取
   `?attr/colorOutlineVariant`（`themes_ui_style.xml:25`）。其余六套配色与 Material 3 一侧不动。
8. **对照图**：`outputs/ui/classic-fixed-preview-469.png`（模拟渲染）、`outputs/ui/classic-menu-plain-469.png`
   （菜单三形态）、`outputs/ui/palette-compare-469.png`（两套风格色值表）、`outputs/ui/card-bg-469.png`
   （三种卡片灰）。图只用于验收对照，色值都以 `res/values` 为准。

#### 关于「经典配色的强调色是粉色」

用户要求「查 git 历史，原来不是这样的」。查证结果是**这套强调色自落地起就是 B站粉，从未是别的颜色**：

| 事实 | 证据 |
| --- | --- |
| `terminal_accent` = `#FF6699`，自 3b12a964 起没变过 | `res/values/colors.xml:503`；`git log -S"terminal_accent"` 只命中 3b12a964 |
| 经典调色板把 `colorPrimary` 映射回它，自 5c2c2240 起没变过 | `themes_ui_style.xml:258` / `:261` / `:264` |
| 经典按钮底色一直是同一个粉：1606d94a 用 `@color/pink`（`colors.xml:111` = `#FF6699`），a9f61fee 换成 `?attr/colorPrimary`（同色） | `themes_ui_style.xml:40` |
| 相同配色在 Material 3 侧是**柔粉** `wear_pink_primary` = `#FFB1C5` | `colors_wear_m3.xml:15`、`themes.xml:770` |
| 经典终端主题落地提交的说明就写着「主粉调为 B 站粉 #FF6699」 | 3b12a964 提交信息 |

所以能观察到的差异只有一处：**同一个配色在 Material 3 侧是柔粉 #FFB1C5，切到经典后变回高饱和的 #FF6699**，
观感上像「一进经典就突然变粉」。

用户 2026-12-08 的结论：**不改色值，保持 `#FF6699`**。真正扎眼的不是这个色值，而是它被大面积铺在了
菜单行上（判读 8）——所以本批只改「谁在用它」，不动它本身。若将来仍要调色，改动点仍是三处同改：
`ColorScheme.kt:344-384`（`ClassicTerminal` 色表）、`themes.xml:769-779`（`Theme.ClassicTerminal`）、
`themes_ui_style.xml:257-276`（Terminal 调色板）。

#### 关于「全经典的菜单」与「卡片底发黑」的两张对照图

用户验收时看的就是这两张（模拟渲染，色值取自 `res/values`）：

- `outputs/ui/classic-menu-plain-469.png`：粉块 / 回退主题按钮色 / 完全透明 三形态，用户选**回退主题按钮色**，
  并要求**文字居中**。
- `outputs/ui/classic-fixed-preview-469.png`：现状与修复后的菜单页 + 动态页并排（菜单纯文字居中、卡片底 `#2A2A35`）。

#### 不做什么

- 不把经典菜单改成「素列 / 图标行」：用户明确「全经典的菜单是纯文字啊」，素列那套（`MenuStyle.LINE`，
  带图标与 1px 分隔线）不用于经典跟随档。
- 不改任何配色色值（`#FF6699` 保持不变）。
- 不动 `TextViewStyle*` 里的 `android:textSize="14sp"`：布局里大量没写 `textAppearance` 的
  `TextView` 靠它给默认字号，删掉等于全站重排一遍。
- 不删 `TextViewStyle*` 里的 `android:textColor`：401 处没写颜色的 `TextView` 靠它兜底（判读 6）。
- 不改 `reBiliTextSize*` 的六个取值（`dimens.xml:22-26` / `values-w300dp`），那是外观模块的既定标尺。
- 不动 `PageTitle` 的 51 处，不改播放器与闪屏的字号。
- 不改颜色常量（`terminal_accent` / `#FF6699` 一律不动）。
- 不动 `item_menu_destination.xml`（图标行布局）与 `MenuStyle` 的档位定义，只删覆盖层那一行按钮样式替换。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug` + `:app:testStandardDebugUnitTest`；新增的静态检查脚本输出
  「缺 textSize 的 ReBili textAppearance = 0（白名单 51）」。
- **L1 设备可观测**：Debug 包 `adb shell uiautomator dump` 抓控件树，比对同一控件改前改后的 `bounds` 高度
  （11sp 与 14sp 在 320dpi 下相差约 6px），并确认顶栏时钟、动态卡作者名的 `text` 与 `bounds` 不再互相覆盖；
  颜色用 `android_find_text` 的截图取色，确认次要行是 `colorOnSurfaceVariant` 的灰而不是主文字色。
- **L2 人工验收**：手表上看①顶栏时钟与页面标题不再一样大；②动态卡底部「评论 / 分享 / 删除」不裁字、不重叠；
  ③设置页导航行、番剧分段条、视频详情页标题行都变回紧凑；④经典与 Material 3 切一次，字号确实跟着变；
  ⑤系统字体调到最大再进推荐页与动态页，20dp 那四行不再被切；⑥经典下菜单是**纯文字、居中、底下不是粉块**；
  ⑦经典下卡片与页面底能看出分界（卡片底 `#2A2A35`，页面底 `#000000`）；⑧切回 Material 3 后按钮仍是柔粉，
  两套风格各自成立。

#### 回评话术

> 字号变大不是发版改大的，是主题里一个默认字号把各处的设计字号压住了，所以每套配色、经典和 Material 3 全都按 14sp 渲染，卡片里的固定行高就挤不下了。这一版把被压住的 61 处逐个补回设计字号、把该灰的次要行改回灰色，动态卡底部那几行也改成自适应高度。切到经典后字号会跟着变小。

#### 派单卡 C2

```text
目标：#469 新版本字号太大显示重叠，经典样式下行距与配色也不对
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：styles.xml:104-106、themes.xml:51、themes.xml:243-246、themes.xml:99、activity_bangumi.xml:71、cell_dynamic.xml:25、cell_file_entry.xml:37、cell_setting_input.xml:23、cell_setting_nav.xml:29、cell_setting_pair_input.xml:30
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### C3 · #464 视频卡片标题行间距太大

#### 反馈原文

- 正文：「视频卡片的标题行间距太大了」。
- 对话：维护者「有图片吗」→ 用户「比之1201版本 标题的行间距明显大了」→ 维护者「确实，这边已经定位,正在修复」→
  用户「不止标题 只要文字超过一行貌似都这样」。
- 设备：OPPO OWW212 / sdk 30 / version_code 26120701（26.12.07）/ mid 0 / waiting_dev；日志 891 字符，
  内容只有 atomgit 404 与域名解析失败，与本条无关。

![C3 · #464 图示](assets/c3-464.png)

#### 判读

1. **是真回归，而且只在 sdk ≥ 28 出现**。26.12.03 的 Material 3 适配（`eba8f358`，本项目第一个、也是唯一一个
   引入 `lineHeight` 的提交）把六个文本样式挂到了 Material3 文本角色上，那些角色在 `material-1.12.0.aar` 的
   `res/values-v21/values-v21.xml` 里用 `android:lineHeight` 写死了行高；`android:lineHeight` 是 API 28 才有的
   属性，低版本系统忽略它，所以同一条反馈不会在老手表上出现。
2. **当时清不掉，是因为清错了属性名**。六个样式只写了不带命名空间的 `lineHeight`（`styles_m3_pages.xml` 的
   `:6`、`:16`、`:24`、`:31`、`:39`、`:46`）。那是 Material 给自己 `MaterialTextView` 用的属性（aar 里
   `declare-styleable name="MaterialTextView"` 同时声明了 `android:lineHeight` 与 `lineHeight`），普通
   `TextView` 只读 `android:lineHeight`，于是固定行高照旧从父角色继承下来。
3. **行高与字号的落差就是反馈里的「明显大了」**。父角色的字号/行高是：TitleSmall 14sp→20sp、TitleMedium
   16sp→24sp、BodyMedium 14sp→20sp、BodySmall 12sp→16sp、LabelSmall 11sp→16sp、LabelMedium 12sp→16sp。
   手表端字号本来就压到 11~14sp，行高却是手机的 16~24sp，多行文字自然被撑开。
4. **「不止标题」有据**：全工程 `res/layout*` 里挂了这六个样式的元素共 161 处（71 个布局文件），其中 112 处
   自己没写 `android:textSize`，完全吃样式里的字号与行高；动态卡正文、简介、设置项标题都在内。
5. **12.01 为什么正常**：26.12.01 的版本号提交是 `3ec627cf`，那个提交里 `res/values/styles_m3_pages.xml`
   还不存在；`cell_video_list.xml` 的 `text_title` 当时只有 `android:textSize="@dimen/text_caption"`，既没有
   `android:textAppearance`，也没有粗体。所以「脱离 Material3 角色」不是新设计，而是**把观感还原到 12.01**。
6. **粗体会一起消失，这是同一次还原的一部分**：TitleSmall / TitleMedium / LabelSmall / LabelMedium 四个父角色
   自己都写 `android:textStyle` 为 bold，摘掉父级后 `PageTitle` 以外的 `PageClock`、`CardTitle`、`SegmentedLabel`
   会变成常规字重。`PageTitle` 不受影响——它在 `styles_m3_pages.xml:9` 自己写了 bold。
7. **经典风格也中招**（与 #469 的第二问同源）：`themes_ui_style.xml:85-107` 只换字族、字距、字号与次要色 alpha，
   行高不在它管的地方，所以「经典」一样被撑开。
8. 已排除的旁支：`dimens.xml` 与 `values-w300dp/dimens.xml` 自 12.01 未动；`TextViewStyle` /
   `TextViewStyleLight` 的 14sp 从 12.01 就在；全工程没有全局行距设置（`setLineSpacing` 只在
   `ShortVideoNewUi.kt:826` 用过一次，布局里 10 处 `lineSpacingExtra` 是逐控件硬写，均与这条反馈无关）。

#### 源码定位

| 位置 | 事实 |
| --- | --- |
| `app/src/main/res/values/styles_m3_pages.xml:5-13` | `TextAppearance.ReBili.PageTitle`，parent = `TextAppearance.Material3.TitleMedium`；`:6` 只写了不带命名空间的 lineHeight |
| `app/src/main/res/values/styles_m3_pages.xml:15-21` | `PageClock`，parent = `LabelSmall`；`:16` 同上 |
| `app/src/main/res/values/styles_m3_pages.xml:23-28` | `Body`，parent = `BodyMedium`；`:24` 同上 |
| `app/src/main/res/values/styles_m3_pages.xml:30-36` | `CardTitle`，parent = `TitleSmall`；`:31` 同上（视频卡片标题用的就是它） |
| `app/src/main/res/values/styles_m3_pages.xml:38-43` | `CardCaption`，parent = `BodySmall`；`:39` 同上 |
| `app/src/main/res/values/styles_m3_pages.xml:45-52` | `SegmentedLabel`，parent = `LabelMedium`；`:46` 同上 |
| `material-1.12.0.aar / res/values-v21/values-v21.xml` | `TextAppearance.M3.Sys.Typescale.*` 同时写 `lineHeight` 与 `android:lineHeight`（TitleMedium 24sp、TitleSmall 20sp、BodyMedium 20sp、BodySmall 16sp、LabelSmall 16sp、LabelMedium 16sp）；同名角色的 `res/values/values.xml` 版本没有行高 |
| `material-1.12.0.aar / res/values/values.xml` | `TextAppearance.M3.Sys.Typescale.TitleSmall` / `TitleMedium` / `LabelSmall` / `LabelMedium` 都带 `android:textStyle` = bold |
| `app/src/main/res/layout/cell_video_list.xml:41-54` | 视频卡片标题：`:43` textAppearance = CardTitle、`:50` textSize = `@dimen/text_caption`、`:48` maxLines = 2 |
| `app/src/main/res/values/styles.xml:114` | `TextAppearance.ReBili.SegmentedTab`，parent = `TextAppearance.Material3.LabelMedium`（本次按用户口径**不动**） |
| `app/src/main/res/values/styles.xml:45` | 按钮样式里 `android:textAppearance` = `TextAppearance.Material3.LabelLarge`（**不动**） |
| 8 处布局直引 Material3 角色 | `activity_confirm_dialog.xml:16`、`activity_dialog.xml:16`、`activity_list_dialog.xml:12`、`activity_input_dialog.xml:16`、`activity_menu.xml:27`、`item_dialog_terminal.xml:34`、`item_menu_destination.xml:11`、`layout_dialog_terminal.xml:28`（**不动**） |
| `app/src/main/res/values/themes_base.xml:27-42` | 六个样式引用的字号 / 字族 / 字距主题属性都在这里给默认值，摘父级后仍然沿用 |
| `app/src/main/res/values/themes_ui_style.xml:85-107` | 经典风格的覆盖层，只改字族 / 字距 / 字号 / 次要色 alpha，注释 `:86` 写明「字重不在这里动」 |
| `app/src/main/java/com/RobinNotBad/BiliClient/ui/appearance/AppearanceApplier.kt:55-65` | 内容视图遍历入口：字体、圆角、描边三件都在默认值时立即 return，默认零开销 |
| `app/src/main/java/com/RobinNotBad/BiliClient/ui/appearance/AppearanceApplier.kt:20-21` | 注释记录了踩过的坑：维度属性用 `?attr/` 间接层，真机上圆角变成 0 —— 行距改走运行时遍历的原因 |
| `app/src/main/java/com/RobinNotBad/BiliClient/activity/base/BaseActivity.kt:173` / `:175` | `UiStyle.applyTo(this)`、`GlassStyle.applyTo(this)` 的调用位置 |
| `app/src/main/java/com/RobinNotBad/BiliClient/activity/base/BaseActivity.kt:850-852` | `onContentChanged` → `AppearanceApplier.applyToContentView(this)` |
| `app/src/main/java/com/RobinNotBad/BiliClient/activity/settings/AppearanceTree.kt:42-52` / `:55-64` / `:67-71` | `Kind` / `Effect` / `Options` 三个枚举，新增档位各加一项 |
| `app/src/main/java/com/RobinNotBad/BiliClient/activity/settings/AppearanceTree.kt:152-163` | `card_corner` 与 `card_stroke` 两个列表项，新项插在 `:163` 之后 |
| `app/src/main/java/com/RobinNotBad/BiliClient/activity/settings/SettingGroupActivity.kt:457-468` | `Options` → 显示名与取值的映射（`CORNER` 在 `:460`） |
| `app/src/main/java/com/RobinNotBad/BiliClient/activity/settings/SettingGroupActivity.kt:528-535` | `Effect.CORNER` / `Effect.CARD_STROKE` 分支：写盘 + `recreate()` |
| `app/src/main/java/com/RobinNotBad/BiliClient/ui/appearance/AppearanceManager.kt:137-145` | `setCornerRadius` / `setCardStroke`，写盘走 `putStringSync` |
| `app/src/main/java/com/RobinNotBad/BiliClient/util/SettingsKeys.kt:108` / `:114` | `UI_CORNER_RADIUS` / `UI_CARD_STROKE`，新键放这一段 |
| `app/src/main/java/com/RobinNotBad/BiliClient/ui/appearance/CornerStyle.kt:36-65` | 档位模块样板：`KEY` / `VALUES` / `DISPLAY_NAMES` / `normalize` / `current` |
| `app/src/test/java/com/RobinNotBad/BiliClient/ui/appearance/AppearanceManagerTest.kt` | 同包单测的位置样板 |

#### 改法

按用户三项定案：**样式脱离 Material3 角色**（`q464_route = detach`）、**只改六个 ReBili 样式**
（`q464_scope = styles_only`）、**新增「行距」两档设置**（`q464_setting = yes`）。

1. 六个样式全部改成不继承任何角色（`parent` 留空），并删掉那 6 行 `lineHeight`；每个样式把行为逐条写全，
   字族 / 字距 / 字号继续走主题属性，这样经典覆盖层照旧生效：

```xml
<!-- 不继承任何角色：行高由字号自然决定；字重、字族、字距逐条写明，防将来父样式串味 -->
<style name="TextAppearance.ReBili.CardTitle">
    <item name="android:textSize">?attr/reBiliTextSizeCardTitle</item>
    <item name="android:textColor">?attr/colorOnSurface</item>
    <item name="android:textStyle">normal</item>
    <item name="android:textAllCaps">false</item>
    <item name="android:fontFamily">?attr/reBiliTypefaceMedium</item>
    <item name="android:letterSpacing">?attr/reBiliLetterSpacingTitleSmall</item>
</style>
```

   `PageTitle` 保留 `android:textStyle` 为 bold（`:9` 原本就写），其余五个写 normal。`SegmentedLabel` 的
   `android:textAllCaps` 原样保留。
2. 新增 `app/src/main/java/com/RobinNotBad/BiliClient/ui/appearance/TextLineSpacing.kt`：

```kotlin
object TextLineSpacing {
    const val KEY = SettingsKeys.UI_TEXT_LINE_SPACING
    const val STANDARD = "standard"
    const val COMPACT = "compact"
    const val DEFAULT = STANDARD
    val VALUES = listOf(STANDARD, COMPACT)
    val DISPLAY_NAMES = listOf(UiText.of("标准"), UiText.of("紧凑"))
    const val COMPACT_MULTIPLIER = 0.92f
    fun normalize(saved: String?): String = if (saved != null && saved in VALUES) saved else DEFAULT
    fun current(): String = normalize(SharedPreferencesUtil.getString(KEY, DEFAULT))
    fun needsRuntimeOverride(value: String = current()): Boolean = normalize(value) == COMPACT
    fun multiplier(value: String = current()): Float = if (normalize(value) == COMPACT) COMPACT_MULTIPLIER else 1f
}
```

3. `SettingsKeys.kt` 在 `:108` 那段加 `const val UI_TEXT_LINE_SPACING = "ui_text_line_spacing"`，注释指向
   `TextLineSpacing`。
4. `AppearanceApplier` 加第四件事（**不新增主题属性**，理由见 `:20-21` 那条注释）：把 `applyToContentView` 的
   「三件都默认就 return」扩成四件，`apply` / `hookGroup` / 新增的 text 处理都带上 `multiplier: Float?`；
   非空时对每个 `TextView` 调 `setLineSpacing(0f, multiplier)`，并 `Logu.d("appearance", ...)` 记一次档位
   （L1 靠这行日志判定是否生效）。注意 `applyToTextView` 现在只在 `typeface != null` 时被调用，要改成
   「字体或行距任一非空都进」。
5. 设置项进外观树：`AppearanceTree` 在 `card_stroke`（`:159-163`）之后加一行：

```kotlin
Node(
    "text_spacing", GROUP_THEME, Kind.LIST, R.string.setting_text_line_spacing,
    R.string.desc_setting_text_line_spacing, TextLineSpacing.KEY, default = TextLineSpacing.DEFAULT,
    effect = Effect.TEXT_SPACING, options = Options.TEXT_SPACING, keywords = "行距 行间距 文字 紧凑"
)
```

   `Effect`（`:55-64`）与 `Options`（`:67-71`）各加 `TEXT_SPACING`。
6. `SettingGroupActivity` 两处接上：`Options` 映射区（`:457-468`）加
   `AppearanceTree.Options.TEXT_SPACING -> TextLineSpacing.DISPLAY_NAMES to TextLineSpacing.VALUES`；
   `Effect` 分派区（`:528-535` 一带）加
   `AppearanceTree.Effect.TEXT_SPACING -> if (oldValue != newValue) { AppearanceManager.setTextLineSpacing(newValue); recreate() }`。
7. `AppearanceManager` 照 `:137-139` 加 `setTextLineSpacing(value)`：写盘走 `putStringSync`，键用
   `TextLineSpacing.KEY`，值先过 `TextLineSpacing.normalize`；`strings.xml` 加标题与说明两条文案，说明里写明
   「只影响正文与卡片文字，菜单行、弹窗标题沿用 Material 默认行高」。
8. 单测 `app/src/test/java/com/RobinNotBad/BiliClient/ui/appearance/TextLineSpacingTest.kt`：覆盖三件事——
   未知值回落为 `standard`；只有 `compact` 才触发运行时覆盖；`multiplier` 落在 0.8~1.0 之间；`VALUES` 与 `DISPLAY_NAMES` 等长。

#### 不做什么

- 不动 `TextAppearance.ReBili.SegmentedTab`（`styles.xml:114`）、`styles.xml:45`，也不动 8 处直引 Material3 角色的
  布局：用户选 `styles_only`，明确接受「菜单行、弹窗标题行距仍偏松」，等真有反馈再单独处理。
- 不改字号、字族、字距：`themes_base.xml:27-42` 与经典覆盖层 `themes_ui_style.xml:85-107` 保持原值。
- 不用主题属性实现行距：`AppearanceApplier.kt:20-21` 记过维度属性 `?attr/` 间接层在真机解析失败的教训。
- 不动 10 处布局里逐控件写的 `android:lineSpacingExtra` 与 `cell_setting_note.xml:12` 的 1.1 倍行距：它们不在
  这六个样式里，改了会与本次口径混在一起。
- 不给行距加第三档，也不做「按字号自适应倍率」：两档足够覆盖「太松 / 正好」，多档只会让手表的设置页变长。
- 不动 `includeFontPadding`：它是另一个观感开关，混进来会让「行距」这一项的结果说不清。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug` + `:app:testStandardDebugUnitTest` +
  `:app:testCoexistDebugUnitTest`；`grep -n "lineHeight" app/src/main/res/values/styles_m3_pages.xml` 必须为空；
  `grep -c "TextAppearance.ReBili" app/src/main/res/layout*/*.xml` 的引用总数应为 161（只换内容、不改引用）。
- **L1 设备可观测**：Debug 包装到 sdk ≥ 28 的设备，进首页后 `uiautomator dump` 取 `cell_video_list` 里
  `text_title` 的 bounds——两行标题高度应从约 40sp（20sp × 2）落到约 34sp；把「行距」切到「紧凑」后页面
  recreate，同一 bounds 应再小 8% 左右，且 `adb logcat -s BiliClient` 里出现一行行距档位日志。
- **L2 人工验收**：手表上看①两行标题、动态卡正文、设置项标题不再「松」；②`PageClock`、`CardTitle`、
  `SegmentedLabel` 变常规字重后，标题层级还分不分得清；③「紧凑」档下 11sp 小字有没有被切到上伸部 / 下伸部。

#### 回评话术

> 定位到了：26.12.03 那版把界面文字挂到了手机端的 Material 3 文本角色上，那些角色自带固定行高（比如 14sp 的字
> 按 20sp 的行高排），所以只要文字超过一行就显得很松，不止标题。现在把这几个文本样式改成不继承角色、行高跟着
> 字号走。另外在「界面与外观 → 主题」里加了「行距」，标准 / 紧凑两档，觉得还紧可以自己再收一点。
> 顺带说一句：卡片标题、左上角时间、分段条的字重会变回常规——那是 12.01 版本的样子，不是这次改坏了。

#### 派单卡 C3

```text
目标：#464 视频卡片标题行间距太大
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：values-v21.xml、styles_m3_pages.xml、cell_video_list.xml、styles_m3_pages.xml:9、themes_ui_style.xml:85-107、ShortVideoNewUi.kt:826、styles_m3_pages.xml:5-13、styles_m3_pages.xml:15-21、styles_m3_pages.xml:23-28、styles_m3_pages.xml:30-36
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### C4 · #459 未开圆屏时，观看报告 / 反馈统计的顶栏贴在右上角

- 反馈：HUAWEI Simba-AL00，sdk 27，26.12.07，品类 other，正文「在未开启圆屏模式的情况下，观看报告的顶栏返回仍然在中间」；用户追加一句「反馈统计也是」，并在后续对话里把现象说准（m6795）：「准确的来说，这两个顶栏文字靠在右上角」。维护者回「确实，修」「知道」。
- 判读：不是「居中」，是**整个标题块被右端钉在时钟左边**——箭头于是落在屏幕中间偏右，看上去像「返回键跑到中间」。三个同模板的页面一起中招。

![C4 · #459 图示](assets/c4-459.png)

#### 根因

`pageName` 只写了 `layout_toStartOf="@id/timeText"`，宽度是 `wrap_content`，**没有** `layout_alignParentStart`。RelativeLayout 里一个子 View 若只有「在某人左边」约束、没有左侧基准，水平位置就由右端反推——右端贴住时钟的左边，剩下的往右长。于是标题块紧挨着右上角的时钟，箭头落在它左边，看着就是「在中间」。

对照全站标准写法（`res/layout/activity_account_switch.xml` 那类）是三条一起写：`layout_width="match_parent"` + `layout_alignParentStart="true"` + `layout_toStartOf="@id/timeText"`——宽度铺满、左端钉住父容器、右端在时钟前截断。

**不是回归**：三个文件从出生起就缺这三条里的两条（`git show` 核对过 `e205fd02` / `efd9e973` / `41e6f1a0` 与 HEAD，`width=wrap_content`、`alignParentStart=false` 一路没变）。`activity_feedback_stats.xml:7` 的注释还写着「顶栏照 activity_feedback_detail.xml 的写法」，实际抄的时候漏了属性。

#### 源码定位

| 位置 | 事实 |
| --- | --- |
| `app/src/main/res/layout/activity_watch_report.xml:19-31` | 观看报告 · 时长页的 `pageName`：`wrap_content` + `toStartOf=timeText`，无 `alignParentStart` |
| `app/src/main/res/layout/activity_watch_time.xml:21-33` | 观看报告 · 时段页，同一个模板、同一个缺陷 |
| `app/src/main/res/layout/activity_feedback_stats.xml:22-34` | 反馈统计页，同上 |
| `app/src/main/res/layout/activity_account_switch.xml` | 全站标准写法（`match_parent` + `alignParentStart` + `alignParentLeft` + `toStartOf`） |
| `app/src/main/java/com/RobinNotBad/BiliClient/activity/base/BaseActivity.kt:416-419` | `setPageName` 只改文字，不碰布局参数 |
| `app/src/main/java/com/RobinNotBad/BiliClient/activity/base/BaseActivity.kt:421-436` | `setTopbarExit`：点击整条 `R.id.top` 都返回，所以标题偏右不影响返回功能 |
| `app/src/main/java/com/RobinNotBad/BiliClient/activity/base/BaseActivity.kt:438-484` | `setRound()`：圆屏档把 `pageName` 宽度改回 `WRAP_CONTENT`、加 `CENTER_HORIZONTAL`、给 pad 与 topMargin（:467-475） |

**全站排查口径**（扫 `res/layout*` 所有含 `@+id/pageName` 的布局，比对是否带 `alignParentStart`）：只有这三个文件缺，其余全部合规。

#### 改法

三个布局各改一处，共 4 行属性：

1. `activity_watch_report.xml` / `activity_watch_time.xml` / `activity_feedback_stats.xml` 的 `pageName`：
   - 加 `android:layout_alignParentStart="true"` 与 `android:layout_alignParentLeft="true"`（后者是仓库既有写法里的兼容冗余，与其它页面保持一致）；
   - `android:layout_width` 从 `wrap_content` 改成 `match_parent`；
   - `layout_toStartOf` / `layout_toLeftOf` 保留——它现在是「右端到时钟前为止」的截断边界，不再决定位置。
2. 不动 Java：`setRound()` 在圆屏档会把宽度重新赋成 `WRAP_CONTENT` 并加 `CENTER_HORIZONTAL`，而 RelativeLayout 的水平居中优先于 `alignParentStart`，所以圆屏下的居中排版不受影响。

#### 不做什么

- **不改 `setRound()`**：这不是圆屏适配的锅，方屏关掉圆屏后同样错位。
- **不动 `setTopbarExit`**：点击目标是整条 `top`，标题偏右从来没影响返回。
- **不加大字号自适应 / 换行**：`maxLines=1` + `ellipsize=END` 已在 `setRound()` 里设好（:442-443），`match_parent` 之后超长标题会在时钟前正常截断。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug` 通过（纯布局改动，无单测可加；`pageName` 的横竖排版权威判据在真机）。
- **L1 设备可观测**：进「观看报告」页跑 `adb shell uiautomator dump /sdcard/w.xml` 再 `adb shell cat /sdcard/w.xml`，读 `resource-id="…:id/pageName"` 的 `bounds`——改后左端 x ≈ `8dp × density`（300×300 屏、密度 2.0 时约 `[16,…]`），改前左端 x 接近屏宽减去时钟宽度。反馈统计页、观看时段页同样各读一次。
- **L2 人工验收**：手表上方屏看三页顶栏是否「左箭头在左、时钟在右」；再打开圆屏适配看一眼，标题仍居中、不压时钟。

#### 回评话术

> 修了。这三个页面（观看报告、观看时段、反馈统计）的顶栏标题少了一条左对齐规则，所以整块被钉在时钟左边，看着像返回键跑到了中间。
> 现在标题回到左侧 8dp，跟其它页面一致；开圆屏适配时仍按原来的居中排版，不受影响。

#### 派单卡 C4

```text
目标：#459 未开圆屏时，观看报告 / 反馈统计的顶栏贴在右上角
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：activity_account_switch.xml、activity_feedback_stats.xml:7、activity_feedback_detail.xml、activity_watch_report.xml:19-31、activity_watch_time.xml:21-33、activity_feedback_stats.xml:22-34、BaseActivity.kt:416-419、BaseActivity.kt:421-436、BaseActivity.kt:438-484、activity_watch_report.xml
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### C5 · #456 反馈统计页标题位置不对（重复项，并入 C4）

- 反馈：OPPO OW20W2，sdk 27，26.12.07，品类 bug，正文「又刚发现了一个问题，我的反馈-反馈统计中标题的位置不对」。维护者回「确实不对，下个版本改吧」。
- 判读：**与 #459 是同一个缺陷、同一个文件**。用户说的「标题位置不对」不是内容或层级问题，就是顶栏那个标题被右端的时钟反推到了屏幕中偏右；C4 已经把这三个页面一起修了，本条不需要新增任何代码。

![C5 · #456 图示](assets/c5-456.png)

#### 取证

1. **页面链路**：入口在 `app/src/main/java/com/RobinNotBad/BiliClient/activity/feedback/FeedbackListActivity.kt:128`（「我的反馈」页里的入口）→ `activity/feedback/FeedbackStatsActivity.kt:47` 的 `setContentView(R.layout.activity_feedback_stats)` → `:48` `setPageName()`、`:50` `setTopbarExit()`（左上角是返回，不是展开主菜单）。
2. **缺陷位置**：`app/src/main/res/layout/activity_feedback_stats.xml:22-34` 的 `pageName` 只有 `layout_toStartOf="@id/timeText"` + `layout_width="wrap_content"`，缺 `layout_alignParentStart`。RelativeLayout 里「只写 toStartOf、宽度又是 wrap」意味着位置从右端反推，标题就被推到时钟左边贴着，看起来落在屏幕中偏右。
3. **全站核对**：扫 `res/layout*` 里所有 `toStartOf="@id/timeText"` 的控件，缺左锚点的一共 6 处——其中 3 处是标题（`activity_feedback_stats.xml:22`、`activity_watch_report.xml:19`、`activity_watch_time.xml:21`，C4 已一并修），另外 3 处是**故意右贴的图标按钮**（`activity_live_info.xml:39` 的 `btn_share`、`activity_opus_info.xml:45` 的 `btn_share`、`activity_simple_refresh.xml:34` 的 `btn_sub`），那是「放在时钟左边的操作按钮」，不需要左锚点，不动。
4. **对照写法**：`activity_feedback_detail.xml:28` 就是正确样板（`layout_alignParentStart="true"`）；`activity_feedback_stats.xml:7` 的注释本来写着「顶栏照 activity_feedback_detail.xml 的写法」，抄的时候漏了这一条。

#### 处理（用户选：按重复项并入）

- 不新增代码：C4 对 `activity_feedback_stats.xml:22-34` 的改动（补 `layout_alignParentStart="true"` + `layout_alignParentLeft="true"`，宽度 `wrap_content` → `match_parent`）就是这条的修复。
- 本条在进度表单独记一行，状态记「重复项」，回评时说明与 #459 一起修好即可。
- 圆屏行为同 C4 结论：`activity/base/BaseActivity.kt:438-484` 的 `setRound()` 会改回 `WRAP_CONTENT` + `CENTER_HORIZONTAL`（:467-475），居中优先，这一页在圆屏上仍是居中排版。

#### 验证

- **L0 静态**：随 C4 的 `:app:assembleDebug` 一起过（同一批属性改动）。
- **L1 设备可观测**：`adb shell uiautomator dump` 后读 `pageName` 的 `bounds`：左边界应 ≈ 8dp（`layout_marginStart`）而不是屏幕中段，右边界不得越过 `timeText` 的左边界。
- **L2 人工验收**：OPPO Watch 2 42mm 上从「我的反馈」进「反馈统计」，看标题是否在左边起手、时钟仍在右上角。

#### 回评话术

> 修了，和下一条顶栏的问题是同一处：三个新页面的标题都漏了一个「靠左对齐」的属性，被右上角的时钟顶到了中间。
> 现在标题从左边 8dp 起手，圆屏下依旧是居中排版，内容区一点没动。

#### 派单卡 C5

```text
目标：#456 反馈统计页标题位置不对（重复项，并入 C4）
状态：已结案，不派单（已结案 · 2026-12-08 重复项，用户指定并入 #459）
要碰的文件：FeedbackListActivity.kt:128、FeedbackStatsActivity.kt:47、activity_feedback_stats.xml:22-34、activity_feedback_stats.xml:22、activity_watch_report.xml:19、activity_watch_time.xml:21、activity_live_info.xml:39、activity_opus_info.xml:45、activity_simple_refresh.xml:34、activity_feedback_detail.xml:28
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### C6 · #446 圆屏顶部的栏目应该移到中间

- 反馈：samsung `fresh7ul`，sdk 34，26.12.07，品类 bug，附 3 张 480×480 截图。原文：「额额 建议把圆屏顶部的栏目移到中间」。
- 对话要点：维护者「我去，这边是搞反了」→「圆屏适配不开始在中间」→「我马上发新版本修下」→ 用户「好的」→ 维护者「更新！」→ 用户「好的」「正常了」。
- 定案（2026-12-08 用户选择）：**已修复结案，不写新代码**。本条只留回归口径：开「圆屏适配」时 `pageName` 必须水平居中、时钟在上标题在下；与 #448（同因，用户 m05053 判「这个不管，已经修复」）互为重复单据。

![C6 · #446 图示](assets/c6-446.png)

#### 判读

1. **用户说的是「栏目位置不对」，不是「缺功能」**：圆屏下顶栏有标题（`pageName`）与时钟（`timeText`）两个控件，方屏布局是「标题靠左、时钟靠右」；圆盘把左右两侧切掉，靠左/靠右都会露半截，所以圆屏要改成「时钟在上、标题在下、都水平居中」。
2. **维护者说的「搞反了」指的是圆屏分支没把标题拉回中间**：26.12.07 之前的 `setRound()` 只给标题加左右 padding，没有 `CENTER_HORIZONTAL` 与 `WRAP_CONTENT`，于是标题仍按父容器左对齐、被圆盘压掉一截。
3. **现状源码已经是修好后的样子**（见下表），用户也在 26.12.07 更新后自证「正常了」——本条不再改动任何代码，只把判据写下来供以后回归。

#### 源码定位（回归判据）

| 环节 | 文件:行 | 现状 |
| --- | --- | --- |
| 圆屏分支入口 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/base/BaseActivity.kt:438-484` | `setRound()`：`pageName` / `timeText` 取到才干活，任何一页都能复用 |
| 开关判据 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/base/BaseActivity.kt:444` | `SharedPreferencesUtil.getBoolean("player_ui_round", false)`；键定义 `util/SettingsKeys.kt:29` `UI_ROUND = "player_ui_round"`（全仓同一把键，没有第二份） |
| 标题左右留白 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/base/BaseActivity.kt:446-448` | `paddingH = 屏宽 × 0.18`、`paddingV = 屏宽 × 0.03`，先挡掉圆盘切边 |
| 时钟居中 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/base/BaseActivity.kt:458-465` | `CENTER_HORIZONTAL` + `alpha 0.85` + `12sp` |
| 标题居中（**本条修复点**） | `app/src/main/java/com/RobinNotBad/BiliClient/activity/base/BaseActivity.kt:467-475` | `CENTER_HORIZONTAL` + `WRAP_CONTENT` + `topMargin = 屏高 × 0.01 + 12sp` + 右侧 5dp padding |
| 调用时机 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/base/BaseActivity.kt:624`、`:931` | 普通页 `onStart` 一次；asyncInflate 页在 inflate 回调里补一次 |
| 顶栏高度不与本条打架 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/base/BaseActivity.kt:502-543` | `applyTopbarHeight()` 只在非圆屏时给子 View 加 `CENTER_VERTICAL`（`:520-522` 写了理由：圆屏已经按上下排好，再竖直居中会重叠） |

#### 回归口径（以后动顶栏时按这三条自检）

- 开「圆屏适配」：任意页顶栏标题水平居中、不贴边；时钟在上、标题在下，两者不重叠；标题单行、超长省略（`BaseActivity.kt:442-443` 的 `maxLines = 1` + `ellipsize = END`）。
- 关「圆屏适配」：回到方屏排版（标题靠左、时钟靠右），不应残留 `CENTER_HORIZONTAL`。
- 顶栏高度设置为非 0 时，圆屏仍不竖直居中（避免与上下两行冲突）。

#### 不做什么

- **不改 `paddingH = 屏宽 × 0.18`**：这是圆盘安全边的经验值，用户没提新的裁切，动它等于重开一条反馈。
- **不把 `"player_ui_round"` 字面量换成 `SettingsKeys.UI_ROUND`**：两处是同一把键（`SettingsKeys.kt:29`），换常量只是风格统一，属于顺手重构，不在本条范围内。
- **不动方屏排版**：方屏顶栏另有 #459 / #456 两条已验收的结论（`pageName` 补 `layout_alignParentStart`），别为了圆屏再改回去。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug`（本条不改代码，仅作为后续动顶栏时的必跑项）。
- **L1 设备可观测**：圆屏设备上 `adb shell uiautomator dump` 看 `pageName` 的 bounds 是否左右对称（居中）；`:476` 的 `Logu.d("round", "ok")` 出现在 `adb logcat -s round` 里。
- **L2 人工验收**：开圆屏适配看首页 / 设置 / 播放页三处顶栏标题居中且不被圆盘切；关掉后回到方屏排版。**本条已由用户在 26.12.07 更新后自证「正常了」，回归项留作以后自检。**

#### 回评话术

> 这条 26.12.07 那版就修好了——圆屏适配打开后，顶栏改成「时钟在上、标题在下、都水平居中」，标题也会自动省略不撑出圆盘。你更新后说「正常了」就是这版。
> 以后要是又看到标题贴边，麻烦顺手报一下机型和页面名（首页 / 设置 / 播放页），我按这三处回归。

#### 派单卡 C6

```text
目标：#446 圆屏顶部的栏目应该移到中间
状态：已结案，不派单（已结案 · 2026-12-08，已修复）
要碰的文件：BaseActivity.kt:438-484、BaseActivity.kt:444、SettingsKeys.kt:29、BaseActivity.kt:446-448、BaseActivity.kt:458-465、BaseActivity.kt:467-475、BaseActivity.kt:624、BaseActivity.kt:502-543、BaseActivity.kt:442-443
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### C7 · #481 首页布局改成像小米手环 9 Pro 那样（上面大图、底下标题）

- 反馈：Xiaomi `G79`，sdk 25，26.12.07，品类 suggestion：「能不能把首页布局改成像小米手环 9 Pro 那样的那个现在这个图和标题太小了……上面放一个大图，然后底下放上标题」。
- 对话里已把方向谈定：维护者回「我这边打算出一个修改视频卡片样式的功能……顺便还可以做一下其他的样式」，用户回「这无疑是明智的」；用户另有两句「感觉还是圆角的更好看」与「要不然你在首页的时候不带一个放大镜，是看不到封面」（指现封面 42% 宽、圆屏上小到看不清）。
- 定案（2026-12-08）：
  - **大图卡形态** = 封面满宽 16:9，标题 2 行在封面下，播放数·UP 名再下一行。
  - **作用范围** = 所有用同一张卡片布局的列表（推荐 / 排行 / 热门 / 搜索 / 番剧 / 历史 / 收藏等）。
  - **圆角** = 沿用现有「卡片圆角」两档（方角 6dp / 圆角 12dp），不另开一套。
  - **默认值** = 仍是紧凑（现状），用户自己切。
  - **待定**：一共给几档（「紧凑 / 大图 / 纯文字」三档，还是只加「大图」）——用户答复「这个待会细说」；定下来只需在 `CardStyle` 的候选表里增删一项，下文结构不变。

![C7 · #481 图示](assets/c7-481.png)

#### 判读

1. **「图和标题太小」是两件事**。封面占内容宽 42%（`cell_video_list.xml:39`），在 1.4 英寸左右的圆屏上实际不到 60dp 宽；标题被压在右侧剩余 58% 里，`android:maxLines="2"`（`:48`）、字号走 `@dimen/text_caption`（`:50`）。改成上图下标题后两者同时变大——这也说明「只把比例调大」不成立：比例一调，右侧标题可用宽度会更小。
2. **落点是「样式」，不是「首页」**。仓库里没有独立的「首页」卡片：推荐页用的 `VideoCardAdapter`（`activity/video/RecommendActivity.kt:300`）与排行、热门、搜索、番剧、历史、收藏、消息引用卡共用同一张 `cell_video_list.xml`（10 处 inflate，见下表）。做成全局卡片样式开关，一次覆盖全部页面；只改推荐页反而会引出「设置里开了大图，别的页面还是小图」这类新反馈。
3. **圆角已有定论**。现有「卡片圆角」两档的真源是 `@dimen/card_round`（6dp）与 `card_round_large`（12dp），见 `ui/appearance/CornerStyle.kt:41-54`；封面自身的 5dp 圆角裁剪是 Glide 的 `RoundedCorners`（`adapter/video/VideoCardHolder.kt:302-305`）。用户那句「圆角更好看」用现有设置就能满足，**不再新开第二套圆角**，否则两处设置会互相打架。
4. **卡片 id 是跨包事实协议**。holder 全部按 id 取控件（`VideoCardHolder.kt:59-65`），源码注释写明「不做新控件、也不动 `cell_video_list.xml` 的 id——那些 id 是跨包事实协议」（`:181-182`）。所以新样式**必须复用同一批 id**（`cardView` / `img_cover` / `text_title` / `text_viewcount` / `text_upname` / `text_duration` / `extra_text`），大图卡只换排布、不改名，否则私有侧与跨包调用方一起坏。

#### 源码定位

| 事实 | 位置 |
| --- | --- |
| 现行卡片布局（左封面 + 右标题 + 下方元信息行） | `app/src/main/res/layout/cell_video_list.xml:21-106` |
| 封面 16:9 与 42% 宽 | `cell_video_list.xml:36`、`:39` |
| 标题 2 行、字号走 dimen | `cell_video_list.xml:48`、`:50` |
| 元信息行（播放数 + UP 名，整行可淡出） | `cell_video_list.xml:78-106` |
| 时长角标（默认隐藏，holder 里可空） | `cell_video_list.xml:59-73`、`VideoCardHolder.kt:54-64` |
| holder 按 id 取控件 | `adapter/video/VideoCardHolder.kt:59-65` |
| 「id 是跨包事实协议」原话 | `VideoCardHolder.kt:177-186` |
| 封面 5dp 圆角裁剪与 hq 图 | `VideoCardHolder.kt:302-305`、`:226-229` |
| 列表卡片唯一的 onCreateViewHolder | `adapter/video/VideoCardAdapter.kt:174-180` |
| 推荐页（本条反馈说的「首页」） | `activity/video/RecommendActivity.kt:300` |
| 其余 inflate 点 | `UserVideoAdapter.kt:34`、`SeriesCardAdapter.kt:22`、`HistoryVideoCardAdapter.kt:41`、`LiveCardAdapter.kt:31`、`SeriesInfoActivity.kt:128`、`CollectionInfoActivity.kt:408`、`:567`、`SendDynamicActivity.kt:184`、`cell_private_msg.xml:60`、`activity_setting_ui_preview.xml:54` |
| 圆角设置（两档、默认方角） | `ui/appearance/CornerStyle.kt:39-54`、`:62-65` |
| 设置树（新项挂这里，搜索索引自动派生） | `activity/settings/AppearanceTree.kt:129`（NODES）、`:38`（GROUP_LAYOUT）、`:55-71`（Effect/Options） |
| 分组页与搜索索引都由树派生 | `activity/settings/SettingGroupActivity.kt:359-362`、`activity/settings/SettingsIndex.kt:282` |
| 同类开关的先例（卡片显示时长） | `res/values/strings.xml:3722-3723`、`util/SettingsKeys.kt:89` |

#### 改法

1. **纯函数 `ui/appearance/CardStyle.kt`**（新增）：
   - `KEY = SettingsKeys.UI_VIDEO_CARD_STYLE`（新增常量，默认 `compact`）；候选值 `COMPACT = "compact"`、`BIG = "big"`、`TEXT = "text"`（第三档是否保留见上文待定项）。
   - `normalize(saved: String?): String`：未知值回落 `COMPACT`，写法照 `CornerStyle.kt:62`。
   - `layoutFor(style: String, hasCover: Boolean): Int`：返回布局资源 id；`hasCover == false` 且档位是 `BIG` 时退回 `TEXT`（没有封面的卡片不该留一个空图框）。这是本轮唯一的分支逻辑，也给单测留了抓手。
2. **新增布局 `res/layout/cell_video_big.xml`**（视档位而定再加 `cell_video_text.xml`）：
   - 外层仍是 `MaterialCardView`（id `cardView`，margin 沿用 `activity_padding_horizontal` / `list_margin_vertical`）。
   - 内部竖向：`img_cover`（match_parent 宽、`layout_constraintDimensionRatio="16:9"`、`centerCrop`）→ `text_title`（`maxLines="2"`，字号提到 `@style/TextAppearance.ReBili.CardTitle` 自带档位）→ `extra_text`（播放数 + UP 名）；`text_duration` 仍贴封面右下角。
   - **id 与 `cell_video_list.xml` 完全一致**，`VideoCardHolder` 与所有跨包调用方一行都不用改。
3. **选择布局的唯一入口**：在 `VideoCardHolder` 同包新增小工具 `VideoCardLayouts.inflateCard(inflater, parent)`，内部走 `CardStyle.layoutFor(CardStyle.current(), true)`；把上表 10 处 `inflate(R.layout.cell_video_list, …)` 全部换成它。
4. **设置项**：`AppearanceTree.NODES` 加一个 `Kind.LIST` 节点（分组 `GROUP_LAYOUT`，title/desc 进 `strings.xml`，keywords 写「卡片 样式 大图 封面 布局」），配套 `Effect.CARD_STYLE` 与 `Options.CARD_STYLE` 两个枚举项；`SettingText` 与 `SettingsIndex` 都从树派生，不用手抄。`Effect.CARD_STYLE` 里做的是「改存档 + 提示重进页面生效」，与 `CornerStyle` 这类需要重建 Activity 的项保持一致。
5. **预览页增强（可选项，默认做）**：`activity_setting_ui_preview.xml:54` 现在写死 include 紧凑卡；换成按当前样式 inflate 的 `FrameLayout` 容器（改动落在 `UIPreviewActivity.kt:13`）。
6. **文案**：`strings.xml` 增 `setting_video_card_style` / `desc_video_card_style` / 各档名；档名与 `CardStyle.DISPLAY_NAMES` 一一对应（照 `CornerStyle.kt:50-54`）。

#### 不做什么

- **不改 `cell_video_list.xml` 的任何 id**（跨包事实协议，`VideoCardHolder.kt:181-182`）。
- **不新开第二套圆角**：圆角仍只由「卡片圆角」两档决定（`CornerStyle.kt:41-54`）。
- 不改消息 / 私信引用卡片的尺寸约束（`cell_private_msg.xml:60` 只是复用，尺寸由父容器定）。
- 不动 `cell_dynamic_video.xml`（动态页有自己的口径，见 26.12.03 的注释）。
- 不引入第三方库，不改 Adapter 的数据结构。
- 不把「大图」做成默认（默认仍是紧凑，老用户观感零变化）。

#### 验证

- L0：新增 `CardStyleTest`（未知值回落、档位映射、无封面退 `TEXT`）+ `:app:assembleDebug` + `:app:testStandardDebugUnitTest`。
- L1（Debug 包 + adb）：切到「大图」后进推荐页，控件树里能读到同一批 id，且 `img_cover` 的 bounds 宽度≈内容宽；切回紧凑后恢复。
- L2（人工）：圆屏上一屏能看到几个大图卡、标题是否还该放大、16:9 下封面有没有裁掉关键内容——**只能靠看画面**，交用户 / 维护者验收。

#### 回评话术

> 这个做了：设置里会出现「视频卡片样式」，可以把卡片换成「上面一整张封面、下面标题」的大图形态，播放数和 UP 名排在标题下面；封面比例跟现在一样是 16:9，圆角跟着你的「卡片圆角」设置走（你说圆角更好看，选「圆角」那档即可）。默认还是现在的紧凑卡，喜欢大图自己切；推荐、排行、搜索、历史、收藏都会跟着变。

#### 派单卡 C7

```text
目标：#481 首页布局改成像小米手环 9 Pro 那样（上面大图、底下标题）
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：cell_video_list.xml:39、RecommendActivity.kt:300、cell_video_list.xml、CornerStyle.kt:41-54、VideoCardHolder.kt:302-305、VideoCardHolder.kt:59-65、cell_video_list.xml:21-106、cell_video_list.xml:36、cell_video_list.xml:48、cell_video_list.xml:78-106
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

## 组 D · 设置页与开关

> 开关形态与过渡 / 设置项行为。本组 6 条：D1 #447、D2 #455、D3 #461、D4 #471、D5 #460、D6 #452。

### D1 · #447 M3 开关一拨就整页重建，过渡动画被吞掉

- 反馈：OPPO OWW212，sdk 30，26.12.07，品类 other。原文：「我个人认为 M3 材质不太适合专门为手表等小屏设备写的软件 因为 M3 这个比例太奇怪了 比如界面设置的视觉效果里的弥散光晕块 M3 按钮比字还大 导致整个弥散光晕块都变大了 / 再就是每次 M3 按钮开关都会刷新整个页面来刷新状态(好像是这样的) 这就导致按钮都是瞬开瞬关 没有开关按钮动画 看着很奇怪(」。
- 对话要点：用户补「拿弥散光晕举例的话 开关此选项会刷新这个设置页面(出现了白色的小刷新圆圈 一瞬间的) 然后就是瞬开瞬关 可能有动画就是被页面刷新盖住了」「其他不更改界面 UI 的按钮有动画」→ 维护者「雷霆大按钮确实（不喜欢可以回到经典模式哦」→「我去，我手机上是有动画的」→「行，我再优化优化吧」。
- 定案（2026-12-08 用户选择）：**先播完开关过渡再重建**。重建延到 280ms 之后、连点只排一次；尺寸不动，按 D2（#455）已定的 44×28dp 收口，回评指向那一条。

![D1 · #447 图示](assets/d1-447.png)

#### 判读

1. **用户看到的两件事是一件事**：弥散光晕与玻璃质感都是「建页时铺一次」的外观——`ColorScheme.applyWindowTheme()` 把背景直接画到 `DecorView`（`window.setBackgroundDrawable`），`GlassStyle.applyTo()` 按当前开关决定要不要叠玻璃。开关一变，代码只能用 `recreate()` 重走一遍 `onCreate`，而 `recreate()` 就在点击那一帧执行：M3 开关的轨道/圆点过渡还没播完，整棵视图树就被销毁重建，用户看到的就是「瞬开瞬关 + 一个白色刷新圈」。
2. **为什么只有这两个开关不对劲**：设置页大多数开关只是把值写进存档、行为在下次用到时才读（例如「缓存失败提示」），`onSettingChanged` 不动页面；只有要重画整个窗口外观的两项（弥散光晕、玻璃质感）必须重建，所以只有它们俩吞动画。
3. **尺寸不是本条的问题**：「M3 按钮比字还大、把弥散光晕块撑大」在 D2（#455）已按手表基准 44×28dp 结案（`values/dimens.xml` 覆写 `mtrl_switch_track_width/height` 与 `mtrl_switch_thumb_size`，`values-w300dp/` 仍回 52/32/32）。本条只改重建时机，不改尺寸，否则两节会互相拆台。
4. **白色刷新圈是 `recreate()` 的必然产物，不是应用自己画的东西**：见 `PlayerActivity.kt` 之外的任何页面都一样——`recreate()` 会走一遍销毁/重建，主题背景是纯色，中间那一帧就是用户说的「白色小刷新圆圈」。所以修法不是「把圈藏起来」，而是「等动画播完再走」。

#### 源码定位

| 环节 | 文件:行 | 现状 |
| --- | --- | --- |
| 开关行回调 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/settings/SettingGroupActivity.kt:480-505` | `onSwitchEffect()`：`Effect.AMBIENT_GLOW` 在 `:483-486`、`Effect.GLASS` 在 `:487-490`，都是「写外观 + `recreate()`」 |
| 选择项回调 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/settings/SettingGroupActivity.kt:507-554` | `onListEffect()`：主题 `:518`、界面风格 `:522`、菜单样式 `:526`、圆角 `:530`、描边 `:534`、光晕来源 `:538`、玻璃预设 `:542`、背景适应 `:546`、遮罩 `:550` 都即时重建；`ColorMode` 走 `:509-515` 的 `applyGlobal()` |
| 开关控件 | `app/src/main/java/com/RobinNotBad/BiliClient/adapter/SettingsAdapter.kt:271-300` | `SwitchHolder`：`:273` `switchMaterial: SwitchCompat`，`:292-299` 先落盘再回调 `adapter?.onSettingChanged` 与 `SwitchExtra.onChange` |
| 开关样式 | `app/src/main/res/layout/cell_setting_switch.xml:14-20` | `MaterialSwitch`（M3 轨道 + 圆点 + 过渡） |
| 外观何时生效 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/base/BaseActivity.kt:169`、`:175` | `ColorScheme.applyWindowTheme(this)` 铺窗口背景、`GlassStyle.applyTo(this)` 叠玻璃 |
| 背景怎么铺 | `app/src/main/java/com/RobinNotBad/BiliClient/ui/appearance/ColorScheme.kt:691-757` | `applyWindowTheme()` 里 `window.setBackgroundDrawable(...)`，并把 `android.R.id.content` 的背景置空 |
| 外观状态 | `app/src/main/java/com/RobinNotBad/BiliClient/ui/appearance/AppearanceManager.kt:156-171` | `setAmbientGlow`（`:156-159`）与 `setGlassComponents`（`:168-171`），两者都 `bumpVersion()`（`:78`） |
| 尺寸口径 | `app/src/main/res/values/dimens.xml`、`app/src/main/res/values-w300dp/dimens.xml`、`app/src/main/res/values/styles_m3_pages.xml:54-60` | D2 已落：44 / 28 / 28dp（≥300dp 回 52 / 32 / 32）；`Widget.ReBili.SettingsSwitch` 只管文字与 `minHeight`（`touch_min` 48dp） |

#### 改法（用户选：先播完动画再重建 / 弥散光晕 + 玻璃质感两项都改 / 尺寸引用 D2）

1. `SettingGroupActivity` 加一个字段与一个常量（放在类体靠上的常量区即可）：

```kotlin
/** M3 开关轨道/圆点过渡的量级在 200ms 上下，留到 280ms 兜住最长一档，又短到用户察觉不出「点了没反应」。 */
private const val SWITCH_ANIM_REBUILD_DELAY_MS = 280L

/** 已经排过一次重建：连点两下开关只重建一次。 */
private var pendingRecreate = false
```

2. 新增一个专用重建入口——**只有开关行走它**，选择项仍即时重建：

```kotlin
/**
 * 开关行专用重建：`recreate()` 会销毁整棵视图树，连 M3 开关自己的过渡一起吞掉，
 * 用户看到的就是「瞬开瞬关 + 一个白色刷新圈」。推迟到过渡播完再重建。
 */
private fun recreateAfterSwitchAnim() {
    if (pendingRecreate) return
    pendingRecreate = true
    window.decorView.postDelayed({
        pendingRecreate = false
        if (!isFinishing && !isDestroyed) recreate()
    }, SWITCH_ANIM_REBUILD_DELAY_MS)
}
```

3. `SettingGroupActivity.kt:485` 与 `:489` 两处 `recreate()` 换成 `recreateAfterSwitchAnim()`——只换这两行，`onSwitchEffect()` 的其余分支（`Effect.COLOR_MODE` 之类）不动。

4. `onListEffect()`（`:507-554`）保持即时重建：主题、界面风格、圆角这些是「点了就该马上变」，而且它们不是开关、没有会被吞掉的过渡。

#### 为什么是 280ms

- 取 280ms 不取 150ms：过渡播到一半就重建，用户会看到「动画断了、页面紧接着闪一下」，比现在只多一眼，等于没修。
- 取 280ms 不取 500ms：再长用户会以为点空了，去点第二下——第二下被 `pendingRecreate` 吃掉，反馈更差。
- 连点保护写在 `pendingRecreate` 上而不是 `removeCallbacks`：两个开关在 280ms 内各点一下时，应当只重建一次、按第二次的值渲染，`removeCallbacks` 反而会让第一次的重建彻底丢掉。

#### 不做什么

- **不改尺寸**：44×28dp 是 D2（#455）的结论，本条只改时机；改尺寸会推翻上一条已验收的判定。
- **不做「不重建直接换背景」**：背景画在 `DecorView` 上（`ColorScheme.kt:691-757`），换它要重铺整棵树并处理已缓存的主题色、`android.R.id.content` 透明度与玻璃层的叠放顺序——那是外观子系统的大改，不该塞进一条反馈里。
- **不动选择项的即时重建**：`onListEffect()` 那九个分支保持原样（理由同上一条改法第 4 点）。
- **不改落盘时机**：`SettingsAdapter.kt:292-299` 仍是先 `putBoolean` 再回调，推迟的只是重建，存档立刻生效——280ms 内被系统杀掉也不会丢设置。
- **不加「关闭动画」开关**：M3 开关的过渡是控件自带的，用户要的是「别被重建吞掉」，不是「再给一个开关」。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug`（两 flavor 都编）。本条没有新的纯函数，不新增单测。
- **L1 设备可观测**：Debug 包在 `recreateAfterSwitchAnim()` 里打一行 `Logu.d("settings", "recreate after switch anim")`，`adb logcat -s settings` 看它是否在开关回调之后约 280ms 才出现；连点两下应只见一行。
- **L2 人工验收**：①把「弥散光晕」开关一拨，先看到轨道/圆点过渡走完，页面才刷新；②「玻璃质感」同样；③连点两下只刷新一次；④点主题/界面风格这类选择项仍是立刻生效；⑤刷新后设置值仍是刚拨的那一档。

#### 回评话术

> 修了。这两项（弥散光晕、玻璃质感）必须重建整页才能生效，而原来是在点击那一帧就重建，M3 开关自己的过渡还没播完就被销毁了——你看到的「瞬开瞬关 + 白色小刷新圈」就是这个。现在先让开关把动画播完（约 280ms）再刷新，连点两下也只刷新一次。
> 尺寸那块（M3 按钮比字还大）是上一条已经定的 44×28dp，没在这次重复动；嫌 M3 比例怪也可以随时回到经典界面。

#### 派单卡 D1

```text
目标：#447 M3 开关一拨就整页重建，过渡动画被吞掉
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：PlayerActivity.kt、SettingGroupActivity.kt:480-505、SettingGroupActivity.kt:507-554、SettingsAdapter.kt:271-300、cell_setting_switch.xml:14-20、BaseActivity.kt:169、ColorScheme.kt:691-757、AppearanceManager.kt:156-171、styles_m3_pages.xml:54-60、SettingGroupActivity.kt:485
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### D2 · #455 M3 开关按钮太大

- 反馈：OPPO OW20W2，sdk 27，26.12.07，品类 bug，正文「MD3 样式它的开关按钮有点太大了（因为只有手表无法截图），除此之外真的特别喜欢这个 md3 样式，感觉观感又得到了很大的提升」。维护者先回「雷霆大按钮也是 M3 样式的风格之一（」，再回「我再想想能不能改一下」。
- 判读：用户喜欢 M3 这套配色与圆角，只是嫌开关那一颗大。这不是「M3 不适合手表」（那是 #447 的另一回事），而是**一个控件尺寸没按手表基准档给**。改尺寸即可，不必换回旧开关。

![D2 · #455 图示](assets/d2-455.png)

#### 取证：这个尺寸是从哪来的

1. `app/src/main/res/values/styles_m3_pages.xml:54-60` 的 `Widget.ReBili.SettingsSwitch` 只改了文字样式、`minHeight`、内边距与 `switchPadding`，**没碰轨道与圆点的尺寸**——所以它一直是 Material 的默认值。
2. 默认值来自 material-1.12.0.aar（本机实测解包）：`res/values/values.xml` 里 `m3_comp_switch_track_width = 52dp`、`m3_comp_switch_track_height = 32dp`、`mtrl_switch_thumb_size = 32dp`，而 `mtrl_switch_track_width/height` 只是转手引用那两个 `m3_comp_switch_*`。
3. 真正吃这几个 dimen 的是四个 drawable：`res/drawable/mtrl_switch_track.xml`（宽高直接引用 `mtrl_switch_track_width/height`）、`mtrl_switch_thumb.xml` 与 `mtrl_switch_thumb_checked/unchecked/pressed.xml`（引用 `mtrl_switch_thumb_size`）。
4. 圆点并不是「32dp 满格」：圆点画布是 32dp、viewport 32，选中态路径半径 12（直径 24dp）、未选中半径 8（直径 16dp）。所以轨道 32dp 时圆点看起来是 24dp，四周留 4dp 白边——这也解释了为什么它显得特别「敦实」。
5. 影响面（`MaterialSwitch` 的出现点）：`res/layout/cell_setting_switch.xml:14-20`（设置列表的开关单元格）、`res/layout/activity_setting_search.xml` 10 处、`res/layout/activity_setup_ui.xml` 2 处、`res/layout/activity_test.xml` 4 处（仅 Debug 包）。
6. **经典风格不受影响**：`ui/appearance/ClassicSwitchFactory.kt:38-77` 在经典风格下把 `MaterialSwitch` 就地换成 `SwitchMaterial`（注释 :16-36 记了为什么必须换类），经典开关走 `values/styles.xml:83` 的 `SwitchCompatStyle`（parent 是 AppCompat 的开关），和这几个 `mtrl_switch_*` dimen 无关。

#### 改法（用户选：44×28，圆点 20dp 档）

1. `app/src/main/res/values/dimens.xml`（手表基准档，紧跟 `touch_min` 那段）追加三条覆盖 material 的同名 dimen：
   - `mtrl_switch_track_width` = `44dp`；
   - `mtrl_switch_track_height` = `28dp`；
   - `mtrl_switch_thumb_size` = `28dp`。
2. `app/src/main/res/values-w300dp/dimens.xml`（手机 / 平板，可用宽 ≥ 300dp）把这三条写回 M3 标准 `52dp / 32dp / 32dp`，手机上观感一字不变——照该文件现有注释的口径「手表可用宽约 200~250dp，不会命中这组覆盖」。
3. 圆点尺寸这样来的：画布 28dp、viewport 仍是 32，选中态圆心半径 12 → **21dp**、未选中半径 8 → **14dp**，轨道 28dp 内上下各留 3.5dp，比例与 M3 原版一致。
4. 不动 `Widget.ReBili.SettingsSwitch` 的 `minHeight=@dimen/touch_min`（48dp）：那是**整行热区**，缩掉会让手表上更难按；视觉变小、热区不变才是这次要的结果。
5. 不动 D3 定的颜色（轨道 `colorPrimaryContainer`、圆点 `colorOnPrimaryContainer`）：这次只改几何尺寸，着色仍走主题。

#### 不做什么

- **不把 M3 换回旧开关**：用户明确说喜欢 M3 的观感；经典风格已经有一条「换类」的路（`ClassicSwitchFactory`），M3 风格不该走同一条。
- **不改 `SwitchCompat` / AppCompat 开关的尺寸**：`values/styles.xml:83-96` 那套（含七个主题变体 `themes.xml:261/382/503/624/745/866`）与本次无关，别顺手放大或缩小。
- **不动 `mtrl_switch_thumb_icon_size`（16dp）**：项目没有给开关设 `thumbIcon`，这个值现在不起作用；将来真要用图标，21dp 的圆点里 16dp 图标会偏满，届时一起调。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug` 通过（资源覆盖，不涉及代码）。
- **L1 设备可观测**：进设置页截图，量开关轨道像素宽 ／ 屏幕密度，应得 `44dp`（改前 `52dp`）；同一张图里量选中态圆点直径，应 ≈ `21dp`。`uiautomator dump` 读不到轨道（`MaterialSwitch` 节点是整行 `match_parent`），所以这一项只能靠截图量像素。
- **L2 人工验收**：OPPO Watch 2 42mm 上扫一遍设置页与「设置搜索」页，确认开关不再压住文字、点起来仍顺手；切到「经典」风格确认旧开关大小没变；若手边有手机，确认手机上开关仍是 M3 原尺寸。

#### 回评话术

> 改小了。M3 的开关在手机上有 52×32dp，戴在手上就是一颗大胶囊——现在手表上按 44×28dp 画，圆点选中 21dp、未选中 14dp，比例还是 M3 那套。
> 着色、动画、圆角一个没动，手机端仍是原尺寸；经典风格的旧开关也不受影响。

#### 派单卡 D2

```text
目标：#455 M3 开关按钮太大
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：styles_m3_pages.xml:54-60、mtrl_switch_track.xml、mtrl_switch_thumb.xml、pressed.xml、cell_setting_switch.xml:14-20、activity_setting_search.xml、activity_setup_ui.xml、activity_test.xml、ClassicSwitchFactory.kt:38-77、styles.xml:83
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### D3 · #461 MD3 开关打开后太「跳」

- 反馈：OPPO（OW20W2），sdk 27，26.12.07，品类 suggestion，正文「就是 MD3样式的开关和原风格有点太割裂了感觉，能不能尝试一下把打开后的开关的不透明度调低一点点这样会不会和原风格更契合一点？」。维护者回「我知道（」。
- 判读：不是缺陷，是口味问题。MD3 开关「打开」时整条轨道填主色——本项目 M3 主题把主色定成 `#FFB1C5`（浅粉），在纯黑表盘上就是一块亮粉胶囊；旁边的经典风格开关是细轨细滑块，挨着看落差很大。用户说的「不透明度调低一点」实质是「别那么亮」。
- 定案（2026-12-08 用户选方案 A）：轨道改用语义色 `colorPrimaryContainer`（`#8E0344` 深玫），滑块用 `colorOnPrimaryContainer`（`#FFD9E2`），对勾用深玫。**不用 alpha** —— `ColorStateList` 的 `android:alpha` 是 API 23 才有的，本项目 minSdk 19，4.4 用户会看到「改了等于没改」。

![D3 · #461 图示](assets/d3-461.png)

#### 源码定位

| 位置 | 事实 |
| --- | --- |
| `res/values/styles_m3_pages.xml:54-60` | `Widget.ReBili.SettingsSwitch`（parent `Widget.Material3.CompoundButton.MaterialSwitch`）只有 textAppearance / minHeight / padding 三条，颜色全继承 M3 默认 |
| `res/layout/cell_setting_switch.xml:14-15` | 设置列表 cell 里的开关，挂 `@style/Widget.ReBili.SettingsSwitch` |
| `res/layout/activity_setting_search.xml:62` | 设置搜索页 5 个开关（另见 :79 / :93 / :107 / :121） |
| `res/layout/activity_setup_ui.xml:83` | 初始化页开关 |
| `res/layout/activity_test.xml:124` | 调试页 2 个开关（另见 :132，仅 Debug 包） |
| `res/values/themes.xml:18` | M3 主题 `colorPrimary` = `@color/wear_pink_primary` = `#FFB1C5` |
| `res/values/themes.xml:25-26` | `colorPrimaryContainer` / `colorOnPrimaryContainer` 两个颜色角色 |
| `res/values/colors_wear_m3.xml:15-17` | `#FFB1C5` / `#8E0344` 的实际取值 |
| `res/values/themes_ui_style.xml:63` | 经典风格把 `switchStyle` 换成 `@style/SwitchCompatStyle`（定义在 `res/values/styles.xml:83-89`），经典页的开关本来就不走这条链 |
| `res/values/themes_ui_style.xml:125-144` | 经典配色调色板把 `colorPrimaryContainer` 映射回品牌色（如 `@color/pink_brand`），本改动在经典配色下等于「没变」 |

#### 改法

1. 新增 `res/color/rebili_switch_track.xml`：`state_checked` 走 `?attr/colorPrimaryContainer`；禁用与其余状态走 `?attr/colorSurfaceContainerHighest`（M3 未选中轨道的默认值，观感不变）。
2. 新增 `res/color/rebili_switch_thumb.xml`：`state_checked` 走 `?attr/colorOnPrimaryContainer`；未选中走 `?attr/colorOutline`；禁用走 `?attr/colorOutlineVariant`。
3. 新增 `res/color/rebili_switch_check.xml`：`state_checked` 走 `?attr/colorPrimaryContainer`（对勾压在浅色滑块上，深玫才看得清），其余同 thumb。
4. `styles_m3_pages.xml:54-60` 加三条 item：`trackTint` / `thumbTint` / `trackDecorationTint`，分别指向上面三个选择器。
5. 为什么用 `?attr` 而不是写死颜色：`trackTint` / `thumbTint` 是 SwitchCompat 经 AppCompat 的 `TintTypedArray` 解析的，主题属性在 API 19 也取得到；写死 `#8E0344` 会让经典配色也变成玫红。

#### 不做什么

- **不用 `android:alpha`**：ColorStateList 的这个属性 API 23 才有，minSdk 19 上直接失效。
- **不改尺寸、圆角、滑块大小、对勾位置**：用户只提「打开后」。
- **不改未选中态**：选择器里给的就是 M3 自己的默认值，等于原样。
- **不改经典风格的 `SwitchCompatStyle`**（`styles.xml:83-89`）：那套就是用户口中的「原风格」。
- **不做运行时遍历染色**：设置 cell 是列表里动态 inflate 的，`BaseActivity.onContentChanged` 的遍历覆盖不到；样式是唯一能覆盖全部 inflate 路径的挂点。
- **不动 `colorPrimary` 本身**：按钮、进度、选中态几十处都在用它。

#### 验证

- **L0 静态**：跑 `./gradlew.bat :app:assembleDebug`；`Widget.ReBili.SettingsSwitch` 在 `app/src/main/res/layout` 下的引用数仍应为 10（只改样式内容，不改引用）。
- **L1 设备可观测**：Debug 包进设置页，`adb exec-out screencap -p` 后取开关轨道中心像素——M3 主题下应约 `#8E0344`（改前约 `#FFB1C5`）；切到经典配色再取一次，应与改前一致。若在 API 19/21 模拟器上取到纯黑或纯白，说明 `?attr` 没被解析，退回「每个调色板各写一份 `@color` 选择器」。
- **L2 人工验收**：M3 页开关是不是「没那么跳」；打开 / 关闭的动效与对勾在浅色滑块上还看不看得清。

#### 回评话术

> 改了。MD3 开关「打开」时整条轨道用的是主题主色（浅粉），黑底上确实太抢眼。现在换成 Material 配套的容器色（深玫红）配浅色滑块，
> 开关的体积、位置、对勾都一点没动，只是不再那么亮；没打开时的样子也没变。经典风格不受影响——那套本来就是细轨的样子。

#### 派单卡 D3

```text
目标：#461 MD3 开关打开后太「跳」
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：styles_m3_pages.xml:54-60、cell_setting_switch.xml:14-15、activity_setting_search.xml:62、activity_setup_ui.xml:83、activity_test.xml:124、themes.xml:18、themes.xml:25-26、colors_wear_m3.xml:15-17、themes_ui_style.xml:63、styles.xml:83-89
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### D4 · #471 开屏文字改了不生效，建议加确定和提行按钮

#### 反馈原文

- 设备 HUAWEI Nick-AL00 / sdk 29 / 版本 26120701 / 类型 bug。
- 原话：「为什么开屏文字改不了？改了过后，退出应用重进的时候还是没变，试了好几次都没变化。建议加一个确定按钮和提行按钮，谢谢」。
- 维护者回复：「可以的」。

![D4 · #471 图示](assets/d4-471.png)

#### 判读

这条**不是机型问题，也不是登录或存储权限问题**：这一项的值从来没被写进设置存储，链路在开关那一步就断了，退出重进当然还是旧文案。用户提的「确定」和「提行」恰好命中两个互相独立的缺口。

1. **值不落盘**。开屏文字这一行是 `Kind.INPUT_TEXT` 节点（`activity/settings/AppearanceTree.kt:322-326`，key 为 `SettingsKeys.SPLASH_TEXT = "ui_splashtext"`，见 `util/SettingsKeys.kt:78`），并且挂了 `effect = Effect.SPLASH_TEXT`。设置页对输入行的分派规则是：**没有 effect 的输入框交给适配器直接落盘，有 effect 的由页面自己接管**（`activity/settings/SettingGroupActivity.kt:407-414`）。而接管函数 `onInputEffect`（同文件 `:556-579`）只有 TOPBAR_HEIGHT / UI_SIZE / UI_DENSITY 三支，**没有 SPLASH_TEXT，落进最后的 `else -> Unit`**。适配器那一侧（`adapter/SettingsAdapter.kt:391-407`）看到 InputExtra 非空就调用回调并 `return`，不再自己写盘。两头都不写，值只活在行内的输入框里。
2. **读的仍是旧值**。开屏页启动时读的就是同一个 key：`activity/SplashActivity.kt:133` `SharedPreferencesUtil.getString("ui_splashtext", "欢迎使用\nRE:哔哩终端")`。上一步没写，这里自然读到默认值。
3. **换行敲不出来**。这一行的 EditText 在 `res/layout/cell_setting_input.xml:25-30`，写着 `android:imeOptions="actionDone"`；虽然 `adapter/SettingsAdapter.kt:448-451` 给字符串类型设了 `TEXT_FLAG_MULTI_LINE`，但手表输入法的回车键是「完成」而不是「换行」，用户在行内打不出第二行。开屏页本身是按换行符分行渲染的（`SplashActivity.kt:69-70`，行数按 `\n` 算），所以缺的只是一个能插入换行的入口。
4. **没有「确定」这一步**。行内编辑是边打边存，没有提交动作，用户既不知道自己到底存没存上，也没有反悔的机会——这正是「试了好几次都没变化」的体感来源。

#### 源码定位

| 位置 | 事实 |
| --- | --- |
| `activity/settings/AppearanceTree.kt:322-326` | `splash_text` 节点：`Kind.INPUT_TEXT` + `effect = Effect.SPLASH_TEXT`，标题 `settingtext_settinggroupactivity_022`，说明 `setting_lab_splashtext` |
| `activity/settings/SettingGroupActivity.kt:407-414` | 输入行分派：`if (node.effect == Effect.NONE) null else { raw -> onInputEffect(node, raw) }` |
| `activity/settings/SettingGroupActivity.kt:556-579` | `onInputEffect` 只有三支，没有 SPLASH_TEXT，落 `else -> Unit` |
| `adapter/SettingsAdapter.kt:391-407` | `afterTextChanged` 见 InputExtra 非空即 `custom.save(text); return`，不再自行落盘 |
| `activity/SplashActivity.kt:133` | 读 `"ui_splashtext"`，默认「欢迎使用 / RE:哔哩终端」 |
| `activity/SplashActivity.kt:48-58`、`:69-78` | 打字机每字 100ms；行数按换行符算，`reserveTypewriterHeight` 按行数预留高度 |
| `res/layout/activity_splash.xml:11-43` | ScrollView + 垂直居中 TextView，左右各 16dp（文字过长时靠滚动兜底） |
| `activity/reply/WriteReplyActivity.kt:49` | 评论区输入页；已有两个「只当编辑器用」的先例：私信模式（`:81`）与反馈追加说明模式（`:90`） |
| `activity/reply/WriteReplyActivity.kt:204-207` | 进页面先判登录态，`mid == 0` 直接 `finish()`——开屏文字与登录无关，新模式必须绕开 |
| `activity/reply/WriteReplyActivity.kt:234-237` | 换行卡 `R.id.newline` 调 `TextInsertion.insertNewline(editText)` |
| `activity/reply/WriteReplyActivity.kt:347-362` | 表情卡与 @ 卡；追加说明模式下整张卡 `GONE`（隐藏表情 / @ 的现成写法） |
| `activity/reply/WriteReplyActivity.kt:369-396` | 图片卡；追加说明模式按服务端开关收起 |
| `activity/reply/WriteReplyActivity.kt:406-422` | `setupFeedbackNoteMode`：换标题、换提示、装 `InputFilter.LengthFilter`、预填正文 |
| `activity/reply/WriteReplyActivity.kt:429-440` | `submitFeedbackNote`：回传正文并 `finish()` |
| `res/layout/activity_write_reply.xml:156-172` | 发送卡 `R.id.send`；内层 TextView **没有 id**，要改文案得先给它加一个 |
| `activity/settings/SettingGroupActivity.kt:392-426` | `renderNode` 分派：`Kind.NAV` 走 `nav(...) { onNavEffect(node) }` |
| `activity/settings/SettingGroupActivity.kt:588-601` | `onNavEffect`：PICK_FONT / FONT_DOWNLOAD / PICK_BACKGROUND / OPEN_ISLAND，落 `else -> Unit` |
| `activity/settings/SettingGroupActivity.kt:428-436` | `descOf`：副标题按 `DynDesc` 现算（已有 CURRENT_FONT / BACKGROUND_STATE 两个先例） |
| `activity/settings/SettingGroupActivity.kt:135-170` | 两个 `registerForActivityResult` 先例（选字体文件、选背景图） |
| `activity/settings/SettingGroupActivity.kt:228-237` | `refresh()` 只 `notifyDataSetChanged`，`rebuild(groupType)` 才重建条目 |
| `activity/settings/SettingsIndex.kt:282-285` | 搜索索引由 `appearanceEntries()` 从同一棵树派生，改 kind 不影响搜索跳转 |
| `res/values/strings.xml:64`、`:109`、`:1437` | `setting_splash_text_default`、`setting_lab_splashtext`、标题「开屏文字」 |

#### 改法

1. **新增纯函数** `util/SplashTextPolicy.kt`：`MAX_LENGTH = 48`、`MAX_LINES = 4`；`normalize(raw)`（`\r\n` 归一为 `\n`、去掉每行行尾空白、去掉首尾空行）；`enum Reason { TOO_LONG, TOO_MANY_LINES }` 与 `validate(text): Reason?`（先比总长再比行数）；`resolve(text, default)`（全空白时回默认文案，否则 `normalize` 的结果）；`displayLine(text)`（把换行替换成 `" ⏎ "` 并压成单行，供设置行副标题用）。全部不碰 `android.*`，便于 JVM 单测。
2. **补单测** `app/src/test/java/com/RobinNotBad/BiliClient/util/SplashTextPolicyTest.kt`：空白串 / 纯换行 / 恰好 48 字 / 49 字 / 恰好 4 行 / 5 行 / 行尾空格 / `\r\n` 混入；`displayLine` 对多行文本的压缩结果。
3. **编辑器页加第三种模式**（`activity/reply/WriteReplyActivity.kt`）：新增常量 `EXTRA_SPLASH_TEXT = "edit_splash_text"` 与属性 `isSplashText`；把登录闸门（`:204-207`）改成 `if (!splashMode && mid == 0L)`，并且**在闸门之前**就把这个 extra 读出来（现在的 `feedbackId` 是在闸门之后读的，那是历史行为，别顺手改）。
4. **新增** `setupSplashTextMode(intent)`：标题换 `pagename_splash_text`、提示换 `hint_splash_text`、装 `InputFilter.LengthFilter(SplashTextPolicy.MAX_LENGTH)`、预填 `SharedPreferencesUtil.getString(SettingsKeys.SPLASH_TEXT, getString(R.string.setting_splash_text_default))` 并把光标放到末尾（这就是「每次点进去保持上次的文字」）；把 `R.id.emote`、`R.id.at`、`R.id.image` 与 `imageText`、`note_image_row` 全部置 `GONE`——只留换行与确定两张卡。
5. **确定卡改名**：给 `activity_write_reply.xml:161-171` 那个 TextView 加 `@+id/sendText`，模式里 `setText(R.string.btn_confirm_splash)`（「确定」）。点击分派（`:247-257`）在私信、追加说明之后加一支 `if (isSplashText) { submitSplashText(); return }`。
6. **新增** `submitSplashText()`：`val text = editText.text.toString()`；全空白就走 `putStringSync(SettingsKeys.SPLASH_TEXT, 默认文案)` 并提示 `msg_splash_text_reset`，然后 `setResult(RESULT_OK)` + `finish()`；否则先 `SplashTextPolicy.validate`，不通过按原因提示 `msg_splash_text_too_long` / `msg_splash_text_too_many_lines` 并**不关页面**（让用户接着改）；通过就 `putStringSync(SettingsKeys.SPLASH_TEXT, SplashTextPolicy.normalize(text))` 再关。用 `putStringSync`（`util/SharedPreferencesUtil.java:349-351`，内部是 `commit()`）而不是 `putString`：这个值下一次冷启动立刻就要读，同步写完更稳。
7. **节点换成导航行**（`activity/settings/AppearanceTree.kt:322-326`）：`kind` 由 `INPUT_TEXT` 改成 `NAV`，`effect` 仍是 `SPLASH_TEXT`，并新增 `DynDesc.SPLASH_TEXT`（枚举在 `:77`）。这样这一行不再是行内编辑，而是一个入口。
8. **设置页接线**（`activity/settings/SettingGroupActivity.kt`）：`descOf`（`:428-436`）加 `SPLASH_TEXT -> SplashTextPolicy.displayLine(当前值)` 分支，把当前文案显示成副标题；`onNavEffect`（`:588-601`）加 `Effect.SPLASH_TEXT -> launchSplashTextEditor()`；照 `:135-170` 的写法新增一个 `registerForActivityResult` 启动器，回调里 `refresh()`，让副标题跟着更新；`launchSplashTextEditor()` 用 `Intent(this, WriteReplyActivity::class.java).putExtra(WriteReplyActivity.EXTRA_SPLASH_TEXT, true)`。
9. **文案**（`res/values/strings.xml`）：新增 `pagename_splash_text`（开屏文字）、`hint_splash_text`（在这里编辑开屏文字）、`btn_confirm_splash`（确定）、`msg_splash_text_reset`（已恢复默认开屏文字）、`msg_splash_text_too_long`（开屏文字最多 48 个字）、`msg_splash_text_too_many_lines`（开屏文字最多 4 行）；把 `setting_lab_splashtext`（`:109`）改成写清口径的说明：点进去编辑，换行用页面里的「换行」卡，最多 4 行 48 字，清空即恢复默认。

#### 不做什么

- 不动开屏页的渲染与打字机：`SplashActivity.kt` 本来就按换行符分行，`activity_splash.xml` 有 ScrollView 兜底，问题不在这一侧。
- 不改 `cell_setting_input.xml` 的 `imeOptions`：别的输入行（缓存路径、暗号等）仍旧是行内编辑，改全局会连带它们的手感。
- 不给开屏文字加表情、@、图片能力：开屏页只显示纯文本，多出来的入口点了也没效果。
- 不新开一套存储：仍写 `SettingsKeys.SPLASH_TEXT`，老用户的已存值照旧可读。
- 不顺手改 `SplashActivity.kt:133` 里写死的 `"ui_splashtext"` 字面量（与常量同值，改它属于另一条清理）。
- 不动其它 `INPUT_TEXT` 节点（界面大小、Density、顶栏高度、缓存路径、暗号）。

#### 验证

- L0：`./gradlew.bat :app:testStandardDebugUnitTest`（新增 `SplashTextPolicyTest`）+ `./gradlew.bat :app:assembleDebug`。
- L1（Debug 包 + adb）：设置 → 界面与细节 → 开屏文字 → 输入两行 → 点「确定」→ `adb shell run-as ... cat` 读 `shared_prefs` 里的 `ui_splashtext`，确认已写入且带换行；杀进程重进，开屏显示新文案；再进一次编辑器，输入框预填的正是刚存的两行；清空后「确定」→ 开屏回到默认文案且弹出提示；输入 49 字 / 5 行 → 提示且页面不关。
- L2（人工，交用户）：手表上确认编辑器页只有「换行」「确定」两张卡、滚动顺手；4 行满文案在开屏页不溢出、打字机节奏仍正常。

#### 回评话术

> 这项的值从来没被写进设置存储——保存分支漏了这一项，所以退出重进读到的还是旧文案；另外手表输入法把回车当「完成」，行内也敲不出换行。下一版改成点进去是一个编辑器页：只有「换行」和「确定」两张卡，最多 4 行、48 字，清空后确定即恢复默认文案。

#### 派单卡 D4

```text
目标：#471 开屏文字改了不生效，建议加确定和提行按钮
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：AppearanceTree.kt:322-326、SettingsKeys.kt:78、SettingGroupActivity.kt:407-414、SettingsAdapter.kt:391-407、SplashActivity.kt:133、cell_setting_input.xml:25-30、SettingsAdapter.kt:448-451、SplashActivity.kt:69-70、SettingGroupActivity.kt:556-579、SplashActivity.kt:48-58
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### D5 · #460 设置里加一键静音，所有东西不发声

- 反馈：xiaomi（axolotlte），sdk 34，26.12.07，品类 suggestion，正文只有一句「设置里加一个一键静音，所有东西不发声」。维护者回「下个版本加，两档，第一档是链接蓝牙耳机发声，第二档是一切都不发声」。
- 判读：这不是缺陷，是新功能。关键是把「静音」做成一个**输出策略**，而不是再给播放器加一个音量旋钮——播放器本来就有一条软件增益链（0%~100%），静音只是它的一个入口状态。
- 定案（2026-12-08 用户两项）：
  1. **三档**：正常 / 仅蓝牙耳机 / 完全静音（维护者说的两档 + 一个「正常」默认档）；
  2. 选「完全静音」时**通知也不响**（追番更新那条目前会响）。

![D5 · #460 图示](assets/d5-460.png)

#### 源码定位

| 位置 | 事实 |
| --- | --- |
| `app/src/main/java/com/RobinNotBad/BiliClient/player/PlayerVolumePolicy.kt:22-23` | `KEY_GAIN_PERCENT = "player_volume_gain_percent"`，0~100 的软件增益存档 |
| `app/src/main/java/com/RobinNotBad/BiliClient/player/PlayerVolumePolicy.kt:31` | `DEFAULT_PERCENT = 100`（默认满格，保证没动过的人听感不变） |
| `app/src/main/java/com/RobinNotBad/BiliClient/player/PlayerVolumePolicy.kt:34` | `MIN_PERCENT = 0`：0% 才是真静音（采样乘 0），不是暂停 |
| `app/src/main/java/com/RobinNotBad/BiliClient/player/PlayerVolumePolicy.kt:74` | `percentToGain(percent)`：0 → 0.0，100 → 1.0，中间按 24 dB 等分 |
| `app/src/main/java/com/RobinNotBad/BiliClient/player/PlayerVolumePolicy.kt:130-131` | `isMuted(percent) = clampPercent(percent) == 0` |
| `app/src/main/java/com/RobinNotBad/BiliClient/activity/player/PlayerActivity.kt:5578` | `ijkPlayer?.setVolume(gain, gain)`（主播放器） |
| `app/src/main/java/com/RobinNotBad/BiliClient/activity/player/PlayerActivity.kt:5583` | `audioPlayer?.setVolume(gain, gain)`（外挂音轨） |
| `app/src/main/java/com/RobinNotBad/BiliClient/activity/player/PlayerActivity.kt:8400` | `player.setVolume(gain, gain)`（重建播放器后补发，见 #373 那次教训） |
| `app/src/main/java/com/RobinNotBad/BiliClient/activity/video/ShortVideoPlayerActivity.kt:1265` | `playerBridge.setVolume(gain, gain)`（短视频） |
| `app/src/main/java/com/RobinNotBad/BiliClient/player/PlayerControlDelegate.kt:176` | `fun setVolume(volume: Float)`（手势/按键调音量走这里） |
| `app/src/main/java/com/RobinNotBad/BiliClient/activity/video/ShortVideoPlayerActivity.kt:1193-1200` | 可选「音量键直接调系统音量」那条支路（`setStreamVolume`） |
| `app/src/main/java/com/RobinNotBad/BiliClient/util/SettingsKeys.kt:9` | `object SettingsKeys`：所有设置项 key 集中定义 |
| `app/src/main/java/com/RobinNotBad/BiliClient/activity/settings/SettingPlayerChooseActivity.kt:20-55` | 「设置 → 播放」页：播放器选择 / 播放器界面 / 跳过设置 / 清晰度，都用 `MaterialCardView` 当行 |
| `app/src/main/res/layout/activity_setting_player_choose.xml` | 上面那页的布局，新增一行加在这里 |
| `app/src/main/java/com/RobinNotBad/BiliClient/util/MsgNotifier.kt:157-163` | `ensureChannel`：`IMPORTANCE_DEFAULT` 且**没有** `setSound(null, null)` → 追番更新通知会响 |
| `app/src/main/java/com/RobinNotBad/BiliClient/service/PlaybackService.kt:263` | 后台播放通知通道已 `setSound(null, null)` |
| `app/src/main/java/com/RobinNotBad/BiliClient/service/download/DownloadNotifier.kt:43` | 下载通知通道同样无声（另见 :56 / :66 的 `setSound(null)`） |
| `app/src/main/java/com/RobinNotBad/BiliClient/activity/player/PlayerActivity.kt:6596` | 播放器页通知通道也已无声 |

**关键约束**：Android 8.0 起，已创建的 NotificationChannel 的声音/重要性**不能被应用改**（只有用户能在系统设置里改）。所以「静音档」不能靠改既有通道实现，必须新增一个静默通道，把静音档下的通知投进去。

#### 改法

1. **存档**：`util/SettingsKeys.kt` 加 `AUDIO_OUTPUT = "audio_output"`，取值 `"normal"` / `"bt_only"` / `"mute"`，默认 `normal`（脏值同样回落 normal）。
2. **纯函数**：新增 `app/src/main/java/com/RobinNotBad/BiliClient/player/AudioOutputPolicy.kt`：
   - `normalize(raw: String?): String`；
   - `effectivePercent(mode: String, gainPercent: Int, bluetoothConnected: Boolean): Int`——`mute` → 0；`bt_only` 且未连蓝牙 → 0；其余返回钳制后的原增益；
   - `isSilenced(...)`、`labelRes(mode)`（给设置行用）。
   单测：三档 × 蓝牙通断 6 种组合 + 脏值 + 0/100 边界。
3. **蓝牙判定**：新增 `app/src/main/java/com/RobinNotBad/BiliClient/util/BluetoothOutput.kt`——API 23+ 用 `AudioManager.getDevices(GET_DEVICES_OUTPUTS)` 找 `TYPE_BLUETOOTH_A2DP` / `TYPE_BLE_HEADSET` / `TYPE_BLE_SPEAKER`；API 19~22 退回 `isBluetoothA2dpOn`；再注册 `AudioDeviceCallback`（23+）在插拔时重算。
4. **应用点统一**：上面五个 `setVolume` 调用前都过 `AudioOutputPolicy.effectivePercent`；**静音不写存档**——`KEY_GAIN_PERCENT` 保持用户原本的档位，退出静音即恢复。
5. **入口**：`res/layout/activity_setting_player_choose.xml` 加一行「声音输出」，右侧显示当前档位；点击走 `TerminalDialog.singleChoice`（`app/src/main/java/com/RobinNotBad/BiliClient/util/TerminalDialog.kt:171-187`）三档。文案进 `res/values/strings.xml`。
6. **通知**：新增静默通道 `biliterminal_silent`（`IMPORTANCE_LOW` + `setSound(null, null)`）；静音档下发追番更新通知改走它（`MsgNotifier.kt:141-150` 的 Builder 换通道 ID）。缓存失败提醒同理。

#### 不做什么

- **不动系统音量**：那是用户设备上的设置，改它等于替用户改手机。
- **不把「仅蓝牙」实现成强制切音频路由**：路由是系统的事，应用只能观察，硬切会与系统音频策略打架。
- **不覆盖用户存档增益**：静音是运行时状态，不进 `KEY_GAIN_PERCENT`。
- **不给「只静音弹幕音效 / 只静音通知」再加子开关**：三档已经够，再加就是设置迷宫。
- **不改 0% 的语义**：0% 仍是真静音（`isMuted` 依赖它）。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug` + `:app:testStandardDebugUnitTest`；`AudioOutputPolicyTest` 覆盖 6 种组合。
- **L1 设备可观测**：① 选「完全静音」后进播放页，`adb logcat -s BiliClient` 应打出「输出模式 mute → 增益 0」；② 选「仅蓝牙耳机」且未连蓝牙时同样是 0，连上蓝牙耳机的瞬间日志出现重新计算且增益回到存档值；③ `adb shell dumpsys notification --noredact` 看静音档下通知的通道 ID 是 `biliterminal_silent`。
- **L2 人工验收**：手表上外放 / 蓝牙耳机各听一次三档；确认静音档下通知真的不响、取消静音后音量回到原来的百分比。

#### 回评话术

> 加了，在「设置 → 播放」最下面一行「声音输出」，三档：正常发声 / 仅蓝牙耳机 / 完全静音。
> 「仅蓝牙耳机」是没连蓝牙就一律不出声，连上自动恢复；「完全静音」是连蓝牙也不出声，连通知也不响。
> 静音不影响你原来的音量档位，切回「正常发声」就回到你上次调的那个百分比。

#### 派单卡 D5

```text
目标：#460 设置里加一键静音，所有东西不发声
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：PlayerVolumePolicy.kt:22-23、PlayerVolumePolicy.kt:31、PlayerVolumePolicy.kt:34、PlayerVolumePolicy.kt:74、PlayerVolumePolicy.kt:130-131、PlayerActivity.kt:5578、PlayerActivity.kt:5583、PlayerActivity.kt:8400、ShortVideoPlayerActivity.kt:1265、PlayerControlDelegate.kt:176
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### D6 · #452 玩具页禁用右划返回的设置项

![D6 · #452 图示](assets/d6-452.png)

反馈设备 OPPO OWW212、sdk 30、26.12.07、建议。原文：

> 可以加一个Toy页面禁用右划返回的设置项

维护者当时回「可以的」，这条按约定交付。

#### 判读

1. 手表（Wear OS 系）的「右划返回」是**窗口层**手势：它直接 `finish()` 当前 Activity，根本不走 `onBackPressed`（`activity/base/BaseActivity.kt:138-140` 的注释就是这轮踩出来的结论，对应 issue #1）。所以要拦它，唯一的办法是把窗口换成 `windowSwipeToDismiss=false` 的主题。
2. 项目里已经有这条路径：`BaseActivity.forceNoSwipeTheme` 钩子（`:102-113`），`onCreate` 里按「钩子 || 全局 `BACK_DISABLE`」选主题（`:141-147`）。全局那个开关就是设置页的「禁用返回键」（`activity/settings/SettingPrefActivity.kt:104`）。
3. 用户要的是**只对玩具页生效**的一条，不能复用全局开关（那会把全站返回键一起吞掉）。
4. 玩具页本身在私有侧：`util/DeepLinkDispatcher.kt:81-87` 把 toy 链接交给 `OptionalFeatures.openToyFromUrl`，公开构建里没有内置页面，退回系统浏览器。所以公开侧能做的是「开关 + 门面读取点」，真正的生效点在私有玩具 Activity 的 `forceNoSwipeTheme`。

#### 源码定位

| 环节 | 文件:行 | 现状 |
| --- | --- | --- |
| 主题选择 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/base/BaseActivity.kt:141-147` | `setTheme` 的 `noSwipe` 参数 = `forceNoSwipeTheme` 或全局 `BACK_DISABLE` |
| 钩子定义 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/base/BaseActivity.kt:102-113` | `protected open val forceNoSwipeTheme: Boolean get() = false`；注释写明「必须吃掉系统窗口层右滑返回，它直接 finish()」 |
| 现成用例 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/ImageViewerActivity.kt:226-232` | 看图页 `override val forceNoSwipeTheme get() = true`（反馈 #38：横向手势被抢成退出） |
| NoSwipe 主题 | `app/src/main/res/values/themes.xml:139-143` / `:149-151` | `Theme.NoSwipe` / `Theme.NoSwipe.AppCompat` 都是 `windowSwipeToDismiss=false` |
| 全局开关定义 | `app/src/main/java/com/RobinNotBad/BiliClient/util/SettingsKeys.kt:223` | `BACK_DISABLE = "back_disable"` |
| 全局开关 UI | `app/src/main/java/com/RobinNotBad/BiliClient/activity/settings/SettingPrefActivity.kt:104` | `add(SettingSection("switch", "禁用返回键", SettingsKeys.BACK_DISABLE, getString(R.string.desc_back_disable), "false"))` |
| 玩具入口 | `app/src/main/java/com/RobinNotBad/BiliClient/util/DeepLinkDispatcher.kt:81-87` | 交给 `OptionalFeatures.openToyFromUrl`，失败才退回系统浏览器 |
| 玩具门面 | `app/src/main/java/com/RobinNotBad/BiliClient/util/OptionalFeatures.kt:223-240` | 目前只有 `openToyFromUrl` 一个方法 |

#### 改法（用户定三条：紧挨「禁用返回键」/ 默认开 / 公开构建照常显示）

1. `util/SettingsKeys.kt`（紧跟 `:223` 的 `BACK_DISABLE`）新增：

```kotlin
/** 玩具页禁用右划返回（26.12.08，反馈 #452）。只影响内置玩具页，与 [BACK_DISABLE] 的全站口径分开。 */
const val TOY_NO_SWIPE = "toy_no_swipe"
```

2. `activity/settings/SettingPrefActivity.kt:104` 下面加一行（**默认值传 `"true"`**，即默认禁用右划）：

```kotlin
add(SettingSection("switch", getString(R.string.setting_toy_no_swipe), SettingsKeys.TOY_NO_SWIPE,
    getString(R.string.desc_toy_no_swipe), "true"))
```

3. `Util/OptionalFeatures.kt` 的玩具段（`:223-240`）新增一个读取点，让私有侧的玩具 Activity 不必自己知道偏好键名：

```kotlin
/** 玩具页是否禁用右划返回：公开侧统一读偏好，私有玩具页用它覆盖 forceNoSwipeTheme。 */
fun toySwipeBackDisabled(): Boolean = SharedPreferencesUtil.getBoolean(SettingsKeys.TOY_NO_SWIPE, true)
```

4. 私有侧玩具 Activity（`private/` 里那个 WebView 页）加一行 `override val forceNoSwipeTheme: Boolean get() = OptionalFeatures.toySwipeBackDisabled()`。**这一半不进公开仓库**，公开构建里门面方法存在但没人调用，行为与现在完全一致。
5. `strings.xml` 新增两条：`setting_toy_no_swipe` =「玩具页禁用右划返回」；`desc_toy_no_swipe` =「只对内置玩具页生效，页面内滑动不受影响；没有内置玩具页时这条不起作用」。

#### 默认值改成「开」的代价

升级后第一次进玩具页，右划不再退出——对习惯右划返回的人是行为变化。补偿：①这一条独立于全站「禁用返回键」，别的页面照样右划退出；②退出仍可用返回键与表冠键；③设置页说明里写清「只对玩具页生效」，想恢复右划的人关掉即可。

#### 不做什么

- **不把 `BACK_DISABLE` 的语义改宽**：它是全站吞返回键，改它会牵连 `PlayerActivity.kt:1355`（播放页手势）与 `SettingQualityActivity.kt:90`（清晰度页返回）两处判断。
- **不在公开侧维护玩具页代码**：内置玩具页是私有实现，公开仓库只放开关与门面。
- **不动 ImageViewer / 短视频页已有的 `forceNoSwipeTheme = true`**：它们各有自己的前置条件（看图左右翻页、短视频自绘滑动返回）。
- **不加「按页面记忆」的通用机制**：现在只有玩具页有这个诉求，抽象一层只会多一处没用的配置。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug`；给门面方法补一个 JVM 单测（无偏好时返回 true、写成 false 时返回 false）。
- **L1 设备可观测**：玩具页打开时 `adb logcat` 应看到门面读出的值（私有侧加一行 `Logu.d`），确认开关改动即时生效（`BiliTerminal.applyLogSwitches()` 那条口径与其它调试开关一致即可，本项不需要单独应用逻辑）。
- **L2 人工验收**：OWW212 上进玩具广场，①默认状态下从屏幕左缘右划，页面不退出、H5 内的卡片横滑正常；②去设置关掉这条开关，回到玩具页右划应恢复成退出；③在别的页面右划返回，行为没变。

#### 回评话术

> 加了，在「其他设置 → 禁用返回键」下面一条：「玩具页禁用右划返回」，默认开着。
> 它只管内置的玩具页——那两个 H5 页面里横向滑动多，右划经常被系统抢成退出；别的页面右划还是照常返回，想恢复的话把这条关掉就行。

#### 派单卡 D6

```text
目标：#452 玩具页禁用右划返回的设置项
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：BaseActivity.kt:138-140、SettingPrefActivity.kt:104、DeepLinkDispatcher.kt:81-87、BaseActivity.kt:141-147、BaseActivity.kt:102-113、ImageViewerActivity.kt:226-232、themes.xml:139-143、SettingsKeys.kt:223、OptionalFeatures.kt:223-240、SettingsKeys.kt
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

## 组 E · 内容过滤与互动行为

> 屏蔽词 / 屏蔽作者 / 年份筛选 / 投币三连。本组 4 条：E1 #467、E2 #472、E3 #462、E4 #470。

### E1 · #467 首页推荐加标题/标签屏蔽词

#### 反馈原文

- 反馈：sl8541e_1h10，sdk 未知，26.12.07，品类 suggestion，未登录（mid = 0），日志为空。
- 正文：「建议加入原版 b 站的实验性功能——首页推荐中标题和标签屏蔽词功能，用于防止推荐中出现标题
  包括屏蔽词、以及以屏蔽词为标签或主题的视频。」
- 对话：维护者只回一个「可以」。
- 用户 2026-12-08 的验收选择：**匹配范围** = 只匹配标题；**管理入口** = 设置里新增「推荐屏蔽词」子页；
  **命中规则** = 包含即屏蔽、忽略大小写、多词任一命中；**作用范围** = 首页推荐 / 推荐页之外，
  也过滤搜索、热门、相关推荐。

![E1 · #467 图示](assets/e1-467.png)

#### 判读

1. **「标签」这个诉求在当前接口上做不到，只能按标题**：首页推荐走的是
   `x/web-interface/wbi/index/top/feed/rcmd`（`api/RecommendApi.java:61`），该接口每条只有
   `title` / `owner` / `stat` / `pic` / `track_id` / `rcmd_reason` 等字段，
   公开快照的字段表（`bilibili-API/docs/video/recommend.md:355-385`）里**没有任何 tag/tname/topic 字段**；
   代码侧也只取了 `pic` / `title` / `owner.name` / `stat.view` / `track_id` / `duration`
   （`RecommendApi.java:93-108`），连 tname 都没读过。要按标签就得对每张卡再请求一次 tag 接口，
   一页 10~20 张，手表上明显变慢——所以用户选了「只匹配标题」。
2. **过滤管线已经存在，位置也定死了**：推荐页后处理是 `RecommendActivity.kt:402-406` 的
   `postProcess()`：先 `RecommendFilter.withoutBlocked(cards, BlockedAuthorStore.mids())`（`:403`），
   再 `RecommendRerank.rerank(visible, tasteSignal(), recent)`（`:405`）。源码注释（`:396-400`）
   写明「顺序不能反」：被屏蔽的内容先剔掉，才不会因为「常看」拿到重排加分又顶回前面。**关键词过滤要落在
   这两步之间**，否则被屏蔽的视频还会参与多样性计分，把名额占掉。
3. **纯函数有现成形状可抄**：`util/recommend/RecommendMixer.kt:65-78` 的 `object RecommendFilter`
   （`@JvmStatic` 的 `withoutBlocked`）就是「输入卡片列表 + 屏蔽集合，输出保留的列表」，新函数
   `withoutKeywords(cards, keywords)` 与它同形，JVM 单测直接覆盖。注意大小写归一要用 `Locale.ROOT`
   （土耳其语的 I/i 在 `Locale.getDefault()` 下会错），而中文标题没有大小写问题、不受影响。
4. **名单存储有完整先例**：`util/recommend/BlockedAuthorStore.kt`——`KEY`（`:22`）、
   `MAX = 200`（`:25`）、`list()/block()/unblock()/clear()`（`:28-83`）、
   `encode/decode`（`:86-119`，坏数据跳过而不是整表丢弃）。词表照抄这套：SharedPreferences 存一段
   JSON，单测只测 encode/decode 与匹配。
5. **设置入口也只有一处要加**：分组常量在 `SettingGroupActivity.kt:114`（`GROUP_RECOMMEND_BLOCK`）、
   分派在 `:219`、打开分组在 `:1109-1114`、页面在 `:1364-1394` 的
   `buildBlockedAuthorsGroup()`；搜索索引进 `SettingsIndex.kt:462-464`。新增的「推荐屏蔽词」页照
   这套加四行即可，不需要新 Activity。
6. **「作用到搜索」不是零成本**：搜索卡片来自 `SearchApi.java:323` 的 `parseVideoEntry`，
   在 `activity/search/SearchVideoFragment.kt:75-99` 后台取回后主线程去重插入；C7（#472）已经要在同一处挂
   「屏蔽作者」，这次一并挂关键词过滤，注意**翻页不能被过滤掐断**（过滤后本页为空但原列表非空时，继续翻页
   而不是判「到底」）。
7. **热门与相关推荐都是「一次拉一页」的简单结构**：`PopularActivity.kt:67-80`（`addPopular()` 里
   `getPopular` 后 `runOnUiThread` 直接 `addAll`）与 `activity/video/info/VideoRcmdFragment.kt:38-45`
   （`supplyAsyncWithLiveData` 的 `onSuccess` 里直接 new adapter），各加一行过滤即可，没有分页陷阱。
8. **输入与删除都有现成控件**：`util/TerminalDialog.kt:577-624` 的 `input(context, title, hint, initialText,`
   `maxLength, digitsOnly, confirmText, cancelText, onConfirm)` 直接能用（`:611-617` 的确定回调
   给的是 trim 后的文本、空内容不回调）；删除确认照 `SettingGroupActivity.kt:1378-1391` 的
   `TerminalDialog.confirm(...).show()`。

#### 源码定位

| 位置 | 事实 |
| --- | --- |
| `api/RecommendApi.java:61` | 推荐流请求 `x/web-interface/wbi/index/top/feed/rcmd` |
| `api/RecommendApi.java:93-108` | 每条卡只取 pic / title / owner.name / owner.mid / stat.view / track_id / duration，没有标签 |
| `bilibili-API/docs/video/recommend.md:355-385` | 该接口 item 字段表：无 tag / tname / topic |
| `activity/video/RecommendActivity.kt:402-406` | `postProcess()`：先屏蔽作者、再重排（注释说明顺序不能反） |
| `util/recommend/RecommendMixer.kt:65-78` | `RecommendFilter.withoutBlocked(cards, blockedMids)`：纯函数样板 |
| `util/recommend/BlockedAuthorStore.kt:22` / `:25` / `:28-83` / `:86-119` | 名单存储样板：KEY / MAX=200 / 增删清 / encode-decode |
| `activity/settings/SettingGroupActivity.kt:114` / `:219` / `:1109-1114` / `:1364-1394` | 分组常量、分派、打开入口、「屏蔽的作者」页实现 |
| `activity/settings/SettingsIndex.kt:462-464` | 设置搜索索引里的「屏蔽的作者」条目 |
| `util/TerminalDialog.kt:577-624` | `input(...)` 带确定/取消与 maxLength，可直接用于「添加屏蔽词」 |
| `activity/search/SearchVideoFragment.kt:75-99` | 搜索结果回主线程去重插入的位置（C7 也在这里挂屏蔽作者） |
| `activity/video/PopularActivity.kt:67-80` | 热门列表 `addPopular()`：拉一页后直接 addAll |
| `activity/video/info/VideoRcmdFragment.kt:38-45` | 相关推荐：拿到列表直接建 adapter |
| `res/values/strings.xml:3757` | `setting_blocked_authors` =「屏蔽的作者」，新条目文案照此新增 |

#### 改法

1. **新增存储** `util/recommend/BlockedKeywordStore.kt`：`KEY = "recommend_blocked_keywords"`、
   `MAX = 200`；`list(): List<String>`（按加入顺序）、`add(word: String): Boolean`（trim +
   忽略大小写去重，满了丢最早）、`remove(word: String)`、`clear()`、`encode/decode`（照
   `BlockedAuthorStore.kt:86-119` 的写法，坏条目跳过）。
2. **新增过滤纯函数**：在 `RecommendMixer.kt` 的 `object RecommendFilter` 里加
   `withoutKeywords(cards: List<VideoCard>?, keywords: List<String>?): List<VideoCard>`——
   词表为空直接返回原列表；逐卡把 `card.title` 归一到 `Locale.ROOT` 小写后做 `contains`，任一命中即剔除。
3. **接推荐页**：`RecommendActivity.kt:403-406` 改成 `withoutBlocked(...)` → `withoutKeywords(...)`
   `→ rerank(...)`，保持「先剔再排」不变；同时在 `:405` 前加一条
   `Logu.d("recommend", "关键词屏蔽 ${cards.size - visible.size} 条")`，给 L1 取证用。
4. **接其它三处**：`PopularActivity.kt:73-74`（addAll 前过滤）、`VideoRcmdFragment.kt:40-41`
   `（建 adapter 前过滤）、`SearchVideoFragment.kt:88-93`（去重之后、插入之前过滤；沿用 C7 的判据：
   过滤后为空但原列表非空时不置 bottom，继续翻页）。
5. **设置页**：新增 `GROUP_RECOMMEND_KEYWORDS = "recommend_keywords"`（`SettingGroupActivity.kt:114` 旁），
   分派到 `buildBlockedKeywordsGroup()`：首行一个 `nav("添加屏蔽词")` 调 `TerminalDialog.input`（maxLength 20），
   下面每条词一行、`desc` 写「点击删除」，点行弹 `TerminalDialog.confirm` 后 `rebuild(...)`；
   空表时给一行 `text(R.string.text_blocked_keywords_empty)` 说明（照 `:1366-1369`）。
6. **入口与索引**：在 `SettingGroupActivity.kt:1105-1115` 那一批 nav 里加「推荐屏蔽词」一行，
   `SettingsIndex.kt:462-464` 加对应的搜索条目（`text(R.string.setting_blocked_keywords)`）。
7. **文案**（`res/values/strings.xml`，照 `:3757-3762` 的语气）：`setting_blocked_keywords`、
   `desc_blocked_keywords`、`text_blocked_keywords_empty`、`btn_blocked_keywords_add`、
   `hint_blocked_keywords_add`、`msg_blocked_keywords_added/added_failed/removed/removed_failed`。
8. **单测**：新增 `BlockedKeywordStoreTest`（encode/decode 往返、坏 JSON 当空、忽略大小写去重、超上限丢最早）与
   `RecommendFilterKeywordTest`（空词表原样返回、命中剔除、`title` 为 null 不崩、大小写不敏感、多词任一命中）。

#### 不做什么

- 不做标签匹配：推荐接口没有标签字段，逐卡再请求的成本用户已否决（判读 1）。
- 不支持正则、通配符、`#` 前缀语法：用户选的是「包含即命中」，多一套语法只会让人写错。
- 不改服务端反馈接口：本地方案不需要登录也不需要「不想看此内容」信号，命中即隐藏。
- 不动屏蔽作者的名单与逻辑，两者互相独立、互不覆盖。
- 不对动态、直播卡生效：这次挂的四个列表里只有视频卡（`VideoCard`）。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug` + `:app:testStandardDebugUnitTest` +
  `:app:testCoexistDebugUnitTest`；新增两个测试类必须绿。
- **L1 设备可观测**：Debug 包先在设置里加一个必定命中的词（例如某个当前推荐里出现过的字），回推荐页下拉刷新，
  `adb logcat -s BiliClient` 里能看到「关键词屏蔽 N 条」，`uiautomator dump` 的卡片数量比加词前少；
  热门页、相关推荐、搜索结果同样验一遍；删词后刷新恢复。
- **L2 人工验收**：手表上①设置 → 推荐屏蔽词 → 添加/删除都顺畅；②首页推荐里不再出现含该词的视频；
  ③搜索该词时结果里也不出现命中卡片，但页面不会误判「到底」；④词表清空后一切恢复原样。

#### 回评话术

> 加了本地「推荐屏蔽词」：设置 → 推荐屏蔽词里一条一条加，标题里包含该词的视频就不在首页推荐里出现了，
> 大小写不敏感、词之间互不影响；热门、相关推荐、搜索结果也一并过滤。原版那套「按标签屏蔽」在当前接口上
> 拿不到标签字段（一条推荐只给标题、UP 主、播放量这些），要按标签就得每张卡再发一次请求，手表上会很慢，
> 所以这一版只匹配标题。词表存在本机、不需要登录。

#### 派单卡 E1

```text
目标：#467 首页推荐加标题/标签屏蔽词
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：RecommendApi.java:61、RecommendApi.java:93-108、RecommendActivity.kt:402-406、RecommendMixer.kt:65-78、BlockedAuthorStore.kt、SettingGroupActivity.kt:114、SettingsIndex.kt:462-464、SearchApi.java:323、SearchVideoFragment.kt:75-99、PopularActivity.kt:67-80
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### E2 · #472 搜索 / 详情页无法屏蔽作者

- 反馈：`uws6137_1h10_64b`，sdk 27，26.12.07，品类 suggestion：「为什么主页推荐的视频可以屏蔽作者，而搜索出来的视频却无法屏蔽作者，而且视频详情页也不行，可能是因为我没有登录账号，建议在搜索页上也做一个长按屏蔽视频作者的选项」。维护者已回「ok」与「还是建议你登一下账号」。
- 定案（2026-12-08，用户 question-19）：
  - **搜索页长按卡片**出现「屏蔽作者」，且名单**以后也参与搜索结果过滤**（选 A）。
  - **详情页不做入口**（用户原话「详情页不做，只做搜索页……做到长按出现的卡片里」）。
  - **未登录时点屏蔽给一句提示**（选 B）：「已在本机屏蔽，登录后会同步给 B 站」。

![E2 · #472 图示](assets/e2-472.png)

#### 判读

1. **「没登录」不是原因**：`VideoCardMenu.kt:177` 的 `BlockedAuthorStore.block` 只写 SharedPreferences；`requireLogin()`（`:164-165`）只挡「稍后再看 / 收藏」；服务端那一步 `FeedbackApi.dislike(..., REASON_UP)`（`:193`）失败只 `Logu.w`（`:197`）。→ 未登录也能本地屏蔽，只是影响不到 B 站的长期推荐。
2. **搜索页连菜单项都不出现，根因是卡片没带作者 mid**：`api/SearchApi.java:340` 构造 `VideoCard(title, upName, playTimesStr, cover, aid, bvid, "video")` 时没写 `upMid`（字段默认 0，`model/VideoCard.java:55`），而菜单项的显示条件是 `adapter/video/VideoCardMenu.kt:103` 的 `blockAuthorAvailable && videoCard.upMid != 0L`。所以只在搜索页注册回调不会有这一项。
3. **搜索 JSON 本来就有 mid**：公开快照 `bilibili-API/docs/search/search_response.md:12` 的视频条目字段表写着 `mid | num | UP主mid`（示例值见 `:57`）。解析入口 `SearchApi.java:323` 的 `parseVideoEntry` 被两条链路共用——聚合搜索走 `:292`（`getVideosFromSearchResult`）、分类搜索走 `:316`（`getVideosFromTypeResult`）——补一行两处同时生效。
4. **长按回落菜单已经会把回调传下去**：`adapter/video/VideoCardAdapter.kt:214-221`（`:219` 是 `blockAuthorAvailable = onBlockAuthor != null`），搜索页只要给 adapter 挂上 `onBlockAuthor` 就出现该项。
5. **名单目前只喂推荐流**：`activity/video/RecommendActivity.kt:403` 的 `RecommendFilter.withoutBlocked(cards, BlockedAuthorStore.mids())`；过滤纯逻辑在 `util/recommend/RecommendMixer.kt:65-78`（`:73` 遇到 `upMid == 0L` 一律放行）。

#### 源码定位

| 位置 | 现状 | 这条反馈里起什么作用 |
| --- | --- | --- |
| `api/SearchApi.java:323-344` | `parseVideoEntry` 解析一条搜索视频，`:340` 建卡片时丢了 `mid` | 补 `upMid` 的唯一正确位置 |
| `api/SearchApi.java:292`、`:316` | 聚合搜索与分类搜索两个入口都调 `parseVideoEntry` | 一处修好两处生效 |
| `model/VideoCard.java:55` | `public long upMid = 0;` | 没赋值时恒 0，菜单项被 `:103` 挡掉 |
| `adapter/video/VideoCardMenu.kt:103` | 需要 `blockAuthorAvailable` 且 `upMid != 0L` 才加「屏蔽作者」 | 说明单挂回调不够 |
| `adapter/video/VideoCardMenu.kt:174-200` | 屏蔽主体：先落本地名单（`:177`），再发服务端 `dislike`（`:193`），失败只记日志（`:197`） | 未登录提示加在这里 |
| `adapter/video/VideoCardAdapter.kt:214-221` | 长按回落菜单，把 `onBlockAuthor` 传进 `VideoCardMenu.show` | 搜索页挂上就有这一项 |
| `adapter/video/VideoCardAdapter.kt:169` | `fun notifyCardRemoved(cardIndex: Int)` | 屏蔽后逐张删卡片用 |
| `activity/search/SearchVideoFragment.kt:45-54` | `onViewCreated` 里建 adapter，没有挂任何屏蔽回调 | 要挂回调的第一处 |
| `activity/search/SearchVideoFragment.kt:75-99` | 后台线程拿结果 → 主线程去重、插入；`:79` 空页置 `bottom`、`:88-93` 去重后为空也置 `bottom` | 过滤与「不许把屏蔽当成没有更多」都在这段 |
| `activity/search/SearchVideoFragment.kt:122-123` | 刷新时 adapter 为 null 才新建 | 第二处建 adapter，别漏挂 |
| `util/recommend/RecommendMixer.kt:65-78` | `RecommendFilter.withoutBlocked`，`:73` 对 `upMid == 0` 放行 | 搜索页直接复用，不另写过滤 |
| `util/RecommendPagePolicy.kt:96` | `filterNewCards` 按 bvid 去重 | 过滤要排在它前面 |
| `activity/video/RecommendActivity.kt:449-460` | 推荐页「清掉本页该作者卡片」的现成写法（从后往前删） | 搜索页照抄 |
| `activity/settings/SettingGroupActivity.kt:1358-1383` | 设置页已有屏蔽名单的查看与解除（`:1365` 读、`:1383` 解） | 不加第二套名单 UI |
| `res/values/strings.xml:3633-3636` | 屏蔽作者的四条现成文案 | 新提示紧跟其后 |
| `bilibili-API/docs/search/search_response.md:12` | 公开快照：视频条目含 `mid`（UP主mid） | 补字段的依据，来自公开文档 |

#### 改法

1. `api/SearchApi.java:340` 之后补一行 `videoCard.upMid = card.optLong("mid", 0L);`（放在构造之后、`:342` 的 `duration` 之前），注释里写明字段依据是公开快照 `bilibili-API/docs/search/search_response.md:12`。
2. `activity/search/SearchVideoFragment.kt:45-54` 给 adapter 挂回调（`onBlockAuthor = { card -> blockAuthor(card) }`），并抽一个私有方法 `attachBlockAuthor(adapter)`，让 `:122-123` 那条「刷新时新建 adapter」的路径也走它，避免第二处漏挂。
3. 新增私有方法 `blockAuthor(card: VideoCard)`，照 `RecommendActivity.kt:449-460`：`upMid == 0L` 直接 return；从后往前遍历 `videoCardList`，同 `upMid` 的一律 `removeAt(i)` 并 `notifyCardRemoved(i)`（`VideoCardAdapter.kt:169`）。
4. 搜索过滤（用户选 A）：在 `SearchVideoFragment.kt` 后台线程里、`stale()` 检查通过之后（紧接 `:75`）加 `val visible = RecommendFilter.withoutBlocked(list, BlockedAuthorStore.mids())`，后面 `:79` 的空页判断、`:87` 的 `filterNewCards`、`:96-98` 的插入全部改用 `visible`。
5. **翻页不能被屏蔽掐断**：`:88-93` 现在是「去重后为空就 `bottom = true`」。加了过滤后要分开两种空——`visible.isEmpty() && list.isNotEmpty()`（整页都是被屏蔽的作者）不置 `bottom`，直接 `page++` 再发一次；`fresh.isEmpty() && visible.size == list.size`（真的全是重复条目）才按原逻辑收尾。理由：把「屏蔽了某人」当成「没有更多了」会让搜索永久翻不动。
6. 未登录提示（用户选 B）：`VideoCardMenu.kt:180-188` 在 `added == true`、提示「已屏蔽」之后追加一次登录态判断（`SharedPreferencesUtil.getLong(SharedPreferencesUtil.mid, 0) == 0L`），用 `MsgUtil.showMsgLong` 补一句新文案；文案加进 `res/values/strings.xml`（紧跟 `:3636`），建议名 `msg_video_card_menu_block_author_local_only`，正文「已在本机屏蔽，登录后会同步给 B 站」。
7. 详情页保持原样：`activity/video/info/VideoInfoFragment.kt:800-816` 的分享面板仍是五项。

#### 不做什么

- 不给 `VideoInfoFragment` 加任何屏蔽入口（用户选项 B 的明确答复）。
- 不在搜索页另开一套名单、也不复制一份过滤逻辑：名单仍是 `BlockedAuthorStore`（`util/recommend/BlockedAuthorStore.kt:20`），过滤仍是 `RecommendFilter`。
- 不改请求参数去「让服务器别返回」：过滤只在本机做，`RecommendMixer.kt:61-63` 写明的语义不变。
- 不把 `upMid == 0` 当命中（`RecommendMixer.kt:73` 保持放行），宁可多显示一张也不滤空整屏。
- 不动排行榜 / 收藏夹 / 历史这些非信息流列表的长按菜单（`VideoCardMenu.kt:86-87` 已写明「其它列表不该出现这一项」）。

#### 验证

- L0：`./gradlew.bat :app:testStandardDebugUnitTest`（新增 `SearchBlockedAuthorTest`：`parseVideoEntry` 对带 `mid` / 缺 `mid` 的条目分别得到 `upMid` 为实际值 / 0；翻页判定对「整页被屏蔽」必须返回继续翻页而不是 `bottom`）+ `./gradlew.bat :app:assembleDebug`。
- L1（Debug 包 + adb）：搜索一个已知 UP 主的视频 → 长按卡片出现「屏蔽作者」；点掉后本页该作者卡片全部消失且 logcat 无异常；再搜同一关键词 → 该作者的卡片不再出现；未登录状态下再点一次 → 弹出「已在本机屏蔽……」；整页都被屏蔽时日志显示仍在翻下一页而不是「没有更多了」。
- L2（人工，交用户）：手表圆屏上确认长按菜单多一项后仍能完整滚动；屏蔽后搜索为空的空态文案不误导。

#### 回评话术

> 推荐页能屏蔽、搜索页不能，不是登录的问题：搜索接口返回的卡片里没带作者的 mid（`SearchApi.java:340`），本地名单无从匹配，所以那一项根本没出来。这次给搜索卡片补上了作者 mid，搜索页长按也能屏蔽，屏蔽后搜索结果里也会一并过滤掉。详情页没有加新入口——那里没有卡片可长按，从列表长按更顺手。未登录时点屏蔽会多提示一句：本机已生效，登录后会同步给 B 站。

#### 派单卡 E2

```text
目标：#472 搜索 / 详情页无法屏蔽作者
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：VideoCardMenu.kt:177、SearchApi.java:340、VideoCard.java:55、VideoCardMenu.kt:103、SearchApi.java:323、VideoCardAdapter.kt:214-221、RecommendActivity.kt:403、RecommendMixer.kt:65-78、SearchApi.java:323-344、SearchApi.java:292
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### E3 · #462 空间投稿 / 历史记录按年份筛选

- 反馈：samsung（heartul），sdk 34，26.12.07，品类 bug，正文「你好，开发者，我觉得在用户信息当中的视频一栏 可以尝试再加入一个根据年份来查找用户投稿的视频 对于搜寻一些 UP 主的老视频可能有帮助」。维护者回「ok，我可以试试看」。
- 追加需求（2026-12-08 用户原话）：「历史记录页面也要有这个功能」。
- 判读：两个页面做同一件事——在**已加载的列表**上按年份收窄。两个接口都没有年份参数（空间投稿接口没有、
  历史游标接口只有 max/business/view_at/type/ps），所以只能客户端筛；而客户端筛的致命短板是「老年份根本还没加载」，
  于是必须自带续翻：选中某年后继续翻页，直到翻出更早的年份为止。
- 定案（2026-12-08 用户拍板，6 项）：
  1. 入口把现有「排序」弹窗升级成「筛选」弹窗（上半排序、下半年份），**不新增图标**；
  2. 年份只列「已加载条目里出现过的年份」，按年降序，外加常驻的「全部年份」，不写死年份范围；
  3. 选了具体年份就自动把排序切回「最新发布」——播放/收藏排序不按时间排，判断不出「跨过年份」这个边界；
  4. 卡片**不**显示日期，保持现状；
  5. 历史页的年份用**观看时间**（view_at），不用投稿时间（历史列表不返回投稿时间，逐条反查等于把请求数翻倍）；
  6. 两页的年份都**不显示条数**：已加载数 ≠ 总数，写上去会误导（效果图里那行「32 条」只是示意图）。

![E3 · #462 图示](assets/e3-462.png)
![E3 · #462 附图](assets/e3-462-1.png)

#### 源码定位

| 位置 | 事实 |
| --- | --- |
| `api/UserInfoApi.java:208-235` | `getUserVideos`：翻页 + 关键词 + 排序，解析 `vlist` |
| `api/UserInfoApi.java:243-246` | `normalizeOrder`：白名单只有 pubdate / click / stow |
| `api/UserInfoApi.java:256-264` | `buildUserVideoUrl`：关键词在签名前编码、`order_avoided=true`、`ps=40`、`tid=0` |
| `api/UserInfoApi.java:281-290` | `encodeKeyword`：WBI 签名用的关键词编码 |
| `model/VideoCard.java` | 目前**没有** created / pubTime 字段 → 空间页必须先补；`viewAt` 已有 |
| `bilibili-API/docs/user/space.md:2554` | 端点 `x/space/wbi/arc/search` |
| `bilibili-API/docs/user/space.md:2569` | `order` 取 pubdate / click / stow |
| `bilibili-API/docs/user/space.md:2571` | `keyword` 参数 |
| `bilibili-API/docs/user/space.md:2638` | `vlist[].created` = 投稿秒级时间戳（年份的唯一来源） |
| `activity/user/info/UserVideoFragment.kt:30` | `SpaceVideoSortOption(labelRes, order)` |
| `activity/user/info/UserVideoFragment.kt:69-71` | `SORT_OPTIONS` 三项：最新发布 / 最多播放 / 最多收藏 |
| `activity/user/info/UserVideoFragment.kt:57` | `sortOrder` 字段，默认 `ORDER_PUBDATE` |
| `activity/user/info/UserVideoFragment.kt:122` | `onSaveInstanceState` 存 `STATE_SORT_ORDER` |
| `activity/user/info/UserVideoFragment.kt:132-141` | 恢复排序，且**只在关键词/排序真变了**时重拉 |
| `activity/user/info/UserVideoFragment.kt:158` | `sortButton` 点击 → `showSortDialog()` |
| `activity/user/info/UserVideoFragment.kt:183-193` | `updateSortButton`：非默认档把图标染主题色 + contentDescription |
| `activity/user/info/UserVideoFragment.kt:200-217` | `showSortDialog`：走 `TerminalDialog.singleChoice`（:204-209），自己 dismiss（:210），末尾 `loadFirstPage()`（:215） |
| `activity/user/info/UserVideoFragment.kt:222-280` | `loadFirstPage`：重拉第一页、清空后重建 adapter（:251-255）、滚回顶部并展开搜索栏（:259-260） |
| `activity/user/info/UserVideoFragment.kt:282` | `continueLoading(page)`：翻页追加，靠 `loadGeneration` 丢弃过期批次 |
| `res/layout/fragment_user_video.xml:45-65` | `keywordInput` |
| `res/layout/fragment_user_video.xml:73-85` | `sortButton`（30dp；注释写明必须声明在 EditText 之后，否则被盖住） |
| `res/layout/fragment_user_video.xml:88-94` | `searchButton`：透明热区 |
| `util/TerminalDialog.kt:171-187` | `singleChoice`：选中项主色 + 加粗 + 右侧 ✓，**不自动关闭** |
| `util/TerminalDialog.kt:732` | `Sheet`：弹窗骨架（标题 / 行容器 / 提示行） |
| `util/TerminalDialog.kt:1113` | `addItem` 加一行 |
| `util/TerminalDialog.kt:1142` | `addMessage` 加一行不可点的小字（拿来当组头） |
| `util/TerminalDialog.kt:1364` | `paintSelection` 刷选中态 |
| `util/TerminalDialog.kt:1409` | `Row`：行的 root / 文本视图 |
| `api/HistoryApi.java:44-47` | 注释：历史接口参数只有 max/business/view_at/type/ps，**没有 keyword/q** |
| `api/HistoryApi.java:177-235` | `getHistory`：游标翻页，business 只留 archive / pgc |
| `api/HistoryApi.java:207` | `view_at` 是观看时间（秒） |
| `api/HistoryApi.java:214` | `card.viewAt = viewAt`：历史页不需要新字段 |
| `api/HistoryApi.java:232` | 下一页游标就是 `cursor.view_at` |
| `activity/user/HistoryActivity.kt:38` | `videoList`：显示视图 |
| `activity/user/HistoryActivity.kt:48` | `allHistory`：所有已加载记录（过滤只在这上面做） |
| `activity/user/HistoryActivity.kt:119-139` | `setupSearchBar`：复用公共 `filterBar`，用代码 addView 搜索条，并藏掉自带三项（:122-124） |
| `activity/user/HistoryActivity.kt:190-203` | `applyHistoryFilter`：关键字过滤 + `updateList`（:194，原地刷新不重建 adapter）+ 空态（:195-202） |
| `activity/user/HistoryActivity.kt:90-110` | `continueLoading`：历史翻页 |

#### 改法：空间投稿页（8 步）

1. **补投稿时间**：`model/VideoCard.java` 加 `created`（秒）；`api/UserInfoApi.java:208-235` 解析 `vlist[].created`
   （文档 `bilibili-API/docs/user/space.md:2638`），缺失记 0。
2. **弹窗升级**：`UserVideoFragment.showSortDialog()`（`:200-217`）改成 `showFilterDialog()`——先用 `TerminalDialog`
   新增的 `singleGroupChoice` 画两组：组头「排序」「按年份」，组内条目分别走 `addItem`。选中态继续用 `paintSelection`。
3. **年份列表**：`yearsOf(videoList)` 去重降序，前面恒加「全部年份」；**不带条数**。
4. **选中年份**：`year != null && sortOrder != ORDER_PUBDATE` 时先切回最新发布并 `loadFirstPage()`；
   随后 `ensureYearLoaded(year)` 续翻——只要最后一条的年份 ≥ 目标年且未 `bottom`，就 `continueLoading` 下一页，
   最多 20 页（800 条）封顶，到顶给一句「该年份可能还有更多，下拉刷新再试」。
5. **展示视图**：原始列表 `allVideos` 全留；`videoList` 只放过滤结果，过滤后重建 adapter（沿用 `:254` 的写法），
   关键词与年份**叠加**生效。
6. **清除入口**：`fragment_user_video.xml` 在 `sortButton` 旁加一个 30dp 的年份 chip（默认 `gone`），
   文案「2023 ✕」；点击即回到「全部年份」，**不重拉**，只是重算视图。
7. **状态保存**：`STATE_YEAR` 与 `STATE_SORT_ORDER`（`:122` / `:132-141`）同进同出，重建后筛选不丢。
8. **纯函数 + 单测**：新增 `util/YearFilter.kt`（见下），单测覆盖跨年、`created=0`、空列表、只有一年。

#### 改法：历史记录页（6 步）

1. **不动接口**：`HistoryApi.getHistory`（`:177-235`）不改，年份直接读已回填的 `card.viewAt`（`:214`）。
2. **入口**：`setupSearchBar()`（`:119-139`）在搜索条右侧再 addView 一个年份 chip（同款 TextView 写法，
   沿用「不新增 res/layout」这条口径，见 `:117` 的注释），默认 `gone`。
3. **弹窗**：历史页只有年份一组，直接用现成的 `TerminalDialog.singleChoice`（`:171-187`），不必分组。
4. **续翻**：历史游标是 view_at 倒序，所以「已跨过该年」= 最后一条的年份 < 目标年；不满足且未 `bottom` 就
   循环 `continueLoading`（`:90-110`），同样 20 页封顶。
5. **过滤**：`applyHistoryFilter()`（`:190-203`）在 `FavoriteSearchPolicy.filter` 之后再叠年份谓词，
   `updateList` 原地刷新；空态文案加一条「该年份还没加载到记录」。
6. **状态**：Activity 重建会重拉，年份不进 `onSaveInstanceState`——与现有「关键词不持久」保持一致（口径统一优先）。

#### 两页共用

- 新增 `util/YearFilter.kt` 纯函数（无 Android 依赖，可跑 JVM 单测）：
  - `yearOf(seconds: Long): Int`：秒级时间戳转年份，`0` / 负数返回 `0`（= 未知）；
  - `yearsOf(cards): List<Int>`：去重降序，剔除 `0`；
  - `matchesYear(seconds: Long, year: Int): Boolean`：`year == 0` 视为「全部年份」恒真；
  - `beyondYear(seconds: Long, year: Int): Boolean`：判断「已经翻到比目标年更早的条目」，续翻循环用它收尾。
- `TerminalDialog.singleGroupChoice(context, title, groups, checkedFlatIndex, onPick)`：以 `singleChoice`（`:171-187`）
  为样板，组头用 `addMessage`（`:1142`），其余与原版一致；只服务空间页，别处将来可复用。

#### 不做什么

- **不加服务器端年份参数**：两个接口都不支持，硬塞只会得到 400 或静默忽略。
- **不在卡片上显示日期**：用户明确选了「保持原样」（第 4 项定案）。
- **不让年份列表写死最近 5 年**：老 UP 主的早期投稿可能就只有 2016 年的，写死会直接搜不到。
- **不显示每个年份的条数**：已加载数 ≠ 总数。
- **不给历史页加排序**：历史只有「观看时间倒序」一种真实顺序，加排序就是自造语义。
- **不动「稍后再看」/「未看完」三项筛选**：`HistoryActivity.kt:122-124` 现在是把它们藏掉的既有口径，本次不改。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug`；`YearFilterTest` 覆盖跨年边界（12-31 23:59:59 与次年 01-01 00:00:00）、
  `created=0` 在选具体年份时不出现、选「全部年份」时全量返回。
- **L1 设备可观测**：Debug 包装到有历史记录的账号上——① `uiautomator dump` 里点开筛选弹窗能看到「排序」「按年份」两个组头；
  ② 选一个早年（如 2023）后，`adb logcat` 里出现续翻日志（页码递增到跨年为止），列表条数从 0 变为 >0；
  ③ chip 文本为「2023 ✕」，点 chip 后 chip 变 `gone` 且列表回到全量。
- **L2 人工验收**：① 手表上弹窗在 300×300 表盘里滚得下去、组头看得清；② 续翻时那条加载提示会不会挡住列表；
  ③ chip 与搜索栏挤不挤（空间页是 AppBar 里 scroll|snap 的搜索栏，历史页是 filterBar 一行）。

#### 回评话术

> 加上了：空间投稿页右上角的排序按钮点开现在是「筛选」，上半是排序，下半是「按年份」——年份直接从你已经翻到的
> 列表里取，选中哪一年就只剩那一年的投稿，同时会自己往下多翻几页，免得半年份的记录还没加载；选年份时会自动
> 切回「最新发布」，因为按播放量排序没法判断翻到哪年为止。历史记录页同样加了年份（按观看时间算，找「我去年看过
> 什么」比较顺）。两点先说明：年份只覆盖已加载到的记录，条数不显示——那个数字不是总数，标出来会骗人。

#### 派单卡 E3

```text
目标：#462 空间投稿 / 历史记录按年份筛选
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：UserInfoApi.java:208-235、UserInfoApi.java:243-246、UserInfoApi.java:256-264、UserInfoApi.java:281-290、VideoCard.java、UserVideoFragment.kt:30、UserVideoFragment.kt:69-71、UserVideoFragment.kt:57、UserVideoFragment.kt:122、UserVideoFragment.kt:132-141
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### E4 · #470 投币报 34005，三连后重进图标仍是灰的

#### 反馈原文

> 投币是报错34005而且三连后退出视频重新点进去不知道为什么框还是灰色的

环境：OPPO OW20W2 / Android 8.1（sdk 27）/ 26.12.01 / bug / **已登录**（mid 非 0）。
维护者回复「收到，现在改一下」，thread 其余为闲聊，无技术信息。

日志（1572 字符）里没有一条投币请求的响应行，但能读出两件事：

- 12-07 18:28 / 18:36 / 18:51 三次 `CookieRefresh` 周期刷新连续失败（1→2→3 次，5/10/20 分钟退避），18:35 还有一次 OpusApi 风控回退——反馈当时**连登录态的周期性校验都不通**；
- 19:06:45、19:06:53、19:06:56、19:06:59、19:07:04 五条 dialog 日志是同一个投币弹窗（`投 1 枚硬币` `hit=[0,0][166,88]`、`投 2 枚硬币` `hit=[168,0][334,88]`）——用户连开了五次，说明每次都失败、每次都还能再弹。

![E4 · #470 图示](assets/e4-470.png)

#### 判读

34005 不是「投币失败」，是「**这稿已经投满币了**」：公开快照 `bilibili-API/docs/video/action.md:276` 的码表写得明白（-104 硬币不足、34002 不能给自己投、34003 非法数量、34004 间隔太短、34005 超过投币上限）。用户被报这个码，说明 App 本地认为「还能投」而服务端认为「早投满了」——问题在本地那份状态，不在接口。

**1. 本地从来不知道「已经投过几枚」。** 视频详情唯一的写入点是 `api/LikeCoinFavApi.java:46-63` 的 `getVideoStats`（GET `x/web-interface/archive/relation`，:54-58 写 followed/liked/disliked/favoured/coined）；`api/VideoInfoApi.java:31-49` 拿完详情顺手调它（:37 bvid 入口、:47 aid 入口），**返回值被丢掉**，请求失败时四个状态位静默保持默认 false/0。而可投上限是本地按版权推的（`api/VideoInfoApi.java:171`：转载 1、其余 2）。于是 `util/CoinAmountPolicy.kt:26-34` 的 `options(2, 0)` 恒等于 [1, 2]：**已经投满的稿件照样弹两个按钮**，用户一点就是 34005。

**2. 失败只丢一串裸码，本地也不改账。** `activity/video/info/VideoInfoFragment.kt:418-456` 的失败分支只认 -403 与 34002（:443-447），其余拼成「投币失败：34005」（:442）；既没有把这稿标成「已投满」，也没点亮图标，用户下次点还是同样的弹窗、同样的错误——日志里连开五次正是这个循环。

**3. 三连后重进还是灰的，是「本地账没记」，不是缓存坏了。** 三连接口只回 code（`api/LikeCoinFavApi.java:19-26` 只 `getInt("code")`，`data` 整个丢掉），成功分支只点亮三个图标（`VideoInfoFragment.kt:954-958`），`stats` 一个字段都不写；而退出再进详情页时 `util/TerminalContext.java:301-314` 命中 LRU 就直接返回同一份 `VideoInfo`（:151-157 按 aid 与 bvid 双键写入），那份 stats 仍是三连前的 → `VideoInfoFragment.kt:595-600` 看到 `coined == 0`、`liked == false`、`favoured == false`，三个图标照旧灰。**缓存里存的就是同一个实例，把 stats 补上它就跟着对；不需要清缓存。**

**4. 专栏侧更硬：连投币请求都发不出去。** `stats.coin_limit` 全工程只有 `api/VideoInfoApi.java:171` 一处赋值，专栏解析（`api/ArticleApi.java:95-104`）从头到尾没碰它，因此 `article.stats.coin_limit` 恒为 0 → `adapter/article/OpusContentAdapter.kt:82` 的 `CoinAmountPolicy.options(0, coined)` 恒为空 → :84 永远提示「投币数量到达上限」。这与 34005 同根：本地不知道自己还能投几枚。

#### 源码定位

| 位置 | 事实 |
| --- | --- |
| `api/VideoInfoApi.java:31-49` | `getVideoInfo`（bvid / aid 两个入口）取完详情顺手调 `getVideoStats`，**返回值丢弃**；状态请求失败时静默留默认值 |
| `api/VideoInfoApi.java:163-172` | 解析 `stat`：view / like / coin / reply / danmaku / favorite 来自服务端，`coin_limit` 按版权本地推（转载 1、其余 2），**coined 不在这里** |
| `api/LikeCoinFavApi.java:46-63` | 唯一的「已投几枚 / 是否已赞」来源；:48 未登录直接返回空结果，:54-58 写五个状态位，异常只 `MsgUtil.err` |
| `api/LikeCoinFavApi.java:19-26` | 三连只取 `code`，`data` 里的 like / coin / fav / multiply 全丢 |
| `api/LikeCoinFavApi.java:37-44` | 投币只回 `code`，同样丢 `data` |
| `bilibili-API/docs/video/action.md:722-729` | 三连 `data` 四个字段：like / coin / fav 为布尔，multiply 为投币枚数（默认 2） |
| `bilibili-API/docs/video/action.md:276` | 投币码表：-104 硬币不足、-111 csrf 失败、-400 请求错误、-403 账号异常、10003 稿件不存在、34002 不能给自己投、34003 非法数量、34004 间隔太短、**34005 超过投币上限** |
| `bilibili-API/docs/article/action.md:82` | 专栏投币同一张码表（有 34005，无 34004） |
| `bilibili-API/docs/article/action.md:72` | 专栏投币 `multiply` 上限同样为 2 |
| `util/CoinAmountPolicy.kt:26-34` | `options(coinLimit, coined)`：limit 先 `coerceIn(0, 2)`，remain = limit − coined，0 → 空 / 1 → [1] / 否则 [1, 2] |
| `activity/video/info/VideoInfoFragment.kt:370-409` | 弹窗：:372 请求中拦截、:376 未登录、:384 用 stats 算选项、:386 空则「投币数量到达上限」、:389-408 一档 / 两档形态 |
| `activity/video/info/VideoInfoFragment.kt:418-456` | 请求：:428 成功才 :430 `coined += count`、:432-434 用 `coin_limit` 封顶、:435 `coin += count`、:438-439 改计数 + 点亮；失败 :441-449 只认 -403 / 34002 |
| `activity/video/info/VideoInfoFragment.kt:926-974` | 三连：长按 2s（:969 `postDelayed(…, 2000)`）、:948 请求互斥、:952 只取 code、:954-958 只点亮图标、:959 成功提示、:960 失败带码 |
| `activity/video/info/VideoInfoFragment.kt:536-538`、`:658-660` | 三个计数控件 like_label / coin_label / fav_label 与进页渲染 |
| `activity/video/info/VideoInfoFragment.kt:595-600` | 进页按 stats 点图标：coined / liked / favoured 为默认值就是灰的 |
| `activity/video/info/VideoInfoFragment.kt:301`、`:429` | 局部 `coinAdd` 只加不读（死计数） |
| `util/TerminalContext.java:301-314` | `getVideoInfoByAidOrBvId` 先查 LRU，命中直接返回同一实例、不再请求 |
| `util/TerminalContext.java:151-157` | `cacheVideo` 按 aid 与 bvid 双键写入 `contentLruCache` |
| `api/ArticleApi.java:95-104` | 专栏解析：:101-103 写 liked / favoured / coined，**没有写 coin_limit** |
| `adapter/article/OpusContentAdapter.kt:73-107` | 专栏投币弹窗，:82 直接读 `article.stats.coin_limit` |
| `adapter/article/OpusContentAdapter.kt:110-146` | 专栏投币请求，:133 只认 34002，其余拼裸码 |
| `adapter/article/OpusContentAdapter.kt:326-328` | 三态图标按 `stats.liked` / `coined > 0` / `stats.favoured` 渲染 |
| `api/ApiErrorText.kt:14-67` | 公共错误文案唯一出处；`uploadFailed` 的 `when` 就是「已知码翻人话、未知码带码兜底」的现成形状 |
| `model/Stats.java:13-32`、`:38-57`、`:77-96` | 字段与 Parcelable 读 / 写必须成对改（本条不新增字段） |

#### 改法

1. **错误码表抽一处**（用户口径：视频与专栏共用）。新增纯函数 `api/CoinActionError.kt`（`object`，不碰 Android，便于 JVM 单测），两个入口都返回 `String?`，`null` 表示成功：
   - `coinMessage(code: Int)`：-101 → `ApiErrorText.loginRequired()`；-102 / -111 → `tokenExpired()`；-104 → 「硬币不足了，先去攒点吧」；-400 → `requestIllegal()`；-403 → 「当前请求触发B站风控」；10003 → 「稿件不存在或已删除」；34002 → 「不能给自己投币哦」；34003 → 「投币数量不合法」；34004 → 「投得太快了，过几秒再试」；**34005 → 「这稿子已经投满币了」**；其余 → `ApiErrorText.opFailed(code)`。
   - `tripleMessage(code: Int)`：0 → null；-101 / -111 / -400 / -403 / 10003 同上；其余 → `ApiErrorText.opFailed(code)`。
   - 配套 `app/src/test/…/CoinActionErrorTest.kt`：0 返回 null、34005 那句、未知码带码兜底。
2. **三连把账记回来**。新增 `api/LikeCoinFavApi.java` 重载 `public static int triple(long aid, Stats stats)`：照旧发请求、照旧返回 code，额外在 `code == 0` 时按 `data` 写回——`stats.liked = data.optBoolean("like")`、`stats.favoured = data.optBoolean("fav")`、`multiply = data.optInt("multiply", 2)`，`coin` 为 true 时 `stats.coined += multiply` 且 `stats.coin += multiply`。旧签名 `triple(long)` 保留一行转发（当前唯一调用点是 `VideoInfoFragment.kt:952`，不删是为了不牵动别处编译）。
3. **三连成功分支改「先记账、再刷新、再提示」**（`VideoInfoFragment.kt:952-960`）：`LikeCoinFavApi.triple(aid, info.stats)` → code == 0 时在同一个 `runOnUiThread` 里依次：点三个图标（保留现写法）、刷新三个计数（`likeLabel` / `coinLabel` / `favLabel`，控件按 `:536-538` 的写法取，需要把它们提到能读到的地方）、`MsgUtil.showMsg("三连成功")`；失败分支改成 `MsgUtil.showMsg(CoinActionError.tripleMessage(code) ?: 成功)`。
4. **让缓存里那份也跟着新**。`util/TerminalContext.java` 增加公开方法 `public void refreshCachedVideo(VideoInfo videoInfo)`，内部就是 `cacheVideo(videoInfo)`（同一实例重新 put 一遍，两个键都在，不新增缓存策略）。三连成功与投币成功后各调一次，保证「退出再进走 LRU」这条路拿到的是刚记过账的 stats。
5. **点投币前先补查一次真实状态**（用户口径 recheck）。`VideoInfoFragment` 加字段 `private var statsFresh = false`；`showCoinAmountDialog`（:370-409）在登录判断之后、算 options 之前，若 `!statsFresh` 就先到子线程 `LikeCoinFavApi.getVideoStats(info)`：返回 `code == 0` → 主线程置 `statsFresh = true` 并继续原流程（此时 options 用的是真实已投枚数）；返回非 0 或抛异常 → 提示「暂时查不到这稿的投币状态，过一会儿再试」并**直接 return（不发请求）**。投币或三连成功后同样置 `statsFresh = true`。
6. **34005 就地治愈**（用户口径 heal）。`requestCoin` 的失败分支（:441-449）整体换成 `val msg = CoinActionError.coinMessage(result)`，并在 `result == 34005` 时再做三件事：`info.stats.coined = if (info.stats.coin_limit > 0) info.stats.coin_limit else CoinAmountPolicy.MAX_COIN`（本地账记满）、`ThemeTint.setActiveIcon(coin, R.drawable.icon_coin_1)`（图标点亮）、`statsFresh = true`。这样用户再点直接走 :386 的「投币数量到达上限」，不会再发一次必然失败的请求。
7. **专栏侧同样两处**。`api/ArticleApi.java:103` 之后补 `stats.coin_limit = 2;`（注释写明依据：`bilibili-API/docs/article/action.md:72` 专栏投币上限同样为 2），让弹窗能正常出按钮；`adapter/article/OpusContentAdapter.kt:132-139` 的失败分支改用 `CoinActionError.coinMessage`，`34005` 同样走「记满 + 点亮 + 人话」。

这七步里没有一句用户可见文案进 `strings.xml`：`api/ApiErrorText.kt:6-8` 那条注释已经定过口径——API 层纯函数要跟着 JVM 单测跑，单测环境没有 Context，所以「错误码 → 人话」的映射留在代码里，全工程只此一处。

#### 不做什么

- 不改 `coin_limit` 的本地推导口径（`VideoInfoApi.java:171` 的转载 1 / 其余 2）：公开快照里服务端并不给这个字段，改成「先问服务端上限」等于凭空造接口。
- 不给 `Stats` 加新字段：「状态是否已核实」用 Fragment 局部标记，Parcelable 的读（:38-57）写（:77-96）成对改的风险不值得为它付。
- 不清 LRU、不改缓存生命周期，也不做「进详情页永远绕过缓存」——问题在数据没写回，不在缓存太长寿。
- 不动播放器里的投币卡（`activity/player/PlayerActivity.kt:3110-3138`）：那里连 code 都不看，只提示「操作失败」，属于同一族但不在本条范围，要改另开一条。
- 不动三连的长按时长（2s）与震动 / 动画，也不给投币加二次确认。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug` 与 `./gradlew.bat :app:testStandardDebugUnitTest`（新增 `CoinActionErrorTest`，既有 `CoinAmountPolicyTest` 必须仍绿）。
- **L1 设备可观测**（Debug 包，`adb logcat -s debug-投币 debug-三联` 看响应行）：
  - 找一条**已投满**的普通稿件点投币 → 提示「这稿子已经投满币了」，硬币图标变亮，`logcat` 里能看到该次 `debug-投币` 的 34005；
  - 立刻再点 → 提示「投币数量到达上限」，且**没有新的 `debug-投币` 响应行**（证明没再发请求）；
  - 长按 2s 三连 → 提示「三连成功」，三个计数与三个图标当场变化；杀掉详情页进程再进（走 LRU）→ 图标仍是亮的；
  - 关掉网络点投币 → 提示「暂时查不到这稿的投币状态，过一会儿再试」，且不发投币请求；
  - 专栏页点投币 → 能弹出「投 1 枚 / 投 2 枚」两个按钮（改前只会提示到达上限）。
- **L2 人工验收**：手表上确认长按三连的动画 / 震动仍在、三连成功提示不被图标遮挡；「这稿子已经投满币了」这句在小屏上不折行。

#### 回评话术

> 34005 是「这稿已经投满币了」的意思，之前 App 没把已投数量记下来，所以还会弹投币框、点了才被服务端挡回来。现在点投币会先查一次真实状态，投满了就直接提示并把图标点亮；三连也会把点赞 / 投币 / 收藏的结果写回本地，退出再进不会又变灰。专栏那边的投币弹窗也一起修好了。

#### 派单卡 E4

```text
目标：#470 投币报 34005，三连后重进图标仍是灰的
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：LikeCoinFavApi.java:46-63、VideoInfoApi.java:31-49、VideoInfoApi.java:171、CoinAmountPolicy.kt:26-34、VideoInfoFragment.kt:418-456、LikeCoinFavApi.java:19-26、VideoInfoFragment.kt:954-958、TerminalContext.java:301-314、VideoInfoFragment.kt:595-600、ArticleApi.java:95-104
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

## 组 F · 账号 · 登录 · 消息

> 浏览器登录 / 玩具广场登录态 / 私信昵称。本组 3 条：F1 #488、F2 #482、F3 #490。

### F1 · #488 希望加浏览器授权登录（账号密码 / 手机号 / 验证码 / 第三方）

![F1 · #488 图示](assets/f1-488.png)

**反馈原文**（suggestion · hesc `sl8541e_1h10` · sdk 27 · 26.12.0x · 无日志无截图）

> 我希望可以加一个浏览器授权登录或者输入账号密码和手机号登录的功能，包括但不限于验证码和第三方登录，因为部分用户可能没有手机。

开发者已回三条：账号密码与手机号登录「有啊」；浏览器登录「之后会加」；并反问第三方登录具体指什么。

#### 判读

1. **账号密码、手机号 + 验证码早就有了**：登录页就是三个 tab（扫码 / 账号密码 / 短信验证码，`activity/settings/login/LoginActivity.kt:24-27`），dev 的回复属实。本条真正缺的只有「在手表上直接打开官方网页登录」这一种。
2. **「部分用户没有手机」这条真实成立**：扫码要另一台手机扫（`activity/settings/login/QRLoginFragment.kt` 的整条轮询链），短信要手机号（`SMSLoginFragment`），对无手机用户两条路都断；账号密码虽不依赖手机，但很多账号是手机号注册、密码早忘了。所以补的必须是「不依赖手机」的第三条路。
3. **第三方登录只有一条正路**：官方登录页自带微信 / QQ / 微博按钮，放进 WebView 就一并覆盖；做原生 SDK 要在各家开放平台签名校验，而手表上大概率没装客户端，收益接近零 → **不做原生 SDK**（用户口径 `webview_only`）。
4. **代价必须照实说**：`refresh_token` 只有 TV 登录接口（`passport-tv-login`）会下发（`api/AppTokenRefreshApi.java:23` 的类注释即此结论），Web 登录只给 Cookie。所以浏览器登录导入的账号与「粘贴 Cookie」同语义：`pastedOnly`（`util/SpecialLoginParser.kt:52-56`）。好消息是两条刷新链路都已经自动跳过这种账号——`activity/SplashActivity.kt:188-194`（没有 refresh_token 直接 return）、`util/CookieRefreshScheduler.kt:169-175`（`isLoggedIn()` 要求 refresh_token 非空）——不会报错、不会被踢下线，只是 SESSDATA 到期那天要重登一次。

#### 源码定位（现状）

| 位置 | 文件与行号 | 说明 |
| --- | --- | --- |
| 登录页三 tab | `app/src/main/java/com/RobinNotBad/BiliClient/activity/settings/login/LoginActivity.kt:24-27` | `fragmentList` 依次 add 扫码 / 密码 / 短信；`:29` `offscreenPageLimit = fragmentList.size`，加第 4 页自动生效 |
| 分页器 | `app/src/main/java/com/RobinNotBad/BiliClient/adapter/viewpager/ViewPagerFragmentAdapter.kt:23-43` | `FragmentPagerAdapter`，`getItem()` 返回调用方共享的实例；加页只需往 `fragmentList` 里 add |
| 扫码页已有卡片 | `app/src/main/res/layout/fragment_qr_login.xml:78-186` | 切 WEB/TV 模式、切换账号、直接进主页、特殊登录，共 4 张 |
| 密码登录收尾 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/settings/login/PasswordLoginFragment.kt:221-281` | 成功后 `applyCredentials` + `saveCurrentAccount` + `requestSSOs` + 跳 `SplashActivity` |
| 导入收尾（复用点） | `app/src/main/java/com/RobinNotBad/BiliClient/activity/settings/login/SpecialLoginActivity.kt:126-138`、`:190-199` | `SpecialLoginParser.parseAny` → `applySingle()` → 提示 → `SplashActivity` → finish |
| Cookie 文本解析（复用点） | `app/src/main/java/com/RobinNotBad/BiliClient/util/SpecialLoginParser.kt:76-89`、`:257-281` | 非 JSON 输入自动落到 Cookie 解析；只要有 SESSDATA + DedeUserID 就返回 `Result.Success(pastedOnly = true)` |
| WebView 可用性探针 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/settings/login/CaptchaWebViewActivity.kt:101-107` | `WebView(this).destroy()` 真建一次，捕 `Throwable`；不可用就降级 |
| WebView 初始化口径 | 同上 `:143-192` | 运行期 new WebView 塞容器、JS 与 domStorage 开、文件访问三关全关、`MIXED_CONTENT_NEVER_ALLOW`、`LOAD_NO_CACHE`、移动 UA、`CookieManager.setAcceptCookie` |
| 缩放三键 | 同上 `:109-141` | `ZOOM_STEP 25`、50–300、默认 100，靠改 `meta viewport` 的 `initial-scale` |
| 全仓唯一 CookieManager | 同上 `:180` | 目前只有这一处；「读 Web Cookie → 写登录态」是新增能力 |
| 无 refresh_token 不被踢 | `app/src/main/java/com/RobinNotBad/BiliClient/activity/SplashActivity.kt:188-194`、`util/CookieRefreshScheduler.kt:169-175` | 两处都要求 refresh_token 非空，`pastedOnly` 账号自然跳过刷新 |
| 清单声明写法 | `app/src/main/AndroidManifest.xml:451-455` | 新 Activity 照此：`exported="false"` + `screenOrientation="locked"` + label（登录页本身在 `:832-835`） |

#### 改法（6 步）

1. **新布局 `fragment_browser_login.xml`**：与其它三页同构的 `RotaryScrollView` + 说明文字 + 一张卡片 `@+id/openBrowser`「打开官方登录页」。说明照实写两句：一是本方式在手表上用网页登录，支持账号密码与页面里的第三方按钮；二是这种方式拿不到续期凭证，到期要重新登录一次。
2. **新 Fragment `BrowserLoginFragment.kt`**：`newInstance(from_setup)`、`onCreateView` 里 inflate、点击卡片 → `Intent(requireContext(), BrowserLoginActivity::class.java)` 并带上 `from_setup`（照 `QRLoginFragment.kt:148-155` 的写法）。
3. **接进第 4 页**：`LoginActivity.kt:24-27` 的 `fragmentList` 末尾 `add(BrowserLoginFragment.newInstance(from_setup))`。分页器与 `offscreenPageLimit`（`:29-30`）都不用动。
4. **新 Activity `BrowserLoginActivity.kt`**（放 `activity/settings/login/`）：整页 WebView，返回键回登录页。要点：
   - 构造前先 `isWebViewAvailable()`（照 `CaptchaWebViewActivity.kt:101-107`）；不可用 → 提示「本机 WebView 不可用，请用扫码或特殊登录」+ finish。
   - 打开前先 `CookieManager.getInstance().removeAllCookies { }` + `flush()`：CookieManager 是全局持久库，上一次的登录态会残留，不清就会「一打开就自动登录成功」，用户根本看不到自己在登谁的号。
   - `loadUrl("https://passport.bilibili.com/login")`（实测 200、页面自带 `width=device-width` 的移动 viewport，可直接给 WebView）。
   - `WebViewClient.onPageFinished` 里读 `CookieManager.getInstance().getCookie("https://www.bilibili.com")`；含 `SESSDATA` 且 `DedeUserID` 非空才算成功（与 `SpecialLoginParser.kt:262-273` 同一判据）。
   - 成功后 `SpecialLoginParser.parse(cookieString)` → `Result.Success` → `AccountManager.applyCredentials(mid, name, cookies, refreshToken = "", accessKey = null, avatar)`（`util/AccountManager.java:322-325` 的便捷重载，csrf 从 Cookie 取；`:309` 顺带把账号快照写进列表）→ 提示「已登录；本方式无续期凭证，到期需重新登录」→ `startActivity(SplashActivity)` + `finish()`（照 `SpecialLoginActivity.kt:130-138`）。
   - 收尾再清一次 WebView Cookie（`removeAllCookies` + `flush`），别把登录态留在 WebView 库里；`onDestroy` 里 `destroy()` WebView。
   - 缩放三键照 `CaptchaWebViewActivity.kt:109-141` 复用（同步改 `meta viewport`）：手表屏小，passport 页不给缩放基本点不准输入框。
   - 不调 `LoginApi.requestSSOs()`：那是 App/TV 登录后的 SSO 广播（`api/LoginApi.java:98-116`），本路径与「特殊登录」一致，不做。
5. **清单**：`AndroidManifest.xml` 里照 `:451-455` 加一条 `BrowserLoginActivity`，`exported="false"` + `screenOrientation="locked"` + 新 label 字符串。
6. **strings**：`browser_login_page_name` / `browser_login_desc` / `browser_login_open` / `browser_login_success` / `browser_login_unavailable` 五条，正文含「到期需重登」提示；布局里不写字面量。

#### 为什么是「第 4 页 + 独立 Activity」，而不是把 WebView 直接放进第 4 页

- ViewPager 的左右滑动就是切页手势，WebView 里的横向滚动会和切页互相抢；账号密码页里一划就跑到别的 tab 是这类页面的老毛病。
- 登录成功后要整页结束（跳启动页）；WebView 留在常驻的 tab 里既难回收，还要处理「返回后仍停在已登录的网页」。
- 仓库已有同构先例：`CaptchaWebViewActivity` 就是「独立 Activity + 运行期建 WebView + 探针降级」，照它写风险最低。

#### 不做什么

- **不做原生微信 / QQ / 微博 SDK 接入**（`q488_third = webview_only`）：第三方按钮已经在官方网页里，做 SDK 要各家开放平台签名，手表端收益接近零。
- **不加顶部 tab 条**：现有页面就是圆点指示器，四页即四个点，不改导航形态。
- **不为「能续期」去调 TV 登录接口换 token 或伪造 `refresh_token`**：那等于绕过用户授权路径，也让 `pastedOnly` 语义失真。
- **不改扫码 / 密码 / 短信三条既有链路**（含 `PasswordLoginFragment` 的验证码与风控分支）。
- **不在 WebView 里注入 `JavascriptInterface`**：浏览器登录只需读 Cookie，注入 JS 桥是纯增面（`CaptchaWebViewActivity.kt:187` 那处注入只为取 gt/challenge）。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug`（新增 Fragment / Activity / 布局 / 字符串，两个 flavor 都编）。
- **L1 设备可观测**：手表上登录取证——`adb logcat -s browserlogin` 看 `pageFinished url=...` 与 `cookie SESSDATA=present`；登录完成后 `adb shell run-as <pkg> cat shared_prefs/*.xml` 里 `cookies` 含 `SESSDATA=` 且 `refresh_token` 为空。
- **L2 人工验收**：①用账号密码在网页里登一次，能直接进首页；②先登出再进「浏览器登录」，不会一打开就自动登录（说明清 Cookie 生效）；③设置里能看到这个账号、切换账号不丢；④返回键能从网页回到登录页，`adb logcat` 无 WebView 崩溃。

#### 回评话术

> 账号密码和手机号（短信验证码）登录一直都在，登录页三个 tab 就是扫码 / 账号密码 / 短信。这次补的是「浏览器登录」：登录页第 4 页，点开是官方网页，账号密码直接输，页面里的微信 / QQ 按钮也能点（我们不做原生 SDK，手表上多半没装客户端）。
> 有一个取舍先说清：网页登录只能拿到 Cookie，拿不到续期凭证（那个只有 TV 登录接口会发），所以这个号到期后要重新登一次。我们不会因为它到期就清你的登录态，到点只提醒你重登。

#### 派单卡 F1

```text
目标：#488 希望加浏览器授权登录（账号密码 / 手机号 / 验证码 / 第三方）
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：LoginActivity.kt:24-27、QRLoginFragment.kt、AppTokenRefreshApi.java:23、SpecialLoginParser.kt:52-56、SplashActivity.kt:188-194、CookieRefreshScheduler.kt:169-175、ViewPagerFragmentAdapter.kt:23-43、fragment_qr_login.xml:78-186、PasswordLoginFragment.kt:221-281、SpecialLoginActivity.kt:126-138
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### F2 · #482 玩具广场里的玩具大部分打开提示要登录使用

- 反馈：Xiaomi `Archytas`，sdk 28，26.12.07（`version_code=26120701`），品类 bug，正文
  「玩具广场里的玩具大部分打开提示要登录使用」，无日志、无截图、无对话。
- 关键事实：这条上报的 **mid 是 0**（同批其它反馈都是遮罩后的真实 mid），即提交时**没有登录态**。
- 定案（2026-12-08 验收通过）：
  - 落点 = **两件都做**：① 链接入口补日志；② 补「Cookie → WebView」的公开桥。
  - 用户可见行为 = **照旧打开 H5**，由 B 站页面自己提示要登录；公开侧**不插**「请先登录」这类拦截提示。
  - 广场页内部的登录空态属私有实现，公开文档只记一句「交私有仓库排期」。

![F2 · #482 图示](assets/f2-482.png)

#### 判读

1. **玩具广场与玩具详情是私有实现**。公开侧只有门面 `util/OptionalFeatures.kt:223-240`
   （`openToyFromUrl` 反射转发，私有注入不在场时返回 false 让调用方退回浏览器）。所以那条
   「打开后提示要登录」的页面本身不在公开仓库里，能改的只有入口与公共工具。
2. **未登录时站点提示属正常**。反馈 `mid=0`，而玩具是登录后才可玩的互动内容，B 站 H5 报
   「要登录使用」本身没错。用户真正的痛点是没有被引导（不知道去哪登录、也不知道这是限制）。
   按本轮验收口径：**不加我方提示**，照旧打开 H5，只在日志里留痕，供下一批反馈判断是
   「正常限制」还是「真 bug」。
3. **「已登录也被要求登录」有确定的机制：两套 Cookie 存储**。App 的请求全走 OkHttp，Cookie 是
   `util/NetWorkUtil.java:1053-1054` 往全局请求头塞的（值来自 `getCachedCookies()`，`:143`）；
   而 WebView 用的是系统 `CookieManager`，**两者互不相通**。公开侧至今没有任何 WebView Cookie
   工具（全工程唯一的 WebView 是登录验证码页 `activity/settings/login/CaptchaWebViewActivity.kt`），
   所以私有侧的玩具 WebView 若不自己灌 Cookie，即使 App 已登录，H5 也一律按未登录处理——
   这条反馈说「大部分玩具」都这样，符合这个成因。

#### 源码定位

| 事实 | 位置 |
| --- | --- |
| 玩具唯一的公开门面（反射转发，私有不在场返回 false） | `util/OptionalFeatures.kt:223-240` |
| 深链落到玩具 | `util/DeepLinkDispatcher.kt:82`、`util/DeepLinkRoute.kt:218-230` |
| App 侧 Cookie 的唯一来源（OkHttp 请求头） | `util/NetWorkUtil.java:1048-1074`（`:1053-1054` 是 `Cookie`） |
| Cookie 缓存读取 | `util/NetWorkUtil.java:143-165` |
| 登录态判据（全项目通用写法） | `util/SharedPreferencesUtil.java:115`（`mid`），判据 `getLong(mid, 0) != 0L` |
| 同一判据的先例 | `adapter/video/VideoCardMenu.kt:160-165`、`activity/video/BangumiActivity.kt:497-503`、`activity/user/subscription/SubscriptionListActivity.kt:40` |
| 从 Cookie 串取单值 | `util/NetWorkUtil.java:834`（`getInfoFromCookie`） |
| 公开侧唯一的 WebView（登录验证码） | `activity/settings/login/CaptchaWebViewActivity.kt` |
| 纯函数 + 单测的既有范式（照抄结构） | `player/PlayerDisplayModePolicy.kt` 与 `app/src/test/java/com/RobinNotBad/BiliClient/player/PlayerDisplayModePolicyTest.kt` |

#### 改法

1. **纯函数 `util/WebCookiePolicy.kt`**（新增，JVM 可测，不碰 Android 类型）：
   - `sanitize(cookieHeader: String?): String`：按半角分号加空格切段、丢掉空段与含换行的垃圾段，
     只保留 `name=value` 形态，条数设上限（例如 64）——Cookie 串来自存档，不能原样塞进 WebView。
   - `cookieDomainsFor(host: String?): List<String>`：`bilibili.com` 及其子域 → `["bilibili.com", ".bilibili.com"]`；
     `bilitoy.com` 及其子域 → 同形两条；其它 host → 空列表（域白名单口径与 `util/DeepLinkPolicy.kt:33`、`:39` 一致）。
   - `shouldInject(cookieHeader: String?, host: String?): Boolean` = 清洗后非空且域命中。
2. **实作 `util/WebCookieBridge.kt`**（新增）：`apply(cookies, url, sink, sdkInt)`，其中
   `sink: (cookieUrl: String, cookie: String) -> Unit` 由调用方传 `CookieManager.setCookie` 的适配，
   这样核心逻辑仍能在 JVM 单测里跑；Android 侧再包一个 `applyTo(webView: WebView, url: String)` 便利方法
   （`setAcceptCookie(true)`；`flush()` 是 **API 21 才有的**，4.4 上必须判 `sdkInt >= 21` 再调）。
   注释里写清调用时机：**WebView 加载 URL 之前**。
3. **入口日志**：`util/OptionalFeatures.kt:234-240` 的 `openToyFromUrl` 加一行 `Logu.d("toy", …)`：
   `mid` 是否为 0、URL 的 host、私有注入是否在场、最终返回值。**不写 Cookie 内容**
   （凭证不进日志，口径见 `docs/agents/security.md`）。
4. **私有侧接入点（只记一句，不展开实现）**：玩具 WebView 加载前调 `WebCookieBridge.applyTo`；
   广场页未登录的空态/引导由私有仓库排期。

#### 不做什么

- **不在入口拦截、不加「请先登录」提示**（本轮验收口径：照旧打开 H5，由站点提示）。
- 不在公开仓库里实现玩具页面或描述其内部实现（私有边界见 `AGENTS.md` 的「私有功能仓库」一节）。
- 不把 Cookie / SESSDATA 写进日志或任何提示文案。
- 不动 `CaptchaWebViewActivity` 的 Cookie 行为（验证码链路没有反馈指向它，另案）。
- 不为此引入第三方 Cookie 库：`CookieManager` 是系统 API，够用。

#### 验证

- L0：`./gradlew.bat :app:testStandardDebugUnitTest`（`WebCookiePolicyTest`：域命中/不命中、
  清洗含换行与空段、超长截断、`shouldInject` 真值表）+ `./gradlew.bat :app:assembleDebug`。
- L1（Debug 包 + `adb`）：未登录点玩具链接 → 行为与改动前完全一致（仍打开 H5 并显示站点提示），
  logcat 有新的 `toy` 行且 `mid=0`；登录后再点 → 日志 `mid!=0`。
  **Cookie 真正灌进 WebView 的效果只能等私有侧接上后验**，本轮记为「未验证（L1/L2，依赖私有侧接入）」。
- L2（人工，交用户/维护者）：私有侧接上 `WebCookieBridge` 后，在已登录的手表上打开玩具广场与
  单个玩具，不再出现「要登录使用」；未登录时仍由站点提示。

#### 回评话术

> 玩具是登录后才可玩的互动内容，未登录时 B 站会提示要登录——这是站点的正常限制，不会改。
> 但「明明登录了还要我登录」是另一个原因：App 的登录 Cookie 只存在自己的网络层，网页端 WebView
> 用的是系统的另一套存储，两边不通就会判成未登录。这次补了把登录 Cookie 同步进 WebView 的公共组件，
> 玩具页面接上后就不会再误判；打开玩具时也留了一条日志，方便下次判断到底是没登录还是真出问题。

#### 派单卡 F2

```text
目标：#482 玩具广场里的玩具大部分打开提示要登录使用
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：OptionalFeatures.kt:223-240、NetWorkUtil.java:1053-1054、CaptchaWebViewActivity.kt、DeepLinkDispatcher.kt:82、DeepLinkRoute.kt:218-230、NetWorkUtil.java:1048-1074、NetWorkUtil.java:143-165、SharedPreferencesUtil.java:115、VideoCardMenu.kt:160-165、BangumiActivity.kt:497-503
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

### F3 · #490 私信页面名字凭空消失

![F3 · #490 图示](assets/f3-490.png)

**反馈原文**（bug · HUAWEI `Simba-AL00` · sdk 27 · `version_code 26120701` · 无日志 · 两张 320×320 截图）

> 私信页面名字凭空消失了？！

维护者已回一条（ann 949）：

> 这个是太大了，导致名字全部被隐藏，我会加入跑马灯形式的显示名字方法来解决这个问题

#### 判读

1. **「太大了」其实是「时间把名字挤成 0 宽」**，不是字号把字画没了。会话列表那一行里名字写的是 `0dp` + `weight=1`（`res/layout/cell_private_session.xml:51-60`），右侧时间 `sessionTime` 是 `wrap_content`（`:62-70`）。LinearLayout 先量非权重子项，时间占满后名字那一列分到 0px，整列不可见——和维护者说的「名字全部被隐藏」对得上，也不是数据缺失（同页其它会话有名字）。
2. **为什么偏偏这位用户遇上**：跨年时间格式是 `yyyy-MM-dd HH:mm`（`util/TimeUtil.kt:122`），16 个字；10sp 在 2.0 密度下约 190px；圆屏还要留边 `paddingH = 屏宽 × 0.18`（`activity/base/BaseActivity.kt:446-448`），300px 宽的卡片里文本列只剩 81px。时间越长、屏越小、字号越大，越容易归零。
3. **聊天页是另一个坑**：气泡上方的昵称行是 `wrap_content`（`res/layout/cell_private_msg.xml:10-37`），不会变 0 宽，但大字号下整行顶出屏幕、头尾被裁。用户的两张截图正好是这两处，所以两处都改（口径 `both`）。
4. **光加跑马灯不够**：`TextView` 的 MARQUEE 要有可滚动的宽度才会动，0 宽什么也滚不出来。所以顺序是「先让名字拿到宽度，再谈滚动」——列表里把时间挪出名字那一行，聊天页让名字抢满剩余宽度。
5. **项目里已经有跑马灯基础设施**，不新写控件：`ui/widget/MarqueeTextView.kt:22-35` 的 `setMarquee()` 读全局键 `marquee_enable`（`util/SettingsKeys.kt:79`，设置行在 `activity/settings/AppearanceTree.kt:287-289`，默认开）；评论区昵称就是这套用法（`adapter/ReplyAdapter.kt:299-305`）。

#### 源码定位

| 位置 | 现状 | 本条怎么动 |
| --- | --- | --- |
| `app/src/main/res/layout/cell_private_session.xml:45-72` | 名字行：`userName` `0dp`/`weight=1`，`sessionTime` `wrap_content` | 整行换成满宽 `MarqueeTextView`（`@id/userName`） |
| `app/src/main/res/layout/cell_private_session.xml:62-70` | `sessionTime`：10sp、alpha .6、默认 GONE | 挪到下面预览行，插在 `userDesc` 与 `unreadBadge` 之间 |
| `app/src/main/res/layout/cell_private_session.xml:78-111` | 预览行：`userDesc` `0dp`/`weight=1` + 未读角标 | 变成「预览 + 时间 + 角标」三件，预览继续 `weight=1` 让位 |
| `app/src/main/java/com/RobinNotBad/BiliClient/adapter/message/PrivateMsgSessionsAdapter.kt:153` | `holder.nameText.text = displayName` | 紧跟一句按开关设跑马灯 |
| 同上 `:448-461` | `PrivateMsgSessionsHolder.nameText: TextView` | 类型换成 `MarqueeTextView`，id 与字段名不变 |
| `app/src/main/res/layout/cell_private_msg.xml:10-37` | 昵称行 `wrap_content`，`msg_name` `wrap_content` + `maxLines=1` | 行改 `match_parent`，`msg_name` 换 `MarqueeTextView` + `0dp`/`weight=1` |
| `app/src/main/java/com/RobinNotBad/BiliClient/adapter/message/PrivateMsgAdapter.kt:92`、`:97-108` | 设名字；按发送方设 `root.gravity` | 同一处按开关设跑马灯；名字 `gravity` 跟发送方走 |
| `app/src/main/java/com/RobinNotBad/BiliClient/ui/widget/MarqueeTextView.kt:22-35` | `setMarquee()` 只认全局开关 | 新增 `setMarqueeEnabled(enabled: Boolean)`：false 走 END 省略号 |
| `app/src/main/java/com/RobinNotBad/BiliClient/util/SharedPreferencesUtil.java:76` | `PRIVATE_MSG_UNREAD_BADGE_ENABLE` 等私信键都在这 | 新增 `PRIVATE_MSG_NAME_MARQUEE = "private_msg_name_marquee"` |
| `app/src/main/java/com/RobinNotBad/BiliClient/activity/settings/SettingGroupActivity.kt:1123` | 「私信未读标记」开关 | 紧跟其后加一行「私信名字跑马灯」，默认开 |
| `app/src/main/res/values/strings.xml:263` | `desc_private_msg_unread_badge_enable` 一带 | 补 `setting_private_msg_name_marquee` / `desc_private_msg_name_marquee` 两条 |

#### 改法（5 步）

1. **列表布局改成两行**（`cell_private_session.xml`）：第一行只放名字，满宽、`MarqueeTextView`、14sp bold、`maxLines=1`；原本的时间移下去。

```xml
<com.RobinNotBad.BiliClient.ui.widget.MarqueeTextView
    android:id="@+id/userName"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:textColor="?android:attr/textColorPrimary"
    android:textSize="14sp"
    android:textStyle="bold" />
```

   预览行（`:78-111`）里 `userDesc` 保持 `0dp`/`weight=1`，时间与角标都 `wrap_content`，时间沿用原来的 10sp + alpha 0.6 + 默认 `GONE`，只在有值时显示：

```xml
<TextView
    android:id="@+id/sessionTime"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_marginStart="4dp"
    android:textSize="10sp"
    android:alpha="0.6"
    android:maxLines="1"
    android:visibility="gone" />
```

2. **聊天页昵称行**（`cell_private_msg.xml:10-37`）：外层行改 `match_parent`，`msg_name` 换成 `MarqueeTextView` 并 `0dp` + `weight=1`，`msg_time` 保持 `wrap_content`。这样名字永远拿得到剩余宽度，时间再长也只会挤到自己。
3. **给控件加一个「关掉就跑省略号」的入口**（`MarqueeTextView.kt`）：现在的 `setMarquee()` 只认全局键，没法被调用方单独关掉。加一条：

```kotlin
fun setMarqueeEnabled(enabled: Boolean) {
    if (!enabled) {
        isSelected = false
        ellipsize = TextUtils.TruncateAt.END
        return
    }
    setMarquee()
}
```

4. **两个适配器接线**：列表里跟着 `displayName` 设置，聊天页跟着发送方对齐方式设置。开关值一律现读（不缓存），这样设置页改完返回列表即生效。

```kotlin
// PrivateMsgSessionsAdapter :153 之后
(holder.nameText as? MarqueeTextView)?.setMarqueeEnabled(
    SharedPreferencesUtil.getBoolean(SharedPreferencesUtil.PRIVATE_MSG_NAME_MARQUEE, true)
)
```

```kotlin
// PrivateMsgAdapter :97-108 之内，与 gravity 同一处
holder.nameTv.gravity = if (self) (Gravity.END or Gravity.CENTER_VERTICAL)
                        else (Gravity.START or Gravity.CENTER_VERTICAL)
(holder.nameTv as? MarqueeTextView)?.setMarqueeEnabled(
    SharedPreferencesUtil.getBoolean(SharedPreferencesUtil.PRIVATE_MSG_NAME_MARQUEE, true)
)
```

   注意：`gravity` 两个方向都要给，只写 `END` 会让名字垂直方向按默认的顶部对齐，和大字号行高对不齐。

5. **开关与文案**：`SharedPreferencesUtil.java:76` 一带加 `PRIVATE_MSG_NAME_MARQUEE`；`SettingGroupActivity.kt:1123` 之后加一行 `switch("私信名字跑马灯", getString(R.string.desc_private_msg_name_marquee), SharedPreferencesUtil.PRIVATE_MSG_NAME_MARQUEE, true)`；`strings.xml:263` 附近补两条，说明写清「关掉则名字过长时显示省略号，仍受「文字跑马灯」总开关约束」。

#### 为什么是「把时间挪走」，而不是别的改法

- **不改时间格式、不缩成「昨天」**：那是替用户做取舍，用户没抱怨信息多；而且缩了也只是把 81px 变成 60px，字号再大一档照样归零。
- **不给名字设固定宽度**（例如 `120dp`）：圆屏/方屏/不同密度下都要重算，而且名字短了会留白、长了照样截断。
- **不让名字与时间共用一行靠 `minWidth` 硬撑**：两个 `wrap_content` 抢空间，最终由测量顺序决定，回归脆弱。
- **跑马灯方向**：只在「放不下」时才滚（`setSingleLine` + `MARQUEE` 自动如此），名字放得下就静止不动，不引入持续动画耗电。

#### 不做什么

- **不动未读角标的做法**：是否独立成列是 #397 的结论（`bindUnreadBadge`），本条只是把时间插到它前面。
- **不把「[置顶]」「[免打扰]」标记挪出名字**：它们现在拼在 `displayName` 里（`:142-150`），滚起来一起走；单独成标签要重排名次，属于另一条需求。
- **不改聊天页气泡本身的布局与对齐逻辑**（`msg.uid == selfUid` 的左右分栏照旧）。
- **不新写跑马灯控件、不改全局 `marquee_enable` 的语义**：新开关是分闸，总闸关掉时它一律不滚。
- **不加「名字最多显示 N 字」这类设置**：会与跑马灯语义冲突。

#### 验证

- **L0 静态**：`./gradlew.bat :app:assembleDebug`（改两处布局 + 一个控件 + 两个适配器 + 设置行，两个 flavor 都编）；私信模块无单测，布局正确性靠编译与 L1。
- **L1 设备可观测**：Debug 包进「私信」页，`adb shell uiautomator dump` 取 `userName` 的 bounds——稳态宽度应 > 0（现状在圆屏 + 大字号 + 跨年时间下是 0 或个位数）；拨开关后 `adb logcat -s pm_name` 看 `marquee=true/false`，同时 dump 里 `userName` 的 `selected` 属性应随开关变化。
- **L2 人工验收**：① 会话列表名字完整可读，长名字自动横向滚动；② 第二行「预览 + 时间 + 未读角标」三件不重叠、不挤出卡片；③ 聊天页双方名字都不顶出屏幕，自己的名字靠右；④ 关掉「私信名字跑马灯」名字回到省略号；⑤ 再关掉全局「文字跑马灯」，私信两处仍是省略号。

#### 回评话术

> 找到原因了：私信列表那一行里，右边的时间是「有多宽占多宽」，名字只能捡剩下的。屏幕小、字号大、时间又长（跨年时显示成 `2026-12-07 21:33`）的时候，名字就被挤成 0 宽，看着就是凭空消失了。
> 改法是名字单独占一行、时间挪到第二行右侧，名字太长就走跑马灯横向滚动；聊天页的昵称也一起改了。跑马灯可以在「设置 → 功能开关 → 私信名字跑马灯」单独关掉，关掉就显示省略号。

#### 派单卡 F3

```text
目标：#490 私信页面名字凭空消失
状态：已定案，可直接开工（已定案 · 2026-12-08 验收通过）
要碰的文件：cell_private_session.xml:51-60、TimeUtil.kt:122、BaseActivity.kt:446-448、cell_private_msg.xml:10-37、MarqueeTextView.kt:22-35、SettingsKeys.kt:79、AppearanceTree.kt:287-289、ReplyAdapter.kt:299-305、cell_private_session.xml:45-72、cell_private_session.xml:62-70
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

## 组 G · 手势与缩放

> 双击缩放 / 单点触控设备。本组 1 条：G1 #479。

### G1 · #479 有的时候缩放会卡住，有的时候缩放不了，明明缩放功能是开着的

- 反馈：#479，OPPO（`OWW261`，sdk 30），26.11.30，品类 bug。维护者已回「先更新下版本试试呢」。
- 附带的日志里**没有任何缩放记录**：只有表冠在 `RotaryNestedScrollView` 上的兼容兜底滚动，以及一行
  `dialog>screen=466x466`。也就是说这条不能靠日志复现，只能从手势链路里找结构性问题。
- 同症状历史：#102（26.11.06）「视频缩放用不了了，不知道触发原因」、#128（26.11.07）「有的时候视频播放时
  缩放视频会失效，更换显示方式也是失效，有时却可以」、#232「双击放大后，有概率无法…」。现有的
  `PlayerZoomDiagnostics` / `PlayerZoomLastSnapshot` 就是为 #128 / #102 加的现场取证工具
  （`activity/player/PlayerZoomDiagnostics.kt`），但它们只在「互动视频调试」打开时才收集。
- 定案（2026-12-07 用户选择）：**三处硬伤一起修**——双击语义打架按「延迟判定」化解（用户明确否掉了
  「直接关掉双击后拖动缩放」，因为单点触控设备只能靠它放大）；到边界只给震动、不弹提示，且这个震动
  反馈**可以关**；起手门槛从绝对像素改成相对值。

![G1 · #479 图示](assets/g1-479.png)

#### 判读

「明明功能是开着的」这句把嫌疑范围锁在开关之外：`SettingsKeys.PLAYER_SCALE` 默认 true，
开关关着时手势层根本不建 detector（`PlayerActivity.kt:2243`），而那时捏合会弹一次
`player_scale_off_hint`（`:6296-6300`）——用户没提到提示，说明 detector 是建起来了的。
所以「缩放不了」是**手势没被认出来**，或者**认出来了但比例没变**。前者对应门槛与投喂路径，
后者对应上下限夹取。这三条正好是三条独立的结构性问题，不是同一个 bug 的三种表现。

#### 源码定位

| 事实 | 位置 |
| --- | --- |
| 缩放开关（默认 true，关掉就不建手势层） | `activity/player/PlayerActivity.kt:2243`、`util/SettingsKeys.kt:384`（`PLAYER_SCALE`）、设置项 `player/PlayerSettingsGroups.kt:322` |
| 手势层构造（监听器 + 检测器） | `activity/player/PlayerActivity.kt:2246-2251` |
| 投喂路径 1：`layout_control` 的 OnTouchListener | `activity/player/PlayerActivity.kt:2255-2278`（`:2275` `scaleGestureDetector!!.onTouchEvent(event)`） |
| 投喂路径 2：Activity 层兜底补喂 | `activity/player/PlayerActivity.kt:6285-6303`（来历见 `:6278-6284` 注释：#184「起手落在按钮上整串手势被吃掉」） |
| 两条投喂路径的去重标志 | `activity/player/PlayerActivity.kt:838`、`:2274`、`:6286`、`:6294`（`scaleFedByControlListener`） |
| 缩放比例夹取 1~5，NaN 回落 1 | `activity/player/PlayerGesturePolicies.kt:53-54`（`clampScale`）、`:21` `MIN_SCALE`、`:24` `MAX_SCALE`；NaN 的来历见 `:48-51`（26.11.30 崩溃 #437/#438） |
| 夹取后照旧赋值（到边界毫无反馈） | `activity/player/ViewScaleGestureListener.kt:52-58` |
| 起手门槛：绝对像素 `scaledTouchSlop × 2` | `activity/player/ScaleGestureDetector.kt:64`（`mSpanSlop`）、`:65`（`mMinSpan = 0`）、`:168-169`（`abs(span - mInitialSpan) > mSpanSlop` 才 `onScaleBegin`） |
| 「双击后拖动缩放」无条件开启 | `activity/player/ScaleGestureDetector.kt:68-71`（targetSdk > 18 就 `setQuickScaleEnabled(true)`）、实现 `:204-217`（`GestureDetector.onDoubleTap` 只记录锚点，不拦事件） |
| 双击判据之一：双击快进手势 | `activity/player/PlayerActivity.kt:2204-2241`，中间区 `:2232-2234` 落到 `handleDoubleTapAction()` |
| 双击判据之二：`clickUI()` 用 300ms 时间戳自己判双击 | `activity/player/PlayerActivity.kt:2436-2449` |
| 双击动作本体 | `activity/player/PlayerActivity.kt:2451-2475`（`PlayerDoubleTapPolicy.resolve`：复原缩放 / 暂停续播 / 忽略） |
| 点按放大的入口（26.11.29 为 #293 新增） | `activity/player/PlayerGesturePolicies.kt:32`（`BUTTON_SCALE = 2f`）、`:40`（`toggleTarget`）、`PlayerActivity.kt:5853`、按钮键 `PlayerButtons.ZOOM`（`:2194`） |
| 震动能力现状 | 全工程**没有任何 `Vibrator` 调用**；权限已在 `app/src/main/AndroidManifest.xml:20`（`android.permission.VIBRATE`）声明 |

#### 改法

##### A. 双击延迟判定（化解「双击暂停」与「双击后拖动缩放」抢同一个手势）

现在的双击有**两套判定**（手势检测器与 `clickUI()` 的 300ms 时间戳）和三处入口，而锚定缩放模式
在第二个 `ACTION_DOWN` 就已经准备好接管。用户按下第二次手指的瞬间暂停已经发生，随后手指一拖，
画面又跟着缩——观感就是「卡了一下，然后乱动」。

1. 新增「待定双击」：`PlayerActivity` 里加 `private var pendingDoubleTap: Runnable? = null`，
   以及 `private fun scheduleDoubleTapAction()`：先 `cancelPendingDoubleTap()`，再
   `mainHandler.postDelayed(runnable, ViewConfiguration.getDoubleTapTimeout())`（约 300ms）。
2. `handleDoubleTapAction()`（`:2451`）保持原样，但**只由这个 runnable 调用**。双击快进的三个分区
   （`:2221-2235`）也一并挪进 runnable：分区判定在延迟里按当次 `event.x` 算完结果，
   拖动起来就整段取消——顺带修掉「双击快进和缩放同时生效」。
3. 取消时机统一为一处：`private fun cancelPendingDoubleTap()`。调用点在**两条投喂路径**上：
   `layout_control` 监听器里 `gesture_scaling` 变 true 时（`:2276-2278` 旁），以及
   `dispatchTouchEvent` 兜底块里（`:6292-6300`，覆盖「起手落在按钮上」的情形）。
   判据只读 `scaleGestureListener!!.scaling`，不新增第二套标志。
4. `clickUI()`（`:2436-2449`）不再自己比时间戳：双击时调 `scheduleDoubleTapAction()`，
   其余行为（收放控制栏）不变。这样「双击」在全工程只有一条判定链路。

代价：双击暂停 / 快进会晚约 300ms 生效。这是这个改法唯一的手感损失，写进回评话术里明说。

##### B. 到边界给一次震动（可关）

`clampScale` 到 1 倍或 5 倍后继续捏，比例不再变化、也没有任何反馈，用户只能理解成「卡住」。

1. 纯函数 `PlayerZoomPolicy.boundaryHint(oldScale: Float, attemptedScale: Float): Boundary`
   （枚举 `NONE` / `MIN` / `MAX`）：`attempted < MIN_SCALE` 且 `old <= MIN_SCALE + SCALE_EPSILON`
   → `MIN`；`attempted > MAX_SCALE` 且 `old >= MAX_SCALE - SCALE_EPSILON` → `MAX`；其余 `NONE`。
   放在 `activity/player/PlayerGesturePolicies.kt` 的 `object PlayerZoomPolicy` 里，配单测。
2. `ViewScaleGestureListener` 构造参数增加 `onBoundary: (PlayerZoomPolicy.Boundary) -> Unit = {}`，
   在 `onScale`（`:52-58`）里先算 `raw = currentScale * scaleFactor`，再夹取；`boundaryHint` 命中时
   回调，**400ms 节流**（一个字段记上次时间，避免连续捏合抖成一片震动）。
3. 新设置键 `SettingsKeys.PLAYER_ZOOM_BOUNDARY_HINT = "player_zoom_boundary_hint"`，默认 **true**，
   加进 `player/PlayerSettingsGroups.kt` 的 `scale` 组（紧挨 `:322` 的 `PLAYER_SCALE`），
   用户可在「设置 → 播放器 → 视频可缩放」下面把震动关掉。文案新增两条（开关标题 + 说明）。
4. 震动落地：新增 `util/Haptics.kt` 薄封装（工程里至今没有任何 `Vibrator` 调用，权限已在清单里）：
   API 26+ 走 `VibrationEffect.createOneShot(30, DEFAULT_AMPLITUDE)`，更老走
   `@Suppress("DEPRECATION") vibrate(30)`；`hasVibrator()` 为 false 时静默返回——
   没有马达的设备不能因此多一条异常。
5. 锁定期与听视频模式不震动：`onScale` 里 `view.visibility == GONE` 与 `!allowed()` 已经提前 return，
   边界回调挂在它们之后。

##### C. 起手门槛从绝对像素改成相对值

`ScaleGestureDetector.kt:64` 的 `mSpanSlop` 是 `scaledTouchSlop × 2`（典型手表上 30~50px 量级），
`:168-169` 要求两指跨度相对按下瞬间变化**超过这个绝对像素**才开始缩放。466px 见方的屏上两指最多也
就张开 300px 左右，门槛相对地高——这正是「有时候捏合完全没反应」的结构性来源。

1. 纯函数 `PlayerZoomPolicy.startThreshold(initialSpan: Float, touchSlop: Int): Float =
   max(touchSlop.toFloat(), initialSpan * 0.06f)`，配三组单测（初始跨度 80 / 200 / 300px）。
2. `ScaleGestureDetector.kt:168-169` 的判据改成
   `abs(span - mInitialSpan) > startThreshold(mInitialSpan, mSpanSlop / 2)`，其余逻辑不动。
3. 锚定模式（双击后拖动，单指）仍用 `mSpanSlop` 作 `minSpan`（`:167`）：那条路径是单指竖向位移，
   门槛语义不同，不跟着改。

#### 不做什么

- 不关掉「双击后拖动缩放」：单点触控设备只能靠它放大，用户明确否掉了这个选项。
- 不改 1~5 的上下限，也不动 NaN 兜底（26.11.30 崩溃 #437/#438 刚修）。
- 不再重做「起手落在按钮上」的投喂：`dispatchTouchEvent` 兜底（`:6285-6303`，修于 #184）已经覆盖。
- 不动 `PlayerZoomDiagnostics` / `PlayerZoomLastSnapshot` 的诊断口径，只在验证里要求用户开着
  「互动视频调试」复现并回传那段文本。
- 不动短视频页（`ShortVideoPlayerActivity.kt:864-898`）与图片查看器（`ui/widget/BigImageView.kt:210-224`）
  的缩放——那是另外两条链路，本条只覆盖播放器。

#### 验证

- L0：`./gradlew.bat :app:testStandardDebugUnitTest`（`PlayerZoomPolicy` 新增 `boundaryHint` /
  `startThreshold` 用例）+ `./gradlew.bat :app:assembleDebug`。
- L1：Debug 包，打开「互动视频调试」，在播放页做三件事——① 捏合到最大继续外推，看 logcat 里有边界命中
  一行（模拟器没有马达，只看日志与节流是否正确）；② 双击后立刻拖动，确认暂停**没有**发生，
  且 `dispatchTouchEvent` 兜底路径下（起手落在底部按钮上）同样不暂停；③ 从两指距离很近处开始捏，
  确认 `onScaleBegin` 出现（改前需要张开很大一段才出现）。
- L2（人工）：OPPO / 华为真机上连续捏合十次都能生效；双击暂停手感能接受那 300ms 延迟；
  震动开关关掉后完全安静。

#### 回评话术

> 缩放这条修了三处：一是双击现在会先等你手指抬不抬 —— 你双击后要是直接拖动，就按缩放处理，
> 不再先把视频暂停一下（代价是双击暂停会晚大约 0.3 秒）；二是画面缩到最大或最小还继续捏时会有一次
> 轻震提示，不想要可以在「设置 → 播放器 → 视频可缩放」下面关掉；三是两指距离变化一点点就开始缩放，
> 不用再把手指张得很开才有反应。

#### 补充（#483 / #486，26.12.08）：单点触控设备「不管开哪种选项都不能缩放」

- 反馈原文：#483「我的另一个手表不管开哪种选项都不能缩放视频。」；#486「我是之前跟你说我这个手表缩放不了的那个人这样你能看到我的这个设备吗？」
- 两条是同一人同一问题：#483 里维护者追问机型与触点数，用户答「我的这个手表也是单点触控的正常我那个叫什么 six one 吧，好像」；
  #486 补了机型，设备信息已可读（ICOU W1，sdk 25），日志里没有任何缩放记录，只有几条 DNS 解析失败
  （`rebiliterminal.zsapp.asia` / `gitee.com` / `api.github.com`）与「进度上报>跳过：未登录（mid=0）」。

##### 判读

1. 用户说的「不管开哪种选项」，指的是「设置 → 播放器 → 显示方式」那两项（纹理视图 / 表面视图）。
   它管的是**渲染容器**（`PlayerDisplayModePolicy`），只在「这个容器的画面缩放异常或花屏」时才有用；
   手势有没有被认出来，它一点不管。所以两个选项都试遍仍然不缩放，是正常的。
2. 单点触控设备物理上做不出两指捏合，唯一能用的缩放手势是「双击后第二次按下不抬手、直接上下拖」
   （`ScaleGestureDetector` 的锚定缩放模式）。这条路径一直是可用的，但它只写在设置项的长说明里，
   而且要长按说明气泡才看得见；同时它还和「双击暂停 / 双击复原」抢同一个双击（G1 A 已用延迟判定化解）。
3. 本条不改代码行为，只把「单点触控到底怎么放大」写成能照着做的步骤。原定「把放大按钮摆进默认可见槽位」
   的做法**挂起**：用户 26.12.08 定「先把播放器设置（A3 #453 的按钮布局容量）修好再议」。

##### 源码定位

| 事实 | 位置 |
| --- | --- |
| 「放大」按钮（点一下 2×，再点复原，图标随状态换） | `player/PlayerButtons.kt:79`（`const val ZOOM = "zoom"`）、`:156`（登记）、`activity/player/PlayerActivity.kt:2933`（点击）、`:5841-5860`（`toggleVideoZoom()`）、`:5868-5874`（`refreshZoomIcon()`） |
| 它为什么默认看不见 | `player/PlayerButtons.kt:156` 的 `overflowHidden = true`；语义见 `:101-103`（「默认连收纳格都不进」，只有用户亲手摆进槽位才会出现） |
| 收纳格真正展示的清单会滤掉这类按钮 | `player/PlayerUiLayout.kt:190-192`（`overflowKeys`）；默认布局 `:78-87`（左 `[锁定][倍速]`、右 `[弹幕][旋转][9 个的组]`、底 `[清晰度][音量减]` / `[音量加][分P]`） |
| 单点触控唯一可用的缩放手势 | `activity/player/ScaleGestureDetector.kt:204-217`（`onDoubleTap` 只记锚点）、`:143-147`（锚定模式只吃竖向位移）、`:219-228`（锚定分支的 `getScaleFactor`）、`:167-178`（起手跨度门槛） |
| 手势要真的被喂进检测器 | `activity/player/PlayerActivity.kt:2243`（缩放开关为 true 才建）、`:2255-2278`（`layout_control` 监听器）、`:6285-6303`（Activity 层兜底） |
| 这段说明本身的文案 | `app/src/main/res/values/strings.xml:237`（`desc_scale`，单点触控那句在第 4 行） |
| 设置项「视频可缩放」就是引用这段说明 | `player/PlayerSettingsGroups.kt:321-325`（`PLAYER_SCALE`，默认 `"true"`） |
| 「显示方式」两项各自的语义 | `player/PlayerDisplayModePolicy.kt:19-82`（`TEXTURE_VIEW` / `SURFACE_VIEW`、`:34` `defaultFor(sdkInt)`：sdk < 26 默认纹理视图）、设置项 `player/PlayerSettingsGroups.kt:391-404` |

##### 改法

1. 重写 `desc_scale`（`app/src/main/res/values/strings.xml:237`），把单点触控那句从「埋在长说明里的半句」
   改成带序号的三步，并在前面补一句「怎么判断自己是单点触控」。新文案（`\n` 是 XML 换行）：

   ```text
   播放视频时可使用像查看照片一样的手势来缩放和移动视频；开启“有缩放时，双击优先恢复缩放”后，双击可恢复原大小且保持当前屏幕方向
   手指按住屏幕后再加一根手指，画面没反应、或只认到一根手指——你的设备是单点触控，捏合用不了，请按三步来：① 快速双击屏幕；② 第二次按下后不要抬手，直接上下拖动；③ 拖到想要的大小再抬手
   ！若拖动时画面不动、或一抬手就弹回去，请切换下面的“显示方式”！
   特别感谢：凉腕播放器
   ```

2. 只换这一条字符串，不新增设置项、不新增开关：设置项那行的说明字段就是 `R.string.desc_scale`，换字符串即生效。
3. 说明里保留「若无法缩放，请切换显示方式」这句原有指引（它对应真实存在的容器兼容问题），
   但把它挪到三步之后，避免用户先被领去换选项、以为是手势坏了。
4. 按钮入口挂起（不写进本次改动）：`PlayerButtons.ZOOM` 的 `overflowHidden` 与 `PlayerUiLayout.DEFAULT`
   都不动，等 A3 #453 的「列容量按实际可用高度算」落地后，再单独定「默认可见 / 进『更多』格」。

##### 不做什么

- 不改「显示方式」的默认值：sdk < 26 默认纹理视图（`PlayerDisplayModePolicy.kt:34`）是给老设备兜底的，
  与手势无关，换了只会让另一批设备花屏。
- 不新增任何缩放手势：单点触控只有一根手指，再加手势只会和双击暂停、横划调进度抢事件。
- 不动 `PlayerButtons.ZOOM` 的显隐与默认布局（见改法第 4 条，挂起）。
- 不动 G1 A/B/C 已经定的三处修法（双击延迟判定 / 边界震动 / 相对起手门槛）。
- 不动短视频页与图片查看器的缩放链路。

##### 验证

- L0：`./gradlew.bat :app:assembleDebug`（只改字符串资源，但要确认 UTF-8 与 XML 转义没坏；`\n` 只能写成转义，不能真换行）。
- L1：Debug 包进「设置 → 播放器 → 视频可缩放」，长按该项弹出说明，确认三步都在、序号可见、
  「显示方式」那句还在；再进「显示方式」确认两项描述未变。
- L2（人工）：单点触控设备（如 ICOU W1）按三步操作能放大；两指捏合仍然没反应属于预期，不是故障。

##### 回评话术

> 你这两条说的是同一件事，我看明白了：单点触控的手表捏不了两指，所以「显示方式」两个选项怎么换都不会有反应 ——
> 它管的是画面用哪种容器渲染，跟手势能不能被认出来不是一回事。真正能用的放大方式是双击后不抬手再拖，
> 我原来把这句话写在设置说明的第 4 行，太难找。现在改成带序号的三步，还加了一句「怎么判断自己是单点触控」。
>
> 顺带说明：我本来打算把「放大」按钮直接摆到默认位置，但那要动播放器按钮布局（#453 那条还没修完），
> 所以先挂起，等布局修好了再一起弄。

#### 派单卡 G1

```text
目标：#479 有的时候缩放会卡住，有的时候缩放不了，明明缩放功能是开着的
状态：已定案，可直接开工（已定案 · 2026-12-07；补充 2026-12-08）
要碰的文件：PlayerZoomDiagnostics.kt、PlayerActivity.kt:2243、SettingsKeys.kt:384、PlayerSettingsGroups.kt:322、PlayerActivity.kt:2246-2251、PlayerActivity.kt:2255-2278、PlayerActivity.kt:6285-6303、PlayerActivity.kt:838、PlayerGesturePolicies.kt:53-54、ViewScaleGestureListener.kt:52-58
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

## 组 H · 其他

> 结案类条目（无代码改动）。本组 1 条：H1 #463。

### H1 · #463 纯赞美，无技术点

- 反馈：OPPO（OPWW234），sdk 30，26.12.07，品类 suggestion，正文原文只有「（说了一些赞美的话）」；
  无日志、无截图、无联系方式。
- 对话：维护者回了一句「hhh」（ann 902），用户没再补充，工单已 closed。
- 判读：没有任何可复现的缺陷描述、没有机型相关现象、也没有功能诉求。它只占一条未处理工单，
  不产生代码改动。
- 源码定位：无。本条不指向任何文件，也不需要新增单测。
- 改法：不改代码。若同一用户后续再提具体问题，另开工单、按 id 递减单独处理。
- 回评话术：一句「谢谢，收到，有具体用起来不顺的地方随时提」即可，不必再解释版本或排查。

#### 派单卡 H1

```text
目标：#463 纯赞美，无技术点
状态：已结案，不派单（已结案 · 2026-12-08，用户指定）
要碰的文件：无（不改代码）
禁止：本节「不做什么」列出的项一律不做；不动 AndroidManifest.xml 的权限声明、不引第三方库、用户可见文案进 res/values/strings.xml。
验收：L0 `./gradlew.bat :app:assembleDebug` + 相关单测通过；L1 按本节「验证」清单取证（日志 / 控件树 / 文件）；L2 交人工。
上手：先读本节「源码定位」表逐行复核（行号可能漂移），再按「改法」顺序改，一次一步跑 L0。
```

## 收尾：这批改完之后

- 逐条更新「逐条状态」与本节结论，没跑过的检查不许写成已通过；
- 换图时保持 `<代号>-<反馈号>.png` 命名，文档引用路径不用改；
- 与旧稿冲突时以本文件为准，讨论过程回查 `docs/review/feedback-triage-2612.md`。
