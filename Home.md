Welcome to the Nemo-iOS wiki!
##Nemo-iOS 项目介绍
NEMO直播 项目，是金山视频云团队以代码开源的形式，整合研发成果，为友商提供基于金山云SDK的直播APP解决方案。

##逻辑结构

##工程结构
+    Utility  部分通用第三方框架
+    Config 一些开发便利宏和SDK的Key 以及项目功能开关定义
+    Root 项目通用根类（UITabbarController、UINavigationController）
+    Modules 以模块进行划分
    +    Common 通用视图、网络请求封装、分类等
    +    Login 登录
    +    User 此部分将会抽取到个人中心
    +    PersonalCenter 个人中心
    +    Square 广场
    +    Chat IM相关
    +    Live 推流
    +    WatchLive 播放直播（后续增加回访，需要进行播放器层抽取）
+    Resources 图片资源等