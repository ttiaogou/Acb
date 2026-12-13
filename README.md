flowchart TD
    UI["用户 / UI / 悬浮窗"] --> APP["App 唯一进程宿主"]
    APP --> RT["公共运行层 runtime"]
    RT --> PM["私聊"]
    RT --> RG["收到的招呼"]
    RT --> DB["动态浏览"]
    RT --> NB["附近浏览"]
    subgraph B["主业务层"]
      PM
      RG
      DB
      NB
    end
    subgraph T["公共事务层"]
      CT["会话访问"]
      PT["资料访问"]
      PD["个人动态"]
      DT["动态详情"]
      MT["消息事务"]
      NAV["公共导航"]
      CT --> PT
      CT --> MT
      PT --> PD
      PD --> DT
    end
    PM --> CT
    RG --> CT
    DB --> DT
    NB --> PT
    T -.->|结果归还直接父事务| B
    subgraph C["独立公共能力"]
      READ["阅读算法"]
      PARSE["消息解析"]
      INPUT["文字输入"]
      AI["AI 生成"]
      DATA["会话数据"]
      OCR["OCR 主程序"]
    end
    MT --> PARSE
    MT --> INPUT
    MT --> AI
    MT --> DATA
    PM --> DATA
    RG --> DATA
    DB --> READ
    PD --> READ
    DT --> READ
    DT --> OCR
    PARSE --> OCR
    PM --> NAV
    RG --> NAV
    DB --> NAV
    NB --> NAV
    PM --> RT
    RG --> RT
    DB --> RT
    NB --> RT
    T --> RT
    INPUT --> RT
    NAV --> RT
    RT --> AC["无障碍统一入口"]
    RT --> G["手势唯一物理通道"]
    AC --> OS["Android 平台 / 目标应用"]
    G --> OS
    AC -.->|窗口、节点、事件事实| RT
    G -.->|真实回执及物理排空| RT
    OCR --> IPC["OCR IPC 合同"]
    IPC --> PL["独立 OCR 插件 APK"]
    RT -.->|运行与事务事实| APP
    AC -.->|平台事实| APP
    APP -.->|统一提交责任源事实| OBS["独立观测系统"]
    OBS -.->|宿主注入的独立只读取证| AC