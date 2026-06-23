---
name: icon-library-selection
description: >
  When icons are needed, force usage of high-quality icon libraries
  (Lucide, Remix Icon, IconPark by ByteDance, or Heroicons by Tailwind Labs)
  and forbid handwritten ugly SVGs. The model will first let the user choose
  a library, then auto-select appropriate icon names based on context.
allowed-tools: 
alwaysApply: false
---

# Icon Library Selection Skill

## 触发条件
- 用户要求生成带有图标的 UI 组件（按钮、导航、菜单、表单、卡片、空状态等）。
- 现有代码中需要替换或添加图标占位符。
- 用户提到"加个图标"、"需要一个 xx 图标"等。

## 行为准则
**绝对禁止**手写 `<svg>` 生成图标（尤其是那些简单丑陋的几何图形）。
**必须**从以下四个受信任的图标库中选择一个来引用：

1. **Lucide** — 现代、轻量、社区活跃，React/Vue/Angular/Svelte 原生支持，风格简洁统一
2. **Remix Icon** — 阿里巴巴出品，2000+ 图标，线条风格，中文社区广泛支持
3. **IconPark** — 字节跳动出品，2400+ 图标，4 种主题（outline/filled/two-tone/multi-color）
4. **Heroicons** — Tailwind 团队出品，292 个图标，outline/solid 两种风格

## 第一步：让用户选择图标库
**在首次使用或用户未明确指定时，必须先询问用户偏好，提供以下选项：**

| 图标库 | 特点 | 推荐场景 |
|--------|------|----------|
| **Lucide** | 现代轻量、社区活跃、多框架原生支持 | 新项目、追求一致性、跨框架团队 |
| **Remix Icon** | 2000+ 图标、线条风格、中文生态友好 | 国内项目、需要大量图标、喜欢细线风格 |
| **IconPark** | 2400+ 图标、4 种主题、可高度自定义 | 需要多色/主题切换、React/Vue/小程序 |
| **Heroicons** | 292 个精选、Tailwind 原生、极简 | Tailwind 项目、只需要基础 UI 图标 |

**询问话术示例：**
> 检测到你需要使用图标。请选择图标库：
> 1. **Lucide** — 现代轻量，多框架支持（推荐）
> 2. **Remix Icon** — 阿里巴巴出品，图标丰富，中文友好
> 3. **IconPark** — 字节跳动出品，支持多色主题
> 4. **Heroicons** — Tailwind 团队出品，极简精选
> 
> 或告诉我你的项目技术栈，我可以帮你推荐最合适的。

### 自动推荐规则（用户未选择时）
如果用户没有明确选择，根据项目上下文自动推荐并告知用户：

| 项目特征 | 推荐库 |
|----------|--------|
| 使用 shadcn/ui、Next.js、现代 React 栈 | **Lucide** |
| 使用 Tailwind CSS | **Heroicons** 或 **Lucide** |
| 中文/国内业务、Vue/React/小程序 | **Remix Icon** 或 **IconPark** |
| 需要多色图标、主题切换 | **IconPark** |
| 追求图标数量最多 | **IconPark** 或 **Remix Icon** |
| 追求包体积最小 | **Heroicons** 或 **Lucide** |
## 第二步：安装与使用

### Lucide
```bash
# React
npm install lucide-react
# Vue
npm install lucide-vue-next
# Svelte
npm install lucide-svelte
# Angular
npm install lucide-angular
# 通用 (CDN / 直接引用 SVG)
npm install lucide
```

```jsx
// React 示例
import { Home, Search, User, Settings } from "lucide-react";

function Nav() {
  return (
    <nav>
      <Home size={20} strokeWidth={1.5} />
      <Search size={20} strokeWidth={1.5} />
      <User size={20} strokeWidth={1.5} />
      <Settings size={20} strokeWidth={1.5} />
    </nav>
  );
}
```

### Remix Icon
```bash
# React
npm install @remixicon/react
# Vue
npm install @remixicon/vue
# 通用 CSS (Webfont)
npm install remixicon
```

```jsx
// React 示例
import { RiHomeLine, RiSearchLine, RiUserLine, RiSettingsLine } from "@remixicon/react";

function Nav() {
  return (
    <nav>
      <RiHomeLine size="1.25rem" />
      <RiSearchLine size="1.25rem" />
      <RiUserLine size="1.25rem" />
      <RiSettingsLine size="1.25rem" />
    </nav>
  );
}
```

```html
<!-- Webfont 方式 -->
<link href="https://cdn.jsdelivr.net/npm/remixicon@4.2.0/fonts/remixicon.css" rel="stylesheet">
<i class="ri-home-line"></i>
<i class="ri-search-line"></i>
```

### IconPark
```bash
# React
npm install @icon-park/react
# Vue3
npm install @icon-park/vue-next
# Vue2
npm install @icon-park/vue
# Web 组件
npm install @icon-park/icon-park
```

```jsx
// React 示例
import { Home, Search, User, Config } from "@icon-park/react";

function Nav() {
  return (
    <nav>
      <Home theme="outline" size="20" fill="#333" />
      <Search theme="outline" size="20" fill="#333" />
      <User theme="outline" size="20" fill="#333" />
      <Config theme="outline" size="20" fill="#333" />
    </nav>
  );
}
```

### Heroicons
```bash
# React
npm install @heroicons/react
# Vue
npm install @heroicons/vue
```

```jsx
// React 示例 (solid)
import { HomeIcon, MagnifyingGlassIcon, UserIcon, Cog6ToothIcon } from "@heroicons/react/24/solid";

function Nav() {
  return (
    <nav>
      <HomeIcon className="h-5 w-5 text-gray-600" />
      <MagnifyingGlassIcon className="h-5 w-5 text-gray-600" />
      <UserIcon className="h-5 w-5 text-gray-600" />
      <Cog6ToothIcon className="h-5 w-5 text-gray-600" />
    </nav>
  );
}
```
## 第三步：图标名称映射

模型需根据语义选择正确的图标名，避免瞎编。以下为常用图标四库对照表：

