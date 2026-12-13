    RT -.-> DB["动态浏览"]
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
    CT -.->|结果归还主业务| PM
    subgraph C["独立公共能力"]
      READ["阅读算法"]
      PARSE["消息解析"]
      INPUT["文字输入"]
      AI["AI 生成"]
    end