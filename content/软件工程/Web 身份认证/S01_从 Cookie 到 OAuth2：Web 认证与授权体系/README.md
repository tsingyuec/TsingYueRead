# 从 Cookie 到 OAuth2：Web 认证与授权体系

编号：S01 · 类型：系列课程 · 规模：4 讲 / 15 小节（约 28 小时）。

**内容**：从「服务器怎么记住你是谁」这个最朴素的问题出发，依次拆解 Cookie／Session／Token 的会话机制、JWT 的自包含令牌结构、OAuth2 的授权委托与令牌颁发，最后落到 SSO 的跨系统会话共享。四讲之间是递进关系：前一讲留下的问题，正好是后一讲的出发点——Cookie 有状态但难扩展，于是有了 Token；Token 无法自证，于是有了 JWT；JWT 让令牌可信了，但「令牌该发给谁、给多少权限」仍没有答案，于是有了 OAuth2；OAuth2 解决了跨信任域的授权，而「自己的一堆系统怎么只登录一次」是另一个问题，于是有了 SSO——现代 SSO 恰恰是用 OAuth2 的授权码流程实现的。

**选材说明**：每一小节对应一篇独立博客，不把多支视频合并成一篇——但**概念高度重叠的短视频会合并**，合并后仍是一篇独立文章。第1讲的三支短视频只讲 Cookie 与 Session，已合并为 1.1；第2讲把两支短视频拆成《结构与签名》《落地》两篇（分别讲结构与流程，避免重复），长课留作 2.3、2.4；第3讲把「协议」与「上手实操」两支合成 3.1，攻击面与方案选型各自独立，黑马长课作为工程实现参考；第4讲把「原理」与「设计」两支合成 4.1，另留分界与 Go 实现，尚学堂长课作为完整实现参考。多 P 视频按 B 站分 P 处理，P 数与总时长在条目后标注。

## 课程目录

### 第1讲 会话与令牌：Cookie、Session、Token

- 1.1 Cookie 与 Session：服务器到底怎么记住你 — 综合 [BV1ob4y1Y7Ep](https://www.bilibili.com/video/BV1ob4y1Y7Ep/)（技术蛋老师）· [BV1at421G7YC](https://www.bilibili.com/video/BV1at421G7YC/)（AI大模型全栈）· [BV1b14y1J7Yv](https://www.bilibili.com/video/BV1b14y1J7Yv/)（全栈码叔）
- 1.2 一节课彻底搞懂 Session 和 Cookie（特斯汀学院） — [BV1qu411Z745](https://www.bilibili.com/video/BV1qu411Z745/)（3 P，合计 1:18:10）
- 1.3 从一家奶茶店讲透登录：Cookie、Session、JWT（摆烂的小松薯） — [BV1rQHV6hEz1](https://www.bilibili.com/video/BV1rQHV6hEz1/)（2 P，合计 31:01）

### 第2讲 JWT：自包含令牌的结构与落地

- 2.1 JWT 的结构与签名：三段各自负责什么 — 综合 [BV1cK4y197EM](https://www.bilibili.com/video/BV1cK4y197EM/)（Java大联盟）· [BV13t5PzDEzh](https://www.bilibili.com/video/BV13t5PzDEzh/)（张朝阳讲编程）
- 2.2 JWT 的落地：签发、携带、校验与代价 — 综合 [BV1cK4y197EM](https://www.bilibili.com/video/BV1cK4y197EM/)（Java大联盟）· [BV13t5PzDEzh](https://www.bilibili.com/video/BV13t5PzDEzh/)（张朝阳讲编程）
- 2.3 JWT 认证原理、流程与 SpringBoot 实战（编程不良人） — [BV1i54y1m7cP](https://www.bilibili.com/video/BV1i54y1m7cP/)（6 P，合计 2:01:38）
- 2.4 SpringSecurity + JWT 项目级前后端分离认证授权（三更草堂） — [BV1mm4y1X7Hc](https://www.bilibili.com/video/BV1mm4y1X7Hc/)（41 P，合计 6:01:51）

### 第3讲 OAuth2：授权委托与令牌颁发

- 3.1 OAuth2 的四种授权模式：令牌该经谁的手 — 综合 [BV1zt41127hX](https://www.bilibili.com/video/BV1zt41127hX/)（太惨了这个人没昵称）· [BV1SdBiYREgx](https://www.bilibili.com/video/BV1SdBiYREgx/)（楼兰教你学AI）
- 3.2 授权码流程的攻击面：注入、回调劫持与 PKCE（技术蛋老师） — [BV195Yfz9Ebw](https://www.bilibili.com/video/BV195Yfz9Ebw/)（14:06）
- 3.3 四种认证方式对比：Basic、Token、OAuth2、API Key（IT老齐） — [BV1xz421879X](https://www.bilibili.com/video/BV1xz421879X/)（13:10）
- 3.4 Spring Security OAuth2.0 认证授权快速入门（黑马程序员） — [BV1VE411h7aL](https://www.bilibili.com/video/BV1VE411h7aL/)（49 P，合计 8:19:38）

### 第4讲 SSO：单点登录的会话共享

- 4.1 SSO 的原理与设计：认证收敛到一处，会话留在各系统 — 综合 [BV12a411273W](https://www.bilibili.com/video/BV12a411273W/)（程序徐七）· [BV1kwUQYVEA5](https://www.bilibili.com/video/BV1kwUQYVEA5/)（百里说Java）
- 4.2 SSO 与 OAuth2 的分界：一个是产品，一个是协议（IT老齐） — [BV14D4y1w7dN](https://www.bilibili.com/video/BV14D4y1w7dN/)（12:39）
- 4.3 构建 OAuth2.0 和 SSO 单点登录服务（基于 go-oauth2）（老J在B站） — [BV1UA411v73P](https://www.bilibili.com/video/BV1UA411v73P/)（1:08:51）
- 4.4 SSO 单点登录：多系统、单一位置登录的完整实现（尚学堂堂主） — [BV1ht4y1E7EL](https://www.bilibili.com/video/BV1ht4y1E7EL/)（21 P，合计 5:33:56）

## 视频链接

- 第1讲：https://www.bilibili.com/video/BV1ob4y1Y7Ep/ ｜ https://www.bilibili.com/video/BV1at421G7YC/ ｜ https://www.bilibili.com/video/BV1b14y1J7Yv/ ｜ https://www.bilibili.com/video/BV1qu411Z745/ ｜ https://www.bilibili.com/video/BV1rQHV6hEz1/
- 第2讲：https://www.bilibili.com/video/BV1i54y1m7cP/ ｜ https://www.bilibili.com/video/BV1cK4y197EM/ ｜ https://www.bilibili.com/video/BV13t5PzDEzh/ ｜ https://www.bilibili.com/video/BV1mm4y1X7Hc/
- 第3讲：https://www.bilibili.com/video/BV1zt41127hX/ ｜ https://www.bilibili.com/video/BV1SdBiYREgx/ ｜ https://www.bilibili.com/video/BV195Yfz9Ebw/ ｜ https://www.bilibili.com/video/BV1xz421879X/ ｜ https://www.bilibili.com/video/BV1VE411h7aL/
- 第4讲：https://www.bilibili.com/video/BV12a411273W/ ｜ https://www.bilibili.com/video/BV1kwUQYVEA5/ ｜ https://www.bilibili.com/video/BV14D4y1w7dN/ ｜ https://www.bilibili.com/video/BV1UA411v73P/ ｜ https://www.bilibili.com/video/BV1ht4y1E7EL/