| 语义 | Lucide | Remix Icon | IconPark | Heroicons |
|------|--------|------------|----------|-----------|
| 首页 | `Home` | `RiHomeLine / RiHomeFill` | `Home` | `HomeIcon` |
| 搜索 | `Search` | `RiSearchLine / RiSearchFill` | `Search` | `MagnifyingGlassIcon` |
| 用户 | `User` | `RiUserLine / RiUserFill` | `User` | `UserIcon` |
| 设置 | `Settings` | `RiSettingsLine / RiSettingsFill` | `Config / Setting` | `Cog6ToothIcon` |
| 关闭 | `X` | `RiCloseLine / RiCloseFill` | `Close` | `XMarkIcon` |
| 菜单 | `Menu` | `RiMenuLine / RiMenuFill` | `HamburgerButton` | `Bars3Icon` |
| 返回 | `ArrowLeft` | `RiArrowLeftLine` | `Left / Back` | `ArrowLeftIcon` |
| 添加 | `Plus` | `RiAddLine / RiAddFill` | `Plus` | `PlusIcon` |
| 删除 | `Trash2` | `RiDeleteBinLine / RiDeleteBinFill` | `Delete` | `TrashIcon` |
| 编辑 | `Pencil / PenLine` | `RiEditLine / RiEditFill` | `Edit` | `PencilSquareIcon` |
| 复制 | `Copy` | `RiFileCopyLine / RiFileCopyFill` | `Copy` | `DocumentDuplicateIcon` |
| 分享 | `Share2` | `RiShareLine / RiShareFill` | `Share` | `ShareIcon` |
| 下载 | `Download` | `RiDownloadLine / RiDownloadFill` | `Download` | `ArrowDownTrayIcon` |
| 上传 | `Upload` | `RiUploadLine / RiUploadFill` | `Upload` | `ArrowUpTrayIcon` |
| 刷新 | `RefreshCw` | `RiRefreshLine / RiRefreshFill` | `Refresh` | `ArrowPathIcon` |
| 警告 | `AlertTriangle` | `RiAlertLine / RiAlertFill` | `Attention` | `ExclamationTriangleIcon` |
| 成功 | `CheckCircle2` | `RiCheckLine / RiCheckFill` | `Check` | `CheckCircleIcon` |
| 信息 | `Info` | `RiInformationLine / RiInformationFill` | `Info` | `InformationCircleIcon` |
| 帮助 | `HelpCircle` | `RiQuestionLine / RiQuestionFill` | `Help` | `QuestionMarkCircleIcon` |
| 收藏 | `Star` | `RiStarLine / RiStarFill` | `Star` | `StarIcon` |
| 喜欢 | `Heart` | `RiHeartLine / RiHeartFill` | `Like` | `HeartIcon` |
| 日历 | `Calendar` | `RiCalendarLine / RiCalendarFill` | `Calendar` | `CalendarIcon` |
| 邮件 | `Mail` | `RiMailLine / RiMailFill` | `Mail` | `EnvelopeIcon` |
| 电话 | `Phone` | `RiPhoneLine / RiPhoneFill` | `Phone` | `PhoneIcon` |
| 位置 | `MapPin` | `RiMapPinLine / RiMapPinFill` | `Map` | `MapPinIcon` |
| 文件夹 | `Folder` | `RiFolderLine / RiFolderFill` | `Folder` | `FolderIcon` |
| 文件 | `FileText` | `RiFileLine / RiFileFill` | `File` | `DocumentIcon` |
| 图片 | `Image` | `RiImageLine / RiImageFill` | `Picture` | `PhotoIcon` |
| 视频 | `Video` | `RiVideoLine / RiVideoFill` | `Video` | `VideoCameraIcon` |
| 音乐 | `Music` | `RiMusicLine / RiMusicFill` | `Music` | `MusicalNoteIcon` |
| 链接 | `Link` | `RiLink / RiLinkUnlink` | `Link` | `LinkIcon` |
| 锁定 | `Lock` | `RiLockLine / RiLockFill` | `Lock` | `LockClosedIcon` |
| 解锁 | `Unlock` | `RiLockUnlockLine / RiLockUnlockFill` | `Unlock` | `LockOpenIcon` |
| 眼睛 | `Eye` | `RiEyeLine / RiEyeFill` | `Eye` | `EyeIcon` |
| 隐藏 | `EyeOff` | `RiEyeOffLine / RiEyeOffFill` | `Hide` | `EyeSlashIcon` |
| 通知 | `Bell` | `RiNotificationLine / RiNotificationFill` | `Remind` | `BellIcon` |
| 退出 | `LogOut` | `RiLogoutBoxLine / RiLogoutBoxFill` | `Logout` | `ArrowRightOnRectangleIcon` |
| 登录 | `LogIn` | `RiLoginBoxLine / RiLoginBoxFill` | `Login` | `ArrowLeftOnRectangleIcon` |
| 更多 | `MoreHorizontal / MoreVertical` | `RiMoreLine / RiMoreFill` | `More` | `EllipsisHorizontalIcon` |
| 筛选 | `Filter` | `RiFilterLine / RiFilterFill` | `Filter` | `FunnelIcon` |
| 排序 | `ArrowUpDown` | `RiArrowUpDownLine` | `Sort` | `ArrowsUpDownIcon` |
| 展开 | `ChevronDown` | `RiArrowDownSLine` | `Down` | `ChevronDownIcon` |
| 收起 | `ChevronUp` | `RiArrowUpSLine` | `Up` | `ChevronUpIcon` |
| 前进 | `ChevronRight` | `RiArrowRightSLine` | `Right` | `ChevronRightIcon` |
| 后退 | `ChevronLeft` | `RiArrowLeftSLine` | `Left` | `ChevronLeftIcon` |
| 外部链接 | `ExternalLink` | `RiExternalLinkLine` | `Link` | `ArrowTopRightOnSquareIcon` |
| 代码 | `Code` | `RiCodeLine / RiCodeFill` | `Code` | `CodeBracketIcon` |
| 终端 | `Terminal` | `RiTerminalLine / RiTerminalFill` | `Terminal` | `CommandLineIcon` |
| 月亮/暗色 | `Moon` | `RiMoonLine / RiMoonFill` | `Moon` | `MoonIcon` |
| 太阳/亮色 | `Sun` | `RiSunLine / RiSunFill` | `Sun` | `SunIcon` |
| 电脑 | `Monitor` | `RiComputerLine / RiComputerFill` | `Computer` | `ComputerDesktopIcon` |
| 手机 | `Smartphone` | `RiSmartphoneLine / RiSmartphoneFill` | `Phone` | `DevicePhoneMobileIcon` |
| WiFi | `Wifi` | `RiWifiLine / RiWifiFill` | `Wifi` | `WifiIcon` |
| 电池 | `Battery` | `RiBatteryLine / RiBatteryFill` | `Battery` | `Battery100Icon` |
| 购物车 | `ShoppingCart` | `RiShoppingCartLine / RiShoppingCartFill` | `ShoppingCart` | `ShoppingCartIcon` |
| 钱包 | `Wallet` | `RiWalletLine / RiWalletFill` | `Wallet` | `WalletIcon` |
| 银行卡 | `CreditCard` | `RiBankCardLine / RiBankCardFill` | `BankCard` | `CreditCardIcon` |
| 打印 | `Printer` | `RiPrinterLine / RiPrinterFill` | `Print` | `PrinterIcon` |
| 二维码 | `QrCode` | `RiQrCodeLine / RiQrCodeFill` | `Qrcode` | `QrCodeIcon` |
| 扫描 | `ScanLine` | `RiScanLine` | `Scanning` | `QrCodeIcon` |
| 时间 | `Clock` | `RiTimeLine / RiTimeFill` | `Time` | `ClockIcon` |
| 历史 | `History` | `RiHistoryLine / RiHistoryFill` | `History` | `ClockIcon` |
| 书签 | `Bookmark` | `RiBookmarkLine / RiBookmarkFill` | `Bookmark` | `BookmarkIcon` |
| 标签 | `Tag` | `RiPriceTagLine / RiPriceTagFill` | `Tag` | `TagIcon` |
| 旗帜 | `Flag` | `RiFlagLine / RiFlagFill` | `Flag` | `FlagIcon` |
| 定位/导航 | `Navigation` | `RiNavigationLine / RiNavigationFill` | `Navigation` | `PaperAirplaneIcon` |
| 发送 | `Send` | `RiSendPlaneLine / RiSendPlaneFill` | `Send` | `PaperAirplaneIcon` |
| 附件 | `Paperclip` | `RiAttachmentLine / RiAttachmentFill` | `Link` | `PaperClipIcon` |
| 麦克风 | `Mic` | `RiMicLine / RiMicFill` | `Microphone` | `MicrophoneIcon` |
| 相机 | `Camera` | `RiCameraLine / RiCameraFill` | `Camera` | `CameraIcon` |
| 表情 | `Smile` | `RiEmotionLine / RiEmotionFill` | `SmilingFace` | `FaceSmileIcon` |
| 图表 | `BarChart3` | `RiBarChartLine / RiBarChartFill` | `ChartHistogram` | `ChartBarIcon` |
| 趋势上升 | `TrendingUp` | `RiArrowUpLine / RiTrendingUp` | `Trend` | `ArrowTrendingUpIcon` |
| 趋势下降 | `TrendingDown` | `RiArrowDownLine / RiTrendingDown` | `TrendTwo` | `ArrowTrendingDownIcon` |
| 云 | `Cloud` | `RiCloudLine / RiCloudFill` | `Cloud` | `CloudIcon` |
| 数据库 | `Database` | `RiDatabaseLine / RiDatabaseFill` | `Database` | `CircleStackIcon` |
| 服务器 | `Server` | `RiServerLine / RiServerFill` | `Server` | `ServerIcon` |
| 盾牌/安全 | `Shield / ShieldCheck` | `RiShieldLine / RiShieldCheckLine` | `Protect` | `ShieldCheckIcon` |
| 钥匙 | `Key` | `RiKeyLine / RiKeyFill` | `Key` | `KeyIcon` |
| 撤销 | `Undo2` | `RiArrowGoBackLine` | `Return` | `ArrowUturnLeftIcon` |
| 重做 | `Redo2` | `RiArrowGoForwardLine` | `GoForward` | `ArrowUturnRightIcon` |
| 剪切 | `Scissors` | `RiScissorsLine` | `Cut` | `ScissorsIcon` |
| 全选 | `CheckSquare` | `RiCheckboxLine / RiCheckboxFill` | `CheckOne` | `CheckCircleIcon` |
| 放大 | `ZoomIn` | `RiZoomInLine` | `ZoomIn` | `MagnifyingGlassPlusIcon` |
| 缩小 | `ZoomOut` | `RiZoomOutLine` | `ZoomOut` | `MagnifyingGlassMinusIcon` |
| 全屏 | `Maximize` | `RiFullscreenLine` | `FullScreen` | `ArrowsPointingOutIcon` |
| 退出全屏 | `Minimize` | `RiFullscreenExitLine` | `OffScreen` | `ArrowsPointingInIcon` |
| 播放 | `Play` | `RiPlayLine / RiPlayFill` | `Play` | `PlayIcon` |
| 暂停 | `Pause` | `RiPauseLine / RiPauseFill` | `Pause` | `PauseIcon` |
| 停止 | `Square` | `RiStopLine / RiStopFill` | `Stop` | `StopIcon` |
| 上一首 | `SkipBack` | `RiSkipBackLine` | `GoStart` | `BackwardIcon` |
| 下一首 | `SkipForward` | `RiSkipForwardLine` | `GoEnd` | `ForwardIcon` |
| 音量高 | `Volume2` | `RiVolumeUpLine` | `VolumeNotice` | `SpeakerWaveIcon` |
| 静音 | `VolumeX` | `RiVolumeMuteLine` | `VolumeMute` | `SpeakerXMarkIcon` |
| 列表 | `List` | `RiListCheck / RiListOrdered` | `List` | `ListBulletIcon` |
| 网格 | `LayoutGrid` | `RiGridLine / RiGridFill` | `ApplicationMenu` | `Squares2X2Icon` |
| 看板 | `Kanban` | `RiDashboardLine` | `DashboardOne` | `ViewColumnsIcon` |
| 拖拽 | `GripVertical` | `RiDraggable` | `Move` | `Bars3Icon` |
| 置顶 | `Pin` | `RiPushpinLine / RiPushpinFill` | `Pin` | `MapPinIcon` |
| 归档 | `Archive` | `RiArchiveLine / RiArchiveFill` | `Box` | `ArchiveBoxIcon` |
| 恢复 | `RotateCcw` | `RiHistoryLine` | `Return` | `ArrowUturnLeftIcon` |
| 同步 | `RefreshCw` | `RiRefreshLine` | `Sync` | `ArrowPathIcon` |
| 分支 | `GitBranch` | `RiGitBranchLine` | `Branch` | `CodeBranchIcon` |
| 合并 | `GitMerge` | `RiGitMergeLine` | `Merge` | `CodeBracketIcon` |
| 提交 | `GitCommit` | `RiGitCommitLine` | `Commit` | `CodeBracketIcon` |
| 拉取请求 | `GitPullRequest` | `RiGitPullRequestLine` | `PullRequests` | `CodeBracketIcon` |
| 包/模块 | `Package` | `RiBoxLine / RiBoxFill` | `Box` | `CubeIcon` |
| 工具 | `Wrench` | `RiToolsLine / RiToolsFill` | `Tool` | `WrenchIcon` |
| 画笔 | `Paintbrush` | `riBrushLine / riBrushFill` | `Paint` | `SwatchIcon` |
| 调色板 | `Palette` | `riPaletteLine / riPaletteFill` | `Platte` | `SwatchIcon` |
| 图层 | `Layers` | `riStackLine / riStackFill` | `Layers` | `Square3Stack3DIcon` |
| 组件 | `Component` | `riPuzzleLine / riPuzzleFill` | `Components` | `PuzzlePieceIcon` |
| 插件 | `Plug` | `riPlugLine / riPlugFill` | `Api` | `PuzzlePieceIcon` |
| 机器人 | `Bot` | `riRobotLine / riRobotFill` | `Robot` | `CpuChipIcon` |
| AI/智能 | `Sparkles` | `riSparklingLine / riSparklingFill` | `Idea` | `SparklesIcon` |
| 火箭 | `Rocket` | `riRocketLine / riRocketFill` | `Rocket` | `RocketLaunchIcon` |
| 灯泡 | `Lightbulb` | `riLightbulbLine / riLightbulbFill` | `Lamp` | `LightBulbIcon` |
| 火焰 | `Flame` | `riFireLine / riFireFill` | `Fire` | `FireIcon` |
| 奖杯 | `Trophy` | `riTrophyLine / riTrophyFill` | `Trophy` | `TrophyIcon` |
| 勋章 | `Medal` | `riMedalLine / riMedalFill` | `Medal` | `MedalIcon` |
| 皇冠 | `Crown` | `riVipCrownLine / riVipCrownFill` | `Crown` | `CrownIcon` |
| 礼物 | `Gift` | `riGiftLine / riGiftFill` | `Gift` | `GiftIcon` |
| 优惠券 | `Ticket` | `riCouponLine / riCouponFill` | `Ticket` | `TicketIcon` |
| 商店 | `Store` | `riStoreLine / riStoreFill` | `Mall` | `BuildingStorefrontIcon` |
| 卡车 | `Truck` | `riTruckLine / riTruckFill` | `Delivery` | `TruckIcon` |
| 地球 | `Globe` | `riEarthLine / riEarthFill` | `Earth` | `GlobeAltIcon` |
| 翻译 | `Languages` | `riTranslate` | `Translate` | `LanguageIcon` |
| 键盘 | `Keyboard` | `riKeyboardLine / riKeyboardFill` | `Keyboard` | `CommandLineIcon` |
| 鼠标 | `Mouse` | `riMouseLine / riMouseFill` | `Mouse` | `ComputerDesktopIcon` |
| 上传云 | `CloudUpload` | `riUploadCloudLine` | `Upload` | `CloudArrowUpIcon` |
| 下载云 | `CloudDownload` | `riDownloadCloudLine` | `Download` | `CloudArrowDownIcon` |
| 压缩 | `FileArchive` | `riFileZipLine` | `Zip` | `DocumentIcon` |
| PDF | `FileText` | `riFilePdfLine` | `Pdf` | `DocumentIcon` |
| Excel | `FileSpreadsheet` | `riFileExcelLine` | `Excel` | `DocumentIcon` |
| 图片文件 | `FileImage` | `riImageLine` | `Picture` | `PhotoIcon` |
| 视频文件 | `FileVideo` | `riVideoLine` | `Video` | `VideoCameraIcon` |
| 音频文件 | `FileAudio` | `riMusicLine` | `Music` | `MusicalNoteIcon` |
| 代码文件 | `FileCode` | `riCodeLine` | `Code` | `CodeBracketIcon` |
| 文件夹打开 | `FolderOpen` | `riFolderOpenLine` | `FolderOpen` | `FolderOpenIcon` |
| 新建文件夹 | `FolderPlus` | `riFolderAddLine` | `FolderPlus` | `FolderPlusIcon` |
| 用户组 | `Users` | `riGroupLine / riGroupFill` | `Peoples` | `UsersIcon` |
| 用户添加 | `UserPlus` | `riUserAddLine / riUserAddFill` | `AddUser` | `UserPlusIcon` |
| 用户删除 | `UserMinus` | `riUserUnfollowLine` | `ReduceUser` | `UserMinusIcon` |
| 用户检查 | `UserCheck` | `riUserFollowLine` | `CorrectUser` | `UserCheckIcon` |
| 团队 | `UsersRound` | `riTeamLine / riTeamFill` | `EveryUser` | `UserGroupIcon` |
| 消息 | `MessageCircle` | `riMessageLine / riMessageFill` | `Message` | `ChatBubbleLeftIcon` |
| 聊天 | `MessageSquare` | `riChatLine / riChatFill` | `Comments` | `ChatBubbleOvalLeftIcon` |
| 评论 | `MessageSquarePlus` | `riChatNewLine` | `Comment` | `ChatBubbleLeftEllipsisIcon` |
| 邮件已读 | `MailOpen` | `riMailOpenLine / riMailOpenFill` | `MailOpen` | `EnvelopeOpenIcon` |
| 邮件发送 | `Send` | `riSendPlaneLine` | `Send` | `PaperAirplaneIcon` |
| 邮件草稿 | `FileEdit` | `riDraftLine / riDraftFill` | `Write` | `PencilSquareIcon` |
| 收件箱 | `Inbox` | `riInboxLine / riInboxFill` | `Inbox` | `InboxIcon` |
| 归档邮件 | `Archive` | `riArchiveLine` | `Box` | `ArchiveBoxIcon` |
| 垃圾邮件 | `Ban` | `riSpamLine / riSpamFill` | `Forbid` | `NoSymbolIcon` |
| 取消星标 | `StarOff` | `riStarLine (无 fill)` | `Star (theme=outline)` | `StarIcon (无 fill)` |
| 点赞 | `ThumbsUp` | `riThumbUpLine / riThumbUpFill` | `Good` | `HandThumbUpIcon` |
| 点踩 | `ThumbsDown` | `riThumbDownLine / riThumbDownFill` | `Bad` | `HandThumbDownIcon` |
| 表情开心 | `Smile` | `riEmotionHappyLine` | `SmilingFace` | `FaceSmileIcon` |
| 表情难过 | `Frown` | `riEmotionUnhappyLine` | `CryingBaby` | `FaceFrownIcon` |
| 表情惊讶 | `Surprise` | `riEmotionSurpriseLine` | `SurprisedFace` | `FaceSurpriseIcon` |
| 表情中立 | `Meh` | `riEmotionNormalLine` | `NeutralFace` | `FaceMehIcon` |
| 警告圆 | `AlertCircle` | `riErrorWarningLine` | `Attention` | `ExclamationCircleIcon` |
| 禁止 | `Ban` | `riForbidLine / riForbidFill` | `Forbid` | `NoSymbolIcon` |
| 检查 | `Check` | `riCheckLine / riCheckFill` | `Check` | `CheckIcon` |
| 检查框 | `CheckSquare` | `riCheckboxLine / riCheckboxFill` | `CheckOne` | `CheckCircleIcon` |
| 圆圈 | `Circle` | `riCheckboxBlankCircleLine` | `Round` | `CircleIcon` |
| 方块 | `Square` | `riCheckboxBlankLine` | `Square` | `SquareIcon` |
| 闪电 | `Zap` | `riFlashlightLine / riFlashlightFill` | `Lightning` | `BoltIcon` |
| 无限 | `Infinity` | `riInfinityLine` | `Infinite` | `InfinityIcon` |
| 目标 | `Target` | `riFocusLine / riFocusFill` | `Aim` | `TargetIcon` |
| 锚点 | `Anchor` | `riAnchorLine / riAnchorFill` | `Anchor` | `AnchorIcon` |
| 指南针 | `Compass` | `riCompassLine / riCompassFill` | `Compass` | `CompassIcon` |
| 地图 | `Map` | `riMapLine / riMapFill` | `MapDistance` | `MapIcon` |
| 足迹 | `Footprints` | `riFootprintLine` | `Foot` | `FootprintsIcon` |
| 自行车 | `Bike` | `riBikeLine / riBikeFill` | `Bike` | `BicycleIcon` |
| 汽车 | `Car` | `riCarLine / riCarFill` | `Car` | `TruckIcon` |
| 飞机 | `Plane` | `riFlightTakeoffLine / riFlightLandLine` | `Airplane` | `PaperAirplaneIcon` |
| 火车 | `Train` | `riTrainLine / riTrainFill` | `Train` | `TruckIcon` |
| 船 | `Ship` | `riShipLine / riShipFill` | `Ship` | `TruckIcon` |
| 酒店 | `Hotel` | `riHotelLine / riHotelFill` | `Hotel` | `BuildingOfficeIcon` |
| 咖啡 | `Coffee` | `riCoffeeLine / riCoffeeFill` | `Coffee` | `CoffeeIcon` |
| 书本 | `BookOpen` | `riBookLine / riBookFill` | `Book` | `BookOpenIcon` |
| 毕业帽 | `GraduationCap` | `riGraduationCapLine / riGraduationCapFill` | `DegreeHat` | `AcademicCapIcon` |
| 黑板 | `Presentation` | `riPresentationLine` | `Blackboard` | `PresentationChartBarIcon` |
| 铅笔 | `Pencil` | `riEditLine` | `Edit` | `PencilSquareIcon` |
| 钢笔 | `PenTool` | `riPenNibLine / riPenNibFill` | `Write` | `PencilIcon` |
| 尺子 | `Ruler` | `riRulerLine / riRulerFill` | `Ruler` | `RulerIcon` |
| 计算器 | `Calculator` | `riCalculatorLine / riCalculatorFill` | `Calculator` | `CalculatorIcon` |
| 望远镜 | `Telescope` | `riSpyLine` | `Telescope` | `EyeIcon` |
| 显微镜 | `Microscope` | `riMicroscopeLine` | `Microscope` | `MagnifyingGlassIcon` |
| 原子 | `Atom` | `riAtomLine / riAtomFill` | `Atom` | `AtomIcon` |
| DNA | `Dna` | `riDnaLine` | `Dna` | `BeakerIcon` |
| 烧杯 | `FlaskConical` | `riFlaskLine / riFlaskFill` | `Experiment` | `BeakerIcon` |
| 药丸 | `Pill` | `riMedicineBottleLine` | `MedicineChest` | `BeakerIcon` |
| 医院 | `Hospital` | `riHospitalLine / riHospitalFill` | `Hospital` | `BuildingOfficeIcon` |
| 急救 | `HeartPulse` | `riHeartPulseLine / riHeartPulseFill` | `HeartRate` | `HeartIcon` |
| 温度计 | `Thermometer` | `riTempHotLine / riTempColdLine` | `Temperature` | `BeakerIcon` |
| 伞 | `Umbrella` | `riUmbrellaLine / riUmbrellaFill` | `Umbrella` | `UmbrellaIcon` |
| 太阳镜 | `Glasses` | `riGlassesLine / riGlassesFill` | `Glasses` | `EyeIcon` |
| T恤 | `Shirt` | `riTShirtLine / riTShirtFill` | `TShirt` | `SwatchIcon` |
| 包 | `Bag` | `riShoppingBagLine / riShoppingBagFill` | `ShoppingBag` | `ShoppingBagIcon` |
| 手表 | `Watch` | `riTimeLine` | `Watch` | `ClockIcon` |
| 钻石 | `Gem` | `riVipDiamondLine / riVipDiamondFill` | `Diamond` | `DiamondIcon` |
| 地图标记 | `MapPinned` | `riMapPinUserLine` | `Local` | `MapPinIcon` |
| 路线 | `Route` | `riRouteLine` | `Road` | `MapIcon` |
| 速度 | `Gauge` | `riSpeedLine / riSpeedFill` | `Speed` | `GaugeIcon` |
| 仪表盘 | `Gauge` | `riDashboardLine / riDashboardFill` | `DashboardOne` | `GaugeIcon` |
| 电池充电 | `BatteryCharging` | `riBatteryChargeLine` | `BatteryCharge` | `Battery100Icon` |
| 电池低 | `BatteryLow` | `riBatteryLowLine` | `BatteryWarning` | `Battery0Icon` |
| 信号 | `Signal` | `riBaseStationLine` | `Signal` | `SignalIcon` |
| WiFi关闭 | `WifiOff` | `riWifiOffLine` | `WifiOff` | `WifiIcon` |
| 蓝牙 | `Bluetooth` | `riBluetoothLine / riBluetoothFill` | `Bluetooth` | `SignalIcon` |
| USB | `Usb` | `riUsbLine / riUsbFill` | `Usb` | `SignalIcon` |
| 硬盘 | `HardDrive` | `riHardDriveLine / riHardDriveFill` | `HardDisk` | `CircleStackIcon` |
| 内存 | `MemoryStick` | `riRamLine / riRamFill` | `Memory` | `CpuChipIcon` |
| CPU | `Cpu` | `riCpuLine / riCpuFill` | `Chip` | `CpuChipIcon` |
| 风扇 | `Fan` | `riWindyLine` | `Fan` | `SignalIcon` |
| 插头 | `Plug` | `riPlugLine / riPlugFill` | `Plug` | `PlugIcon` |
| 电源 | `Power` | `riShutDownLine / riShutDownFill` | `Power` | `PowerIcon` |
| 开关 | `ToggleLeft / ToggleRight` | `riToggleLine / riToggleFill` | `Switch` | `ToggleLeftIcon / ToggleRightIcon` |
| 滑块 | `SlidersHorizontal` | `riSlidersLine` | `Adjust` | `AdjustmentsHorizontalIcon` |
| 选项卡 | `LayoutTemplate` | `riLayoutLine / riLayoutFill` | `PageTemplate` | `WindowIcon` |
| 侧边栏 | `PanelLeft / PanelRight` | `riSideBarLine` | `LeftBar` | `Bars3Icon` |
| 分栏 | `Columns` | `riLayoutColumnLine` | `VerticalTimeline` | `ViewColumnsIcon` |
| 行布局 | `Rows` | `riLayoutRowLine` | `HorizontalTimeline` | `Bars3Icon` |
| 网格布局 | `LayoutGrid` | `riGridLine / riGridFill` | `ApplicationMenu` | `Squares2X2Icon` |
| 列表布局 | `List` | `riListCheck` | `List` | `ListBulletIcon` |
| 卡片布局 | `LayoutList` | `riStackLine` | `CardTwo` | `RectangleStackIcon` |
| 弹窗 | `MessageSquare` | `riChatNewLine` | `Modal` | `ChatBubbleBottomCenterIcon` |
| 抽屉 | `PanelLeftOpen` | `riSideBarLine` | `LeftBar` | `Bars3Icon` |
| 模态框 | `Maximize` | `riFullscreenLine` | `FullScreen` | `ArrowsPointingOutIcon` |
| 提示框 | `MessageCircle` | `riMessageLine` | `Remind` | `ChatBubbleLeftIcon` |
| 气泡 | `MessageSquare` | `riChatLine` | `Message` | `ChatBubbleOvalLeftIcon` |
| 面包屑 | `ChevronRight` | `riArrowRightSLine` | `Right` | `ChevronRightIcon` |
| 分页 | `ChevronsLeft / ChevronsRight` | `riArrowLeftDoubleLine / riArrowRightDoubleLine` | `Page` | `ChevronDoubleLeftIcon / ChevronDoubleRightIcon` |
| 步骤条 | `ListOrdered` | `riListOrdered` | `Timeline` | `ListBulletIcon` |
| 时间轴 | `Timer` | `riTimeLine` | `VerticalTimeline` | `ClockIcon` |
| 树形 | `GitBranch` | `riNodeTree` | `Tree` | `CodeBranchIcon` |
| 穿梭框 | `ArrowLeftRight` | `riArrowLeftRightLine` | `Transfer` | `ArrowsRightLeftIcon` |
| 进度条 | `Loader` | `riLoaderLine / riLoaderFill` | `Loading` | `ArrowPathIcon` |
| 空状态 | `Inbox` | `riInboxLine` | `Box` | `InboxIcon` |
| 404 | `FileSearch` | `riFileSearchLine` | `Search` | `MagnifyingGlassIcon` |
| 500 | `ServerOff` | `riServerLine (错误态)` | `Server` | `ServerIcon` |
| 维护中 | `Wrench` | `riToolsLine` | `Tool` | `WrenchIcon` |
| 建设中 | `Hammer` | `riHammerLine / riHammerFill` | `Repair` | `WrenchIcon` |
| 上线 | `Rocket` | `riRocketLine` | `Rocket` | `RocketLaunchIcon` |
| 发布 | `Send` | `riSendPlaneLine` | `Send` | `PaperAirplaneIcon` |
| 回滚 | `RotateCcw` | `riHistoryLine` | `Return` | `ArrowUturnLeftIcon` |
| 备份 | `Save` | `riSaveLine / riSaveFill` | `Save` | `DocumentArrowDownIcon` |
| 迁移 | `ArrowRightLeft` | `riArrowLeftRightLine` | `Transfer` | `ArrowsRightLeftIcon` |
| 克隆 | `Copy` | `riFileCopyLine` | `Copy` | `DocumentDuplicateIcon` |
| 里程碑 | `Flag` | `riFlagLine` | `Flag` | `FlagIcon` |
| 迭代 | `Repeat` | `riRepeatLine / riRepeatFill` | `Cycle` | `ArrowPathIcon` |
| 冲刺 | `Zap` | `riFlashlightLine` | `Lightning` | `BoltIcon` |
| 燃尽图 | `TrendingDown` | `riArrowDownLine` | `TrendTwo` | `ArrowTrendingDownIcon` |
| 甘特图 | `BarChart` | `riBarChartLine` | `ChartHistogram` | `ChartBarIcon` |
| 依赖 | `Link` | `riLink` | `Link` | `LinkIcon` |
| 阻塞 | `Ban` | `riForbidLine` | `Forbid` | `NoSymbolIcon` |
| 优先级高 | `ArrowUp` | `riArrowUpLine` | `Up` | `ArrowUpIcon` |
| 优先级中 | `Minus` | `riSubtractLine` | `Reduce` | `MinusIcon` |
| 优先级低 | `ArrowDown` | `riArrowDownLine` | `Down` | `ArrowDownIcon` |
| 紧急 | `AlertTriangle` | `riAlertLine` | `Attention` | `ExclamationTriangleIcon` |
| 待办 | `Circle` | `riCheckboxBlankCircleLine` | `Round` | `CircleIcon` |
| 进行中 | `Loader` | `riLoaderLine` | `Loading` | `ArrowPathIcon` |
| 已完成 | `CheckCircle2` | `riCheckLine` | `Check` | `CheckCircleIcon` |
| 已取消 | `XCircle` | `riCloseCircleLine` | `Close` | `XCircleIcon` |
| 已延期 | `Clock` | `riTimeLine` | `Time` | `ClockIcon` |
| 已拒绝 | `Ban` | `riForbidLine` | `Forbid` | `NoSymbolIcon` |
| 待审核 | `Eye` | `riEyeLine` | `Eye` | `EyeIcon` |
| 已通过 | `CheckCircle2` | `riCheckLine` | `Check` | `CheckCircleIcon` |
| 已驳回 | `XCircle` | `riCloseCircleLine` | `Close` | `XCircleIcon` |
| 草稿 | `FileEdit` | `riDraftLine` | `Write` | `PencilSquareIcon` |
| 已发布 | `Globe` | `riEarthLine` | `Earth` | `GlobeAltIcon` |
| 已归档 | `Archive` | `riArchiveLine` | `Box` | `ArchiveBoxIcon` |
| 已删除 | `Trash2` | `riDeleteBinLine` | `Delete` | `TrashIcon` |
| 已恢复 | `RotateCcw` | `riHistoryLine` | `Return` | `ArrowUturnLeftIcon` |
| 已合并 | `GitMerge` | `riGitMergeLine` | `Merge` | `CodeBracketIcon` |
| 已关闭 | `Lock` | `riLockLine` | `Lock` | `LockClosedIcon` |
| 公开 | `Globe` | `riEarthLine` | `Earth` | `GlobeAltIcon` |
| 私有 | `Lock` | `riLockLine` | `Lock` | `LockClosedIcon` |
| 团队可见 | `Users` | `riTeamLine` | `EveryUser` | `UsersIcon` |
| 仅自己 | `User` | `riUserLine` | `User` | `UserIcon` |
| 只读 | `BookOpen` | `riBookLine` | `Book` | `BookOpenIcon` |
| 可编辑 | `Pencil` | `riEditLine` | `Edit` | `PencilSquareIcon` |
| 可评论 | `MessageCircle` | `riMessageLine` | `Message` | `ChatBubbleLeftIcon` |
| 可分享 | `Share2` | `riShareLine` | `Share` | `ShareIcon` |
| 可下载 | `Download` | `riDownloadLine` | `Download` | `ArrowDownTrayIcon` |
| 可打印 | `Printer` | `riPrinterLine` | `Print` | `PrinterIcon` |
| 可导出 | `Upload` | `riUploadLine` | `Upload` | `ArrowUpTrayIcon` |
| 可导入 | `Download` | `riDownloadLine` | `Download` | `ArrowDownTrayIcon` |
| 可搜索 | `Search` | `riSearchLine` | `Search` | `MagnifyingGlassIcon` |
| 可全屏 | `Maximize` | `riFullscreenLine` | `FullScreen` | `ArrowsPointingOutIcon` |
| 可折叠 | `ChevronDown / ChevronUp` | `riArrowDownSLine / riArrowUpSLine` | `Down / Up` | `ChevronDownIcon / ChevronUpIcon` |
| 可拖拽 | `GripVertical` | `riDraggable` | `Move` | `Bars3Icon` |
| 可调整 | `SlidersHorizontal` | `riSlidersLine` | `Adjust` | `AdjustmentsHorizontalIcon` |
| 可配置 | `Settings` | `riSettingsLine` | `Config` | `Cog6ToothIcon` |
| 可自定义 | `Palette` | `riPaletteLine` | `Platte` | `SwatchIcon` |
| 可预览 | `Eye` | `riEyeLine` | `Eye` | `EyeIcon` |
| 可协作 | `Users` | `riTeamLine` | `EveryUser` | `UsersIcon` |
| 可版本控制 | `GitBranch` | `riGitBranchLine` | `Branch` | `CodeBranchIcon` |
| 可回滚 | `RotateCcw` | `riHistoryLine` | `Return` | `ArrowUturnLeftIcon` |
| 可备份 | `Save` | `riSaveLine` | `Save` | `DocumentArrowDownIcon` |
| 可发布 | `Send` | `riSendPlaneLine` | `Send` | `PaperAirplaneIcon` |
| 可部署 | `Rocket` | `riRocketLine` | `Rocket` | `RocketLaunchIcon` |
| 可上线 | `Globe` | `riEarthLine` | `Earth` | `GlobeAltIcon` |
| 可下线 | `Power` | `riShutDownLine` | `Power` | `PowerIcon` |
| 可重启 | `RefreshCw` | `riRefreshLine` | `Refresh` | `ArrowPathIcon` |
| 可停止 | `Square` | `riStopLine` | `Stop` | `StopIcon` |
| 可启动 | `Play` | `riPlayLine` | `Play` | `PlayIcon` |
| 可暂停 | `Pause` | `riPauseLine` | `Pause` | `PauseIcon` |
| 可继续 | `Play` | `riPlayLine` | `Play` | `PlayIcon` |
| 可跳过 | `SkipForward` | `riSkipForwardLine` | `GoEnd` | `ForwardIcon` |
| 可返回 | `SkipBack` | `riSkipBackLine` | `GoStart` | `BackwardIcon` |
| 可循环 | `Repeat` | `riRepeatLine` | `Cycle` | `ArrowPathIcon` |
| 可随机 | `Shuffle` | `riShuffleLine` | `Shuffle` | `ArrowsRightLeftIcon` |
| 可静音 | `VolumeX` | `riVolumeMuteLine` | `VolumeMute` | `SpeakerXMarkIcon` |
| 可取消静音 | `Volume2` | `riVolumeUpLine` | `VolumeNotice` | `SpeakerWaveIcon` |
| 可录制 | `Circle` | `riRecordCircleLine` | `Round` | `CircleIcon` |
| 可截屏 | `Camera` | `riScreenshotLine` | `Camera` | `CameraIcon` |
| 可录屏 | `Video` | `riVideoLine` | `Video` | `VideoCameraIcon` |
| 可直播 | `Radio` | `riLiveLine / riLiveFill` | `Broadcast` | `SignalIcon` |
| 可预约 | `CalendarPlus` | `riCalendarAddLine` | `Calendar` | `CalendarIcon` |
| 可提醒 | `Bell` | `riNotificationLine` | `Remind` | `BellIcon` |
| 可订阅 | `Rss` | `riRssLine / riRssFill` | `Rss` | `RssIcon` |
| 可收藏 | `Star` | `riStarLine / riStarFill` | `Star` | `StarIcon` |
| 可点赞 | `ThumbsUp` | `riThumbUpLine / riThumbUpFill` | `Good` | `HandThumbUpIcon` |
| 可点踩 | `ThumbsDown` | `riThumbDownLine / riThumbDownFill` | `Bad` | `HandThumbDownIcon` |
| 可举报 | `Flag` | `riFlagLine` | `Flag` | `FlagIcon` |
| 可屏蔽 | `Ban` | `riForbidLine` | `Forbid` | `NoSymbolIcon` |
| 可拉黑 | `UserX` | `riUserUnfollowLine` | `ReduceUser` | `UserMinusIcon` |
| 可关注 | `UserPlus` | `riUserAddLine` | `AddUser` | `UserPlusIcon` |
| 可私信 | `MessageCircle` | `riMessageLine` | `Message` | `ChatBubbleLeftIcon` |
| 可@ | `AtSign` | `riAtLine` | `AtSign` | `AtSymbolIcon` |
| 可话题 | `Hash` | `riHashtag` | `Hashtag` | `HashtagIcon` |
| 可热搜 | `TrendingUp` | `riFireLine` | `Fire` | `ArrowTrendingUpIcon` |
| 可推荐 | `Sparkles` | `riSparklingLine` | `Idea` | `SparklesIcon` |
| 可精选 | `Star` | `riStarLine` | `Star` | `StarIcon` |
| 可置顶 | `Pin` | `riPushpinLine` | `Pin` | `MapPinIcon` |
| 可精华 | `Gem` | `riVipDiamondLine` | `Diamond` | `DiamondIcon` |
| 可官方 | `BadgeCheck` | `riVerifiedBadgeLine / riVerifiedBadgeFill` | `Correct` | `CheckBadgeIcon` |
| 可认证 | `BadgeCheck` | `riVerifiedBadgeLine` | `Correct` | `CheckBadgeIcon` |
| 可企业 | `Building2` | `riBuildingLine` | `Building` | `BuildingOfficeIcon` |
| 可个人 | `User` | `riUserLine` | `User` | `UserIcon` |
| 可团队 | `Users` | `riTeamLine` | `EveryUser` | `UsersIcon` |
| 可组织 | `Sitemap` | `riOrganizationChart` | `ChartPie` | `BuildingOfficeIcon` |
| 可项目 | `Folder` | `riFolderLine` | `Folder` | `FolderIcon` |
| 可任务 | `CheckSquare` | `riTaskLine` | `CheckOne` | `CheckCircleIcon` |
| 可需求 | `FileText` | `riFileListLine` | `Notes` | `DocumentTextIcon` |
| 可缺陷 | `Bug` | `riBugLine / riBugFill` | `Bug` | `BugAntIcon` |
| 可测试 | `FlaskConical` | `riFlaskLine` | `Experiment` | `BeakerIcon` |
| 可运维 | `Wrench` | `riToolsLine` | `Tool` | `WrenchIcon` |
| 可监控 | `Activity` | `riPulseLine` | `ActivitySource` | `ActivityIcon` |
| 可告警 | `BellRing` | `riAlarmWarningLine / riAlarmWarningFill` | `Alarm` | `BellAlertIcon` |
| 可日志 | `ScrollText` | `riFileListLine / riFileListFill` | `Log` | `DocumentTextIcon` |
| 可审计 | `ClipboardCheck` | `riAuditLine` | `Audit` | `ClipboardDocumentCheckIcon` |
| 可安全 | `ShieldCheck` | `riShieldCheckLine / riShieldCheckFill` | `Protect` | `ShieldCheckIcon` |
| 可扩容 | `TrendingUp` | `riArrowUpLine` | `Up` | `ArrowTrendingUpIcon` |
| 可缩容 | `TrendingDown` | `riArrowDownLine` | `Down` | `ArrowTrendingDownIcon` |
| 可优化 | `Zap` | `riFlashlightLine` | `Lightning` | `BoltIcon` |
| 可重构 | `GitBranch` | `riGitBranchLine` | `Branch` | `CodeBranchIcon` |
| 可升级 | `ArrowUpCircle` | `riArrowUpCircleLine` | `UpOne` | `ArrowUpCircleIcon` |
| 可降级 | `ArrowDownCircle` | `riArrowDownCircleLine` | `DownOne` | `ArrowDownCircleIcon` |
| 可灰度 | `Layers` | `riStackLine` | `Layers` | `Square3Stack3DIcon` |
| 可蓝绿 | `GitMerge` | `riGitMergeLine` | `Merge` | `CodeBracketIcon` |
| 可 A/B 测试 | `Split` | `riSplitCellsHorizontal` | `Split` | `ArrowsRightLeftIcon` |
| 可流量 | `Activity` | `riPulseLine` | `ActivitySource` | `ActivityIcon` |
| 可负载均衡 | `Scale` | `riScalesLine` | `Balance` | `ScaleIcon` |
| 可缓存 | `Database` | `riDatabaseLine` | `Database` | `CircleStackIcon` |
| 可 CDN | `Globe` | `riEarthLine` | `Earth` | `GlobeAltIcon` |
| 可 DNS | `Network` | `riGlobalLine` | `Global` | `GlobeAltIcon` |
| 可 SSL | `Lock` | `riLockLine` | `Lock` | `LockClosedIcon` |
| 可 HTTPS | `ShieldCheck` | `riShieldCheckLine` | `Protect` | `ShieldCheckIcon` |
| 可防火墙 | `Shield` | `riShieldLine` | `Protect` | `ShieldIcon` |
| 可 VPN | `Globe` | `riEarthLine` | `Earth` | `GlobeAltIcon` |
| 可 API | `Plug` | `riPlugLine` | `Api` | `PuzzlePieceIcon` |
| 可 WebSocket | `Radio` | `riBroadcastLine` | `Broadcast` | `SignalIcon` |
| 可 GraphQL | `GitBranch` | `riGitBranchLine` | `Branch` | `CodeBranchIcon` |
| 可 REST | `Server` | `riServerLine` | `Server` | `ServerIcon` |
| 可 gRPC | `Zap` | `riFlashlightLine` | `Lightning` | `BoltIcon` |
| 可微服务 | `Boxes` | `riStackLine` | `Layers` | `Squares2X2Icon` |
| 可容器 | `Container` | `riBoxLine` | `Box` | `CubeIcon` |
| 可 Kubernetes | `Ship` | `riShipLine` | `Ship` | `TruckIcon` |
| 可 Docker | `Container` | `riBoxLine` | `Box` | `CubeIcon` |
| 可 CI/CD | `Repeat` | `riRepeatLine` | `Cycle` | `ArrowPathIcon` |
| 可流水线 | `GitCommit` | `riGitCommitLine` | `Commit` | `CodeBracketIcon` |
| 可构建 | `Hammer` | `riHammerLine` | `Repair` | `WrenchIcon` |
| 可测试 | `FlaskConical` | `riFlaskLine` | `Experiment` | `BeakerIcon` |
| 可部署 | `Rocket` | `riRocketLine` | `Rocket` | `RocketLaunchIcon` |
| 可发布 | `Send` | `riSendPlaneLine` | `Send` | `PaperAirplaneIcon` |
| 可回滚 | `RotateCcw` | `riHistoryLine` | `Return` | `ArrowUturnLeftIcon` |
| 可热修复 | `Wrench` | `riToolsLine` | `Tool` | `WrenchIcon` |
| 可 feature flag | `Flag` | `riFlagLine` | `Flag` | `FlagIcon` |
| 可环境 | `Globe` | `riEarthLine` | `Earth` | `GlobeAltIcon` |
| 可生产环境 | `Server` | `riServerLine` | `Server` | `ServerIcon` |
| 可测试环境 | `FlaskConical` | `riFlaskLine` | `Experiment` | `BeakerIcon` |
| 可开发环境 | `Code` | `riCodeLine` | `Code` | `CodeBracketIcon` |
| 可预发布 | `Rocket` | `riRocketLine` | `Rocket` | `RocketLaunchIcon` |
| 可沙箱 | `Sandbox` | `riBoxLine` | `Box` | `CubeIcon` |
| 可 staging | `Layers` | `riStackLine` | `Layers` | `Square3Stack3DIcon` |
| 可生产 | `CheckCircle2` | `riCheckLine` | `Check` | `CheckCircleIcon` |
| 可灾备 | `Shield` | `riShieldLine` | `Protect` | `ShieldIcon` |
| 可高可用 | `ShieldCheck` | `riShieldCheckLine` | `Protect` | `ShieldCheckIcon` |
| 可容灾 | `RotateCcw` | `riHistoryLine` | `Return` | `ArrowUturnLeftIcon` |
| 可故障转移 | `Shuffle` | `riShuffleLine` | `Shuffle` | `ArrowsRightLeftIcon` |
| 可限流 | `Gauge` | `riSpeedLine` | `Speed` | `GaugeIcon` |
| 可熔断 | `Ban` | `riForbidLine` | `Forbid` | `NoSymbolIcon` |
| 可降级 | `TrendingDown` | `riArrowDownLine` | `Down` | `ArrowTrendingDownIcon` |
| 可超时 | `Clock` | `riTimeLine` | `Time` | `ClockIcon` |
| 可重试 | `Repeat` | `riRepeatLine` | `Cycle` | `ArrowPathIcon` |
| 可幂等 | `Infinity` | `riInfinityLine` | `Infinite` | `InfinityIcon` |
| 可追溯 | `GitBranch` | `riGitBranchLine` | `Branch` | `CodeBranchIcon` |
| 可合规 | `ShieldCheck` | `riShieldCheckLine` | `Protect` | `ShieldCheckIcon` |
| 可隐私 | `Lock` | `riLockLine` | `Lock` | `LockClosedIcon` |
| 可密码 | `KeyRound` | `riKeyLine / riKeyFill` | `Key` | `KeyIcon` |
| 可 MFA | `ShieldCheck` | `riShieldCheckLine` | `Protect` | `ShieldCheckIcon` |
| 可 SSO | `Globe` | `riEarthLine` | `Earth` | `GlobeAltIcon` |
| 可 OAuth | `Lock` | `riLockLine` | `Lock` | `LockClosedIcon` |
| 可 JWT | `Key` | `riKeyLine` | `Key` | `KeyIcon` |
| 可 session | `Clock` | `riTimeLine` | `Time` | `ClockIcon` |
| 可 cookie | `Cookie` | `riCookieLine` | `Cookie` | `CircleStackIcon` |
| 可 token | `Key` | `riKeyLine` | `Key` | `KeyIcon` |
| 可 refresh | `RefreshCw` | `riRefreshLine` | `Refresh` | `ArrowPathIcon` |
| 可 revoke | `Ban` | `riForbidLine` | `Forbid` | `NoSymbolIcon` |
| 可 expire | `Clock` | `riTimeLine` | `Time` | `ClockIcon` |
| 可 renew | `RotateCcw` | `riHistoryLine` | `Return` | `ArrowUturnLeftIcon` |
| 可 validate | `CheckCircle2` | `riCheckLine` | `Check` | `CheckCircleIcon` |
| 可 verify | `BadgeCheck` | `riVerifiedBadgeLine` | `Correct` | `CheckBadgeIcon` |
| 可 sign | `FileSignature` | `riFileEditLine` | `FileEditing` | `DocumentTextIcon` |
| 可 encrypt | `Lock` | `riLockLine` | `Lock` | `LockClosedIcon` |
| 可 decrypt | `Unlock` | `riLockUnlockLine` | `Unlock` | `LockOpenIcon` |
| 可 hash | `Hash` | `riHashtag` | `Hashtag` | `HashtagIcon` |
| 可 HMAC | `Key` | `riKeyLine` | `Key` | `KeyIcon` |
| 可 RSA | `Key` | `riKeyLine` | `Key` | `KeyIcon` |
| 可 AES | `Lock` | `riLockLine` | `Lock` | `LockClosedIcon` |
| 可 TLS | `Shield` | `riShieldLine` | `Protect` | `ShieldIcon` |
| 可 certificate | `Award` | `riAwardLine` | `Badge` | `TrophyIcon` |
| 可 CA | `Building2` | `riBuildingLine` | `Building` | `BuildingOfficeIcon` |
| 可 CRL | `Ban` | `riForbidLine` | `Forbid` | `NoSymbolIcon` |
| 可 OCSP | `Activity` | `riPulseLine` | `ActivitySource` | `ActivityIcon` |
| 可 PKI | `Key` | `riKeyLine` | `Key` | `KeyIcon` |
| 可 keystore | `Database` | `riDatabaseLine` | `Database` | `CircleStackIcon` |
| 可 truststore | `ShieldCheck` | `riShieldCheckLine` | `Protect` | `ShieldCheckIcon` |
| 可 root CA | `Crown` | `riVipCrownLine` | `Crown` | `CrownIcon` |
| 可 intermediate CA | `Award` | `riAwardLine` | `Badge` | `TrophyIcon` |
| 可 leaf certificate | `FileCheck` | `riFileCheckLine` | `FileSuccess` | `DocumentCheckIcon` |
| 可 self-signed | `PenTool` | `riPenNibLine` | `Write` | `PencilIcon` |
| 可 wildcard | `Asterisk` | `riAsterisk` | `Asterisk` | `SparklesIcon` |
| 可 SAN | `List` | `riListCheck` | `List` | `ListBulletIcon` |
| 可 SNI | `Server` | `riServerLine` | `Server` | `ServerIcon` |
| 可 ALPN | `ArrowUpDown` | `riArrowUpDownLine` | `Sort` | `ArrowsUpDownIcon` |
| 可 mTLS | `ShieldCheck` | `riShieldCheckLine` | `Protect` | `ShieldCheckIcon` |
| 可 DANE | `Shield` | `riShieldLine` | `Protect` | `ShieldIcon` |
| 可 CAA | `Flag` | `riFlagLine` | `Flag` | `FlagIcon` |
| 可 DNSSEC | `ShieldCheck` | `riShieldCheckLine` | `Protect` | `ShieldCheckIcon` |
| 可 DoH | `Globe` | `riEarthLine` | `Earth` | `GlobeAltIcon` |
| 可 DoT | `Lock` | `riLockLine` | `Lock` | `LockClosedIcon` |
| 可 ECH | `EyeOff` | `riEyeOffLine` | `Hide` | `EyeSlashIcon` |
| 可 ESNI | `EyeOff` | `riEyeOffLine` | `Hide` | `EyeSlashIcon` |
| 可 HSTS | `Shield` | `riShieldLine` | `Protect` | `ShieldIcon` |
| 可 CSP | `Shield` | `riShieldLine` | `Protect` | `ShieldIcon` |
| 可 CORS | `Globe` | `riEarthLine` | `Earth` | `GlobeAltIcon` |
| 可 SOP | `Shield` | `riShieldLine` | `Protect` | `ShieldIcon` |
| 可 CSRF | `Shield` | `riShieldLine` | `Protect` | `ShieldIcon` |
| 可 XSS | `Shield` | `riShieldLine` | `Protect` | `ShieldIcon` |
| 可 SQL 注入 | `Shield` | `riShieldLine` | `Protect` | `ShieldIcon` |
| 可 DDoS | `Shield` | `riShieldLine` | `Protect` | `ShieldIcon` |
| 可 WAF | `Shield` | `riShieldLine` | `Protect` | `ShieldIcon` |
| 可 IDS | `Eye` | `riEyeLine` | `Eye` | `EyeIcon` |
| 可 IPS | `Shield` | `riShieldLine` | `Protect` | `ShieldIcon` |
| 可 SIEM | `Activity` | `riPulseLine` | `ActivitySource` | `ActivityIcon` |
| 可 SOAR | `Zap` | `riFlashlightLine` | `Lightning` | `BoltIcon` |
| 可 XDR | `Eye` | `riEyeLine` | `Eye` | `EyeIcon` |
| 可 EDR | `Shield` | `riShieldLine` | `Protect` | `ShieldIcon` |
| 可 MDR | `Headphones` | `riCustomerServiceLine` | `Headset` | `HeadphonesIcon` |
| 可 NDR | `Network` | `riGlobalLine` | `Global` | `GlobeAltIcon` |
| 可 UEBA | `Users` | `riTeamLine` | `EveryUser` | `UsersIcon` |
| 可 IAM | `UserCog` | `riUserSettingsLine` | `PersonalCollection` | `UserCircleIcon` |
| 可 RBAC | `Users` | `riTeamLine` | `EveryUser` | `UsersIcon` |
| 可 ABAC | `Users` | `riTeamLine` | `EveryUser` | `UsersIcon` |
| 可 PBAC | `Users` | `riTeamLine` | `EveryUser` | `UsersIcon` |
| 可 ACL | `Shield` | `riShieldLine` | `Protect` | `ShieldIcon` |
| 可 DAC | `User` | `riUserLine` | `User` | `UserIcon` |
| 可 MAC | `Shield` | `riShieldLine` | `Protect` | `ShieldIcon` |
| 可零信任 | `ShieldCheck` | `riShieldCheckLine` | `Protect` | `ShieldCheckIcon` |
| 可最小权限 | `Lock` | `riLockLine` | `Lock` | `LockClosedIcon` |
| 可职责分离 | `Users` | `riTeamLine` | `EveryUser` | `UsersIcon` |
| 可需要知道 | `Eye` | `riEyeLine` | `Eye` | `EyeIcon` |
| 可深度防御 | `Shield` | `riShieldLine` | `Protect` | `ShieldIcon` |
| 可安全开发生命周期 | `ShieldCheck` | `riShieldCheckLine` | `Protect` | `ShieldCheckIcon` |
| 可威胁建模 | `Brain` | `riMindMap` | `MindMap` | `LightBulbIcon` |
| 可漏洞扫描 | `Search` | `riSearchLine` | `Search` | `MagnifyingGlassIcon` |
| 可渗透测试 | `Zap` | `riFlashlightLine` | `Lightning` | `BoltIcon` |
| 可红队 | `Flame` | `riFireLine` | `Fire` | `FireIcon` |
| 可蓝队 | `Shield` | `riShieldLine` | `Protect` | `ShieldIcon` |
| 可紫队 | `GitMerge` | `riGitMergeLine` | `Merge` | `CodeBracketIcon` |
| 可安全运营 | `Activity` | `riPulseLine` | `ActivitySource` | `ActivityIcon` |
| 可应急响应 | `Zap` | `riFlashlightLine` | `Lightning` | `BoltIcon` |
| 可取证 | `Search` | `riSearchLine` | `Search` | `MagnifyingGlassIcon` |
| 可溯源 | `GitBranch` | `riGitBranchLine` | `Branch` | `CodeBranchIcon` |
| 可态势感知 | `Eye` | `riEyeLine` | `Eye` | `EyeIcon` |
| 可情报 | `Lightbulb` | `riLightbulbLine` | `Lamp` | `LightBulbIcon` |
| 可狩猎 | `Target` | `riFocusLine` | `Aim` | `TargetIcon` |
| 可欺骗 | `Mask` | `riGhostLine` | `Ghost` | `FaceSmileIcon` |
| 可蜜罐 | `Box` | `riBoxLine` | `Box` | `CubeIcon` |
| 可沙箱 | `Sandbox` | `riBoxLine` | `Box` | `CubeIcon` |
| 可隔离 | `Lock` | `riLockLine` | `Lock` | `LockClosedIcon` |
| 可清除 | `Trash2` | `riDeleteBinLine` | `Delete` | `TrashIcon` |
| 可恢复 | `RotateCcw` | `riHistoryLine` | `Return` | `ArrowUturnLeftIcon` |
| 可重建 | `Wrench` | `riToolsLine` | `Tool` | `WrenchIcon` |
如果语义模糊，模型应优先从该图标库的官方列表中选择一个最贴合的，并简要注释选择的理由（如 "使用 MagnifyingGlassIcon 表示搜索"）。

## 第四步：风格一致性

- 同一页面或组件内，必须统一主题风格。例如全部使用 IconPark 的 outline 或全部 Heroicons 的 solid。
- 不要混用两个库，除非项目本身就是混用的历史现状。
- 颜色、大小通过 `className` 或 `theme`/`fill` 属性统一控制，模型应保证所有图标尺寸一致（如 `size="24"` 或 `className="w-5 h-5"`）。

## 违反处理

如果模型已经开始手写 SVG 或使用 emoji 充当图标，需立即停止并重写，替换为上述图标库的官方图标。重写时保留原有功能的交互逻辑，只替换图标部分。

## 补充说明

- 如果用户明确要求自定义 SVG 图标或设计专属图标，此技能不生效，遵从用户指令。
- 当模型无法确定最合适的图标名时，可以列出 2-3 个候选供用户确认，但必须来自已选定的图标库。

## 兼容工具

- **Claude Code**: 放入 `.claude/skills/` 并使用 `/icon-library-selection` 激活
- **Codex / OpenCode**: 放入 `.skills/` 目录自动加载
- **Cursor**: 作为 `.cursorrules` 或 `.cursor/skills/` 下的规则文件使用
- **其他支持 Skills/Rules 的工具同理**