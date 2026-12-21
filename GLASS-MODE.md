# 真透明玻璃模式（用户玻璃配方）

基于 ldjx7/multi-agent-account-manager 0.9.8（Apache-2.0，LICENSE 与原作者声明保留）。
原有 Liquid Glass 浓度高（浅色 surface 55% 不透明）、模糊 28px，偏毛玻璃；
本改动换成用户参数文件的真透明配方，并加设置开关可自调。

## 设置入口

设置 → 外观 → 玻璃模式（开关，默认开）+ 四个滑杆，即时生效、自动保存
（localStorage `maam_appearance_v1`，跟随项目现有外观存储）：

| 参数 | 范围 | 默认 | CSS 变量 |
| --- | --- | --- | --- |
| 高光强度 | 0–100% | 28% | `--glass-hi`（强高光 `--glass-hi-strong=min(100,hi*2)`） |
| 模糊程度 | 0–24px | 2.2px | `--glass-blur` |
| 玻璃浓度 | 0–60% | 4% | `--glass-opacity` |
| 圆角缩放 | 50–150% | 100% | `--corner-scale`（圆角 `calc(22px*scale)`） |

开关关 = 恢复原外观。旧存档（无 glassMode 字段）首次加载走新默认，不沿用旧 28px 模糊。

## 材质配方（参数文件为准）

- 浅色 token：surface `color-mix(#376bd8 2%,#eef0f5)`、text `#18212e`、line `#e1e6ee`、muted `#6c7a8d`、bg `color-mix(#376bd8 3%,#eef0f4)`
- 深色 token：surface `color-mix(#9dbbff 3%,#302e3a)`、text `#e9eef6`、line `#2b3542`、muted `#93a1b4`、bg `color-mix(#9dbbff 3%,#24232c)`
- 表面：`background: color-mix(surface var(--glass-opacity), transparent)`；
  `border: 1px solid color-mix(text 9%, transparent)`；
  `backdrop-filter: blur(var(--glass-blur)) saturate(.85)`；
  `box-shadow: inset 0 1px 0 rgba(255,255,255,var(--glass-hi)), 0 10px 26px rgba(8,14,24,.12)`
- `::after` 四边 1.5px 内高光（上 hi-strong→hi，左/右/下 hi）
- 背景三团径向光晕（蓝/紫/青）fixed；原 lg-blobs 在玻璃模式下隐藏
- 套用表面：桌面侧栏/中栏/舞台/社交栏/顶栏/分屏卡/弹窗/菜单、移动端标签栏/列头、胶囊按钮
- 弹窗为可读性在浓度基础上 +26%，仍透

## 改动文件

- `src/types.ts`：AppearanceConfig 增加 glassMode/glassHi/glassOpacity/cornerScale
- `src/main.ts`：默认值、存档加载/迁移、applyAppearance 写 CSS 变量与 `data-glass-mode`、设置页开关+滑杆及事件
- `src/styles.css`：文件末尾追加 `:root[data-glass-mode="true"]` 玻璃模式样式块

## 构建结果

- 前端：`npm ci` + `npm run build`（tsc && vite build）通过。
- Android APK：工具链已补装到 ~/workspace/dev/（Rust stable + aarch64-linux-android target、Go 1.25.5、NDK 28.2.13676358、SDK platform/build-tools 36）；`tauri android init` 成功，Rust 主 crate debug 编译完成（352+ 依赖，.so 已生成并链入 jniLibs）。
  最后卡在 Gradle 打包：本机沙箱会终止 Gradle fork 的 daemon JVM（Gradle 9.6.1 与本地 8.9 空项目均复现 `Could not dispatch a message to the daemon`，daemon 日志显示收到终止信号），APK 未能组装。换正常开发机/CI 执行 `npm run tauri -- android build --debug --apk --target aarch64` 即可出包（仓库 release.yml 即此流程）。

## 第二批（本地已改，未推送/未构建，等用户攒齐意见）

2026-12-21 用户真机反馈后攒的修改，用户明确说先不要着急构建：

- 移动端真透明补全：`.mobile-bottom-nav` 与移动端卡片（me-section/me-profile-card/qq-section/account-row/composer-input-box/mobile-quick-menu/wx-mob-chat-header）套玻璃材质，覆盖原实色混合。
- 折射强度：新增设置滑杆 0–200，默认 158，存 `glassRefraction`；运行时生成位移图（中心中性、边缘偏转）+ SVG `feDisplacementMap` 透镜滤镜 `#maam-glass-lens`，挂在移动端底栏、标签栏、胶囊分段按钮的 backdrop-filter 上（`@supports` 守卫，不支持时退回普通模糊）。折射为 0 时关闭。
- 独立包名与原版共存：`identifier` 改为 `com.suhan.accountmanager.glass`，`productName` 改为「叠号玻璃版」；CI 的 `tauri android init` 会据此生成 applicationId。插件 FileProvider authority 用 `${applicationId}` 占位，不与原版冲突；Kotlin 包名保持原样不影响共存。数据与原版互不干扰，需重新登录账号。
- 验证：`npx tsc --noEmit` 通过。未推送（推送会触发自动构建）、未构建 APK。

