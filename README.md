flowchart TD
    UI["用户 / UI / 悬浮窗"] --> APP["App 唯一进程宿主（含四大主业务注册）"]
    APP --> RT["公共运行层 runtime（调度 / 根租约 / 授权边界）"]

    subgraph B["主业务层（持有根租约）"]
      PM["私聊"]
      RG["收到的招呼"]
      DB["动态浏览"]
      NB["附近浏览"]
    end

    RT -->|调度与根租约| B

    subgraph T["公共事务层（子事务自治执行，结果归还直接父事务）"]
      CT["会话访问"]
      PT["资料访问"]
      PD["个人动态"]
      DT["动态详情"]
      MT["消息事务"]
      NAV["公共导航（含跨根导航提案）"]
      CT --> PT
      CT --> MT
      PT --> PD
      PD --> DT
    end

    PM --> CT
    RG --> CT
    DB --> DT
    NB --> PT
    T -.->|结果逐级归还直接父事务| B

    subgraph C["独立公共能力（按需调用，不直连底层通道）"]
      READ["阅读算法"]
      PARSE["消息解析"]
      INPUT["文字输入"]
      AI["AI 生成"]
      DATA["会话数据"]
      OCR["OCR 主程序"]
    end

    B & T --> C
    OCR --> IPC["OCR IPC 合同"] --> PL["独立 OCR 插件 APK"]

    B & T & INPUT -->|语义动作与导航提案| RT

    RT --> AC["无障碍统一入口"]
    RT --> G["手势唯一物理通道"]
    AC & G --> OS["Android 平台 / 目标应用"]

    AC -.->|窗口、节点、事件事实| RT
    G -.->|真实回执及物理排空| RT

    RT -.->|运行与事务事实汇总| APP
    AC -.->|平台事实| APP
    APP -.->|统一提交责任源事实| OBS["独立观测系统（不回授操作权）"]
    OBS -.->|宿主注入的独立只读取证| AC




# Acb Visual Inspector V2.1 — Node Visualization

基于原仓库 `https://github.com/ttiaogou/Acb` 的节点采集思路和已交付文件整理的独立 Android Studio 工程。当前版本聚焦于无障碍节点可视化，不包含 AI 回复或消息发送功能。

## 功能

- 用户主动开启 AccessibilityService。
- 必须指定一个目标应用包名；只采集该包名对应的当前窗口。
- 监听窗口变化并合并短时间内的连续事件，约 450ms 后采集快照。
- 读取 className、text、contentDescription、resource ID、屏幕坐标、父子路径、点击/编辑/滚动等属性。
- 通过 `isPassword` 或常见密码 `inputType` 识别的密码节点及其后代节点，其 text/contentDescription 不写入报告；只保留 password 标志和计数。
- 在可视化页面按层级展开/折叠节点，支持按文字、类型、资源 ID、路径搜索。
- 选择节点查看详细属性。
- 保存高亮请求，用户切回目标应用后由无障碍覆盖层显示约 2.2 秒边框。
- 节点报告只写入应用私有目录；用户主动选择文件位置时才导出 JSON。

## 打开工程

1. 安装 Android Studio，使用 JDK 17 或更高版本。
2. 在 Android Studio 选择 **Open**，打开本目录（包含根目录 `settings.gradle.kts` 的目录）。
3. Android Studio 首次同步时会下载 Android Gradle Plugin、Kotlin Gradle Plugin 和 Gradle 依赖。
4. 在 SDK Manager 安装 Android SDK Platform 36 和对应 Build Tools。
5. 运行 `app` 配置，将应用安装到测试设备。

项目配置：AGP 8.13.2、Kotlin Android Plugin 2.3.21、Gradle 8.13、compileSdk 36、minSdk 23、targetSdk 34、JVM 17。此交付未包含 Gradle Wrapper JAR；通过 Android Studio 打开并同步，或在本机安装 Gradle 8.13 后从项目根目录执行 `gradle :app:assembleDebug`。

## 使用

1. 启动应用，打开系统无障碍设置，启用“Acb 节点检测服务”。
2. 在主界面输入目标应用包名。例如陌陌：`com.immomo.momo`。
3. 点击“开始监测”。
4. 切换到目标应用的目标页面；窗口内容变化后自动生成本机快照。
5. 返回 Acb，点击“打开可视化节点树”。展开节点、搜索并选择目标节点。
6. 点击“保存高亮请求并切回目标应用”。随后从最近任务切回目标应用的同一页面；服务会在匹配包名出现时显示短暂红框。
7. 需要保存报告时，在主界面点击“导出 JSON 报告”，再使用系统文件选择器选择保存位置。

## 重要限制

- 只能读取目标应用实际向无障碍服务公开的节点。自绘画布、受保护窗口及未公开的文本无法被本工具恢复。
- 节点路径是某次快照中的树路径，不是跨页面/滚动持久化 ID。
- 高亮使用采集快照的屏幕坐标；如果目标应用布局发生变化或滚动，红框可能不再指向原节点。请在选中节点后尽快切回同一页面。
- 无障碍覆盖层和后台服务行为受 Android 版本、厂商系统和目标应用实现影响，必须在实际设备上验证。
- 工具默认不读取非目标应用；目标包名不能为空。
- 节点文本可能包含聊天、个人或其他敏感信息。报告保存在应用私有目录，导出前应检查内容；不要将报告上传到不可信位置。

## 构建状态

交付环境没有 Android SDK、Gradle 安装和 Android 真机，因而无法在此处完成 `assembleDebug` 或真机测试。该工程已完成文件结构和配置整合，但仍需在 Android Studio 中同步、编译和设备验证。不能将本包视为已通过编译或测试的 APK。

## 节点可视化交互（本次更新）

- 屏幕映射面板按设备屏幕长宽比缩放展示当前快照中的 `boundsInScreen`。
- 普通节点以灰蓝色边框表示，可点击节点以橙色边框表示，当前选中节点以红色边框表示。
- 点击节点树项目会同步选中屏幕映射矩形；点击映射矩形也会反向选中节点树项目。
- 新增“可点击 / 可编辑 / 可滚动”筛选；点击判断同时参考 `clickable` 和 actions 中的 `ACTION_CLICK`（id 16），不只依赖 `className`。
- 节点详情增加 `nodeKey`。该 key 仅在当前快照内唯一，不承诺跨快照稳定。
- 负坐标允许参与屏幕裁剪映射；无效矩形（宽高不大于零）会被忽略。

本次只更新节点可视化界面和相关文档，未改变节点采集策略、报告字段、密码过滤和 JSON 导出逻辑。Android 构建与真机验证仍待执行，具体见 `BUILD_AND_TEST.md`。
