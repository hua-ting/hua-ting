[![华挺 · Java 后端与 AI 应用开发 · 前往云海邮局](assets/sky-post.png)](https://hua-ting.pages.dev/#work)

我是华挺，软件工程专业毕业，曾在科大讯飞实习。我做 Java 后端和 AI 应用，特别在意用户拿到一个答案之后，能不能自己核对它。

[逛逛我的作品集](https://hua-ting.pages.dev/#work)　·　[读开发手记](https://hua-ting.pages.dev/#notes)　·　[给我写信](https://hua-ting.pages.dev/#contact)　·　[English](https://hua-ting.pages.dev/en/#work)

## 最近在做的三件事

| [ClipMind · 看检索演示](https://hua-ting.pages.dev/#project-clipmind) | [Relay · 试算退款](https://relay-demo.hua-ting.pages.dev/) | [CodeAtlas · 追踪调用链](https://hua-ting.pages.dev/#project-codeatlas) |
| :---: | :---: | :---: |
| [![ClipMind 录屏检索演示](assets/clipmind.webp)](https://hua-ting.pages.dev/#project-clipmind) | [![Relay 的订单、客服会话与审批依据](assets/relay.webp)](https://relay-demo.hua-ting.pages.dev/) | [![CodeAtlas 的入口、源码与调用关系](assets/codeatlas.webp)](https://hua-ting.pages.dev/#project-codeatlas) |

### [ClipMind · 从一句话找回一段录屏](https://github.com/hua-ting/clipmind-local)

搜「如何避免重复扣款」，能回到示例录屏的第 **27.54 秒**。搜 `cache.put`，则能找到画面里出现过的代码。我把语音转写和屏幕文字都保留了时间信息，搜索结果可以直接跳回原片。

另一个问题是课程问答。在 30 条开发用口语改写题中，混合检索的首条命中从 15 条提高到 24 条。改动包含人工扩词，样本只用于课程文本检索评估。

**Java 21 · Spring Boot · Python · pgvector · Redis Streams**

[看 31 秒演示](https://hua-ting.pages.dev/#project-clipmind) · [复查检索实验](https://github.com/hua-ting/clipmind-local/blob/main/docs/retrieval.md) · [阅读任务恢复设计](https://github.com/hua-ting/clipmind-local/blob/main/docs/reliability.md)

### [Relay · 让售后判断可以回放](https://relay-demo.hua-ting.pages.dev/)

一副耳机付了 899 元，保价退了 150 元。第二次申请退货，最多还能退 **749 元**。你可以跟着这笔虚构订单查条款、看审批记录，再把审批起点从 100 元改成 200 元，检查 64 条模拟用例中哪 6 条会改变处理路径。

**React · TypeScript · BGE · ONNX Runtime Web**

[打开模拟工作台](https://relay-demo.hua-ting.pages.dev/) · [项目说明](https://hua-ting.pages.dev/#project-relay)

### [CodeAtlas · 改了库存逻辑，哪些接口可能受影响？](https://github.com/hua-ting/codeatlas-java)

从 `POST /orders` 出发，沿着下单服务找到 MyBatis 的库存更新语句。可以反过来追溯入口，也可以比较两次源码快照。每一步都标出源码位置，并区分方法声明和推断出的 Spring 实现。0.11 版通过了 120 项 Java 自动化测试。

**Java 21 · Spring Boot · JavaParser · MyBatis**

[逐行看下单样例](https://hua-ting.pages.dev/#project-codeatlas) · [查看 0.11 版验证报告与分析边界](https://github.com/hua-ting/codeatlas-java/blob/main/docs/validation-0.11.0-2026-12-12.md)

## 更多开源工具

| 项目 | 用它做什么 |
| --- | --- |
| [FrameFlow 流帧](https://github.com/hua-ting/frameflow-studio) | 把网页操作和产品录屏放进同一条时间轴，调整镜头、字幕和导出画幅。 |
| [店铺算盘](https://github.com/hua-ting/shop-abacus) | [试算一件商品](https://hua-ting.pages.dev/works/shop/index.html)的利润，批量筛查活动价，再按历史成本核对订单和售后流水。 |
| [星落直播工作台](https://github.com/hua-ting/xingluo-studio) | 在本机模拟弹幕和礼物，排练 OBS 场景的动画位置和节奏。 |
| [小屿快写](https://github.com/hua-ting/xiaoyu-quicknote) | Windows 上置顶两份草稿，用快捷键切换和复制，可选本机恢复。 |

### Orbit · 个人工作台

手机上刷到值得留存的素材，分享到 Orbit，回电脑接着做选题、封面和发布计划。两端在局域网内双向同步。Android 和 Windows 个人测试版，暂未开源。

| 今日工作台 | 长按加号，滑动选取 | 米洛的快捷指令 |
| :---: | :---: | :---: |
| ![Orbit 首页与今日待办](assets/orbit-home.png) | ![长按展开七个快捷操作](assets/orbit-menu.png) | ![米洛小屋的周报、改期与创作指令](assets/orbit-milo.png) |

[拾光下载](https://github.com/hua-ting/shiguang-download)　·　[伴读](https://github.com/hua-ting/bandu-reading-studio)　·　[PRISM](https://github.com/hua-ting/prism-manga-gacha)　·　[奇想大冒险](https://hua-ting.pages.dev/#project-moki)
