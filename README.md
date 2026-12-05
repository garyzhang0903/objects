# 续费管家 · 完整工程

会员 / 网站订阅的循环续费提醒 App。Google Material 3 风格，Kotlin + View 单 Activity，**不联网、不常驻后台**，只在到期时刻靠 AlarmManager 唤醒一次。

## 功能
- 订阅：名称、金额、分类、周期（每 N 周 / 月 / 天，从锚点日期起算，月底自动收窄）
- 提醒：提前 N 天 + 指定时间，本地通知（可用系统闹钟精确触发），通知上直接「已续费 / 放弃」
- 逾期：到期未处理的记一笔 `overdue`，最多连续 7 天每天再催一次；记录页可就地标记「已续费 / 不再续」
- 记录：按季度汇总 + 按月分组的缴费台账，逾期条目置顶待处理
- 设置：默认提醒时间、默认提前量、逾期每日提醒、精确闹钟入口、导出 JSON 备份
- 深色模式跟随系统；首启带一份演示数据（设置 → 清除所有记录 可清掉）

## 目录
```
settings.gradle.kts / build.gradle.kts / gradle.properties
app/build.gradle.kts
app/proguard-rules.pro
app/src/main/AndroidManifest.xml
app/src/main/java/com/dsh/renewal/
  MainActivity.kt   导航 + 权限 + 演示数据（Seed）
  UI.kt             全部界面：纯代码搭 View（订阅/详情/记录/设置/新增编辑对话框）
  Cycle.kt          周期计算（锚点、月底收窄、下次提醒、标签、金额格式）、Prefs
  Db.kt             SQLite（subs / records），JSON 导出
  Reminder.kt       AlarmManager 排程、通知渠道与动作、开机/时区变化重排
app/src/main/res/
  values/values-night/themes.xml colors.xml strings.xml
  layout/activity_main.xml dialog_add.xml
  drawable/ menu/ xml/ mipmap-anydpi-v26/
```

## 怎么编
1. 装 Android Studio（最新版），`File → Open` 选本目录，等 Gradle Sync。
2. `Build → Build App Bundle(s) / APK(s) → Build APK(s)`；产物在 `app/build/outputs/apk/debug/app-debug.apk`。
   命令行：`./gradlew assembleDebug`（首次要先 `gradle wrapper` 或直接用 Studio 的 Gradle）。
3. 装到手机：`adb install -r app-debug.apk`，或把 apk 拷进手机点安装（需允许「安装未知来源」）。

配置：`compileSdk/targetSdk = 36`（Android 16）、`minSdk = 24`、JDK 17、AGP 8.7.3 + Kotlin 2.0.21 + Material 1.12.0。
要在 Android Studio 里用 API 37（Android 17，当前还是预览/新发布渠道），把 `build.gradle.kts` 里 `compileSdk`/`targetSdk` 改成 37，AGP 升到最新版即可；代码没有用任何 37 独占 API，升上去不用改。

## 已自查（静态核对，未在本机跑通编译）
- 资源交叉检查：代码里用到的 string / drawable / layout / menu / color / style / id 全部存在，夜间色板与日间一一对应
- 语法粗检：5 个 Kotlin 文件括号平衡；无 `@font/`、`prefixText` 等不存在的系统属性
- 兼容性：`PendingIntent` 全部声明 `FLAG_IMMUTABLE`；通知渠道 API 26+ 判断；`POST_NOTIFICATIONS` 运行时申请；
  精确闹钟走「用户在设置里允许 → 否则降级为 setAndAllowWhileIdle」；开机 / 时区变化 / 换装后自动重排闹钟
- 本机没能完整构建的原因：手机 proot 环境里 Google SDK 下载反复断流（非代码问题）

## 编译时可能碰到的零星问题
- **`Unresolved reference 'R'`**（多数行）：一般是资源还没生成就编 Kotlin —— Studio 里先 `Build → Clean Project` 再编；
  若只报在 `MR.attr.xxx` 上，确认依赖 `com.google.android.material:material:1.12.0` 已同步成功
- **`Widget.Material3.BottomNavigationView.ActiveIndicator` 找不到**：旧版 material 库没有，改成 `parent=""` 或删掉这条样式
- **`MaterialSwitch` 找不到**：material 库低于 1.9，升到 1.12.0
- 想上 API 37（Android 17）：只改 `compileSdk`/`targetSdk` 和 AGP 版本，代码不用动
