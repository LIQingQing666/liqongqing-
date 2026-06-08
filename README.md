# 👋 你好
后端开发工程师 | Java & Spring Cloud 微服务实践者 | RAG 大模型应用开发者

---

## 👨‍💻 关于我
- 🎓 **西安电子科技大学 | 信息与通信工程 | 在读硕士**
- 💻 专注于 **Java 后端、微服务架构、分布式系统、高并发业务** 开发
- 🤖 具备 **RAG 大模型应用、知识库问答、意图理解与检索增强** 工程实践经验
- 🚀 热衷于构建 **高可用、高性能、易扩展** 的分布式服务与中间件应用
- 📚 持续深耕云原生、分布式事务、缓存架构、消息队列等后端技术

---

## 🛠 技术栈

### 后端开发
![Java](https://img.shields.io/badge/Java-17-%23ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/SpringBoot-3.x-%236DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/SpringCloud-Alibaba-%236DB33F?style=flat-square&logo=spring&logoColor=white)
![MyBatis](https://img.shields.io/badge/MyBatis--Plus-%23339999?style=flat-square&logo=mybatis&logoColor=white)

### 数据与中间件
![MySQL](https://img.shields.io/badge/MySQL-8.x-%234479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-%23DC382D?style=flat-square&logo=redis&logoColor=white)
![Nacos](https://img.shields.io/badge/Nacos-%23FC4C02?style=flat-square&logo=alibaba&logoColor=white)
![Gateway](https://img.shields.io/badge/Gateway-%23269539?style=flat-square&logo=spring&logoColor=white)
![RocketMQ](https://img.shields.io/badge/RocketMQ-%231E88E5?style=flat-square&logo=apache&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-%23C2185B?style=flat-square&logo=minio&logoColor=white)


### AI 工程实践
![Python](https://img.shields.io/badge/Python-3.10-%233776AB?style=flat-square&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-%2300B4AB?style=flat-square&logo=langchain&logoColor=white)
![Milvus](https://img.shields.io/badge/Milvus-%2300A3FF?style=flat-square&logo=milvus&logoColor=white)

---

## 📌 代表项目
## 📦 Projects

### 1. 📱 直播带货 · 移动端电商 App

Flutter 跨平台移动端电商应用，完整实现**短视频Feed → 直播间互动 → 商品讲解 → 加购/下单 → 订单管理**全链路购物闭环。

- 🔗 **[client](https://github.com/LIQingQing666/client)**

**✨ Core Highlights**

- 🛒 **完整电商闭环** — 内容流→直播间→商品卡→加购→下单→支付→订单管理，全链路打通
- 💬 **实时通信** — WebSocket + Socket.IO 实现直播间弹幕、点赞、商品讲解等实时互动功能
- ▶️ **播放器池与预加载** — 自定义视频播放器池（LRU 上限3），WiFi感知优先级队列预加载，丝滑刷流体验
- 📱 **小窗播放 PiP** — 支持视频小窗播放，多页面独立播放状态管理
- 🎯 **商品讲解片段定位** — 直播间商品讲解时段可精准跳转，提升电商转化效率
- 📦 **本地优先设计** — SQLite WAL 模式 + Riverpod 状态管理，15张表覆盖完整数据模型
- 🔗 **端到端全栈** — Flutter 移动端 + Node.js (Fastify) 后端 + WebSocket 实时通信，支持 JWT 鉴权与 AI 客服

**🛠️ Tech Stack** `Flutter` `Riverpod` `go_router` `video_player` `Socket.IO` `Node.js` `Fastify` `SQLite`

---

### 2. 🍱 苍穹外卖 · 微服务架构版

基于 **Spring Cloud Alibaba** 重构的餐饮外卖微服务系统，覆盖用户端与商家端全流程业务闭环，深入实践企业级微服务架构设计。

- 🔗 **[sky-take-out-micro](https://github.com/LIQingQing666/sky-take-out-micro)**

**✨ Core Highlights**

- 🌐 **Spring Cloud Gateway** — 统一鉴权、动态路由、限流防护，保障高并发场景下的服务稳定性
- ⚠️ **全局异常处理 + 统一响应封装** — 提升接口标准化程度与代码可维护性
- 💾 **Redis 热点数据缓存** — 大幅降低数据库压力，显著提升接口响应速度
- 🧩 **微服务模块化拆分** — 服务职责边界清晰，低耦合架构便于扩展与长期迭代维护

**🛠️ Tech Stack** `Spring Boot` `Spring Cloud Alibaba` `MyBatis` `Redis` `Gateway` `Knife4j`

---

### 3. 🧠 私有知识库 RAG 智能问答系统

基于 **RAG 架构**构建的企业级知识库问答系统，专注复杂场景下的问答准确率与鲁棒性优化。

- 🔗 **[agent-123](https://github.com/LIQingQing666/agent-123)**

**✨ Core Highlights**

- 🌲 **树状意图路由 + LLM 打分机制** — 实现高精度问题分类与用户意图理解
- 🎯 **分层检索策略** — 高置信度精准检索 + 低置信度全局兜底，有效减少误召回
- ❓ **歧义问题主动澄清机制** — 提升复杂/模糊问题的问答效果与体验
- 💬 **会话记忆管理** — 支持多轮对话上下文连贯理解，打造智能化交互体验

**🛠️ Tech Stack** `RAG` `LLM` `向量检索` `LangChain`

---

## 📫 联系方式
- 📧 邮箱：2869636206@qq.com
- 💼 微信：qingqing_li0315
- 📍 地区：西安，中国

---

## 💡 求职意向
- **目标岗位**：Java 后端开发工程师
- **期望方向**：微服务、分布式系统、中间件、高并发业务、AI 工程应用
- **求职状态**：2027 届应届硕士，正在求职中，期待加入优秀技术团队共同成长！