## 第三批（本地已改，未推送/未构建，等用户攒齐意见）

- 悬浮玻璃胶囊底栏：左右留边 14px、bottom 12px+safe-area、高 68px（横屏矮屏 60px）、圆角 `24px*--corner-scale`，悬浮于内容上；内容列表底部 padding 加大到 96px+safe-area 防遮挡。玻璃模式套 `--glass` 变量真透明配方，非玻璃模式用半透明表面+18px blur。选中项为玻璃高亮胶囊（liquid lens 滑动层，圆角 `18px*--corner-scale`）。
- 折射按 Veyra dock 重调：SDF 圆角矩形 + circleMap 边缘剖面，只在距边缘 depth=18px 带内位移、中心不位移；按底栏/选中胶囊实际尺寸用 canvas 生成位移贴图（feImage+feDisplacementMap 两个滤镜 `#maam-glass-lens-dock` / `#maam-glass-lens-pill`），滑杆 refract 默认 158、ratio=refract/158（上限 200/158），scale=-2*push*ratio（push=14，边缘最大位移约 14*ratio px），拖动实时更新 scale、尺寸变化（render/resize）重生成贴图；不支持 `backdrop-filter: url()` 时回退普通 blur。原挂在标签栏/分段胶囊上的折射已撤下，只挂底栏与选中胶囊。
- 检查更新改走用户仓库 `1760979468/multi-agent-account-manager`（latest.json / GitHub API / releases 页三处地址）；仓库无 Release 时 API 返回 404，走已有友好分支返回「暂无更新：当前仓库尚未发布任何 GitHub Release 版本。」，不报错。注意：更新包必须与本机同包名 `com.suhan.accountmanager.glass`、同 debug 签名，否则 Android 无法覆盖安装；CI 需在该仓库发布 Release 并附 APK（及 latest.json，如走清单更新），检查更新才能拿到新版本。
- 联系人页去掉「我的群聊」与各服务商分组头后面的 +，只留右上角 +（其菜单含发起群聊、新增各服务商账号、API/CLI 成员、同步）；空状态文案改指右上角 +。自定义站点的删除（垃圾桶）按钮保留。
- 底栏右下角「我」改名「设置」，该页标题同步改（均 `tHtml("设置")`，英文词条已有 Settings）。
- 弹窗打开/点外关闭过渡放慢到 300ms：淡入淡出+轻微缩放（scale 0.97、translateY 10px），移动端底部抽屉上滑同步 300ms，图片查看器关闭同步；`main.ts` 关闭延时 setTimeout 由 190 改为 300 与 CSS 一致。

## 下一版更新内容（未发布，构建时自动写入 Release 与 latest.json）

<!-- release-notes:start -->
### 本次更新

- 应用名称改回「叠号」（包名不变，可覆盖更新）
- 消息页左右滑动切换分组改为渐变流畅过渡；搜索框移到分组上方；分组长按可自由拖动排序，去掉蓝色长按框；齿轮按钮上移到右上角，原 + 号去掉
- 消息页单聊/群聊卡片跟随玻璃模式，昵称高度对齐；群聊返回不再残留蓝色高亮
- 底栏「联系人」改名「伙伴」并换机器人图标，「设置」换齿轮图标；悬浮元素改胶囊形，选中背景改真透明玻璃
- 新增账号菜单补齐 Instinct、Grok 图标；单聊顶栏中间改服务商真图标（昵称在图标下方）
- 外观主题只放外观设置（主题/强调色/玻璃/背景图），与应用设置分开
- 背景图：去掉自带模糊与遮罩方框，模糊只由滑杆控制（默认 0）；修复加背景图后设置页划不动
- 群聊整页进入，顶栏贴近状态栏且颜色一致；+ 面板改半透模糊玻璃，发送/+ 按钮玻璃化
- 输入栏真悬浮，消息内容可滚到其下方透过玻璃透出
- 查看图片：从缩略图平滑放大不闪烁，背景真透明可看到聊天界面，支持左右切换与下滑退出
- 折射严格按 Veyra 官方参数（默认 158），底栏四边弧度弯折
- 发布 Release 与 App 内更新带本次更新内容
<!-- release-notes:end -->

> 维护约定：每次发版前更新上面标记之间的条目；workflow 发布时自动提取写入
> `gh release create --notes-file` 与 `latest.json` 的 `notes` 字段。
