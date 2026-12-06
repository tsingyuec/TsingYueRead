# 强化学习的数学原理（赵世钰）

编号：S01 · 类型：系列课程 · 规模：10 讲 / 52 小节（约 10 小时 30 分，已全部整理）。

**内容**：从马尔可夫奖励过程与贝尔曼公式出发，经贝尔曼最优公式、值迭代与策略迭代、蒙特卡洛、随机近似与随机梯度下降、时序差分、值函数近似与 DQN，最后落到策略梯度与 Actor-Critic。赵世钰《强化学习的数学原理》共 10 课，**一讲对应一课**，讲下的每个小节对应课程的一个分 P；每篇都从「这一讲要解决什么问题」写起，把公式一步步推完，并保留跳回原片的时间戳。

**视频来源**：B 站官方账号[西湖大学WindyLab](https://space.bilibili.com/2044042934)的[课程合集](https://space.bilibili.com/2044042934/channel/collectiondetail?sid=748665)（55 个分 P，本系列取其中 52 个正课分 P；合集中的「一张图讲完强化学习原理」「课程背后的故事」与第 10 课 Part5「再见」不属于正课内容，未单独成篇）。

## 课程目录

### 第1讲 基本概念

- 1.1 四个基本概念撑起强化学习：状态、动作、状态转移与策略 — [BV1Dg41127zU](https://www.bilibili.com/video/BV1Dg41127zU/)（18:48）
- 1.2 从奖励到MDP：为什么「回报」才能比较两个策略的好坏 — [BV1hD4y1i75n](https://www.bilibili.com/video/BV1hD4y1i75n/)（21:00）

### 第2讲 贝尔曼公式

- 2.1 为什么return能评判策略的好坏：从三个策略的比较到贝尔曼公式的雏形 — [BV1n8411b7vw](https://www.bilibili.com/video/BV1n8411b7vw/)（16:18）
- 2.2 状态价值就是折扣回报的期望：一个数字如何衡量状态值不值得去 — [BV1f24y1d74Q](https://www.bilibili.com/video/BV1f24y1d74Q/)（06:47）
- 2.3 贝尔曼公式的完整推导：状态价值一步展开与策略评估 — [BV19N4y1N774](https://www.bilibili.com/video/BV19N4y1N774/)（15:16）
- 2.4 贝尔曼公式的矩阵向量形式：从一组线性方程到迭代求解策略评估 — [BV1Le411K7qY](https://www.bilibili.com/video/BV1Le411K7qY/)（13:05）
- 2.5 动作价值：把「这个状态值不值得去」细化成「这个动作该不该选」 — [BV1cN4y1K7w3](https://www.bilibili.com/video/BV1cN4y1K7w3/)（09:32）

### 第3讲 贝尔曼最优公式

- 3.1 贝尔曼最优公式（一）从直觉改进策略 — [BV1jB4y1775Y](https://www.bilibili.com/video/BV1jB4y1775Y/)（07:36）
- 3.2 贝尔曼最优公式（二）最优策略与公式推导 — [BV1Ue4y1n7uX](https://www.bilibili.com/video/BV1Ue4y1n7uX/)（11:12）
- 3.3 贝尔曼最优公式（三）压缩映射求解与最优性 — [BV1KP411n7T5](https://www.bilibili.com/video/BV1KP411n7T5/)（10:17）
- 3.4 贝尔曼最优公式（四）最优策略由奖励与折扣率决定 — [BV1vD4y117mB](https://www.bilibili.com/video/BV1vD4y117mB/)（13:58）

### 第4讲 值迭代与策略迭代

- 4.1 值迭代Value Iteration：从贝尔曼最优方程到可编程的循环 — [BV1bd4y1z7nT](https://www.bilibili.com/video/BV1bd4y1z7nT/)（11:45）
- 4.2 策略迭代算法详解：四个关键问题与两个网格实验 — [BV1at4y1P7P4](https://www.bilibili.com/video/BV1at4y1P7P4/)（15:08）
- 4.3 截断策略迭代：只做j步策略评估的折中算法 — [BV16d4y1M7qR](https://www.bilibili.com/video/BV16d4y1M7qR/)（13:33）

### 第5讲 蒙特卡洛方法

- 5.1 蒙特卡洛估计：没有模型，就用采样平均值估计期望 — [BV1U8411x7rv](https://www.bilibili.com/video/BV1U8411x7rv/)（08:13）
- 5.2 MC Basic：把策略迭代改造成无模型算法 — [BV1dG411E7Xj](https://www.bilibili.com/video/BV1dG411E7Xj/)（10:08）
- 5.3 MC Basic 算例：一次迭代改对策略，episode 长度决定价值精度 — [BV1um4y1A7YC](https://www.bilibili.com/video/BV1um4y1A7YC/)（11:32）
- 5.4 MC Exploring Starts：让蒙特卡洛控制更高效 — [BV1Ke4y1S7BT](https://www.bilibili.com/video/BV1Ke4y1S7BT/)（11:01）
- 5.5 MC的ε-贪婪策略：从探索性起点到同轨控制 — [BV1id4y1i7W4](https://www.bilibili.com/video/BV1id4y1i7W4/)（08:34）
- 5.6 MC ε-贪婪策略实战：一个例子走通同轨控制 — [BV1vW4y1H7oj](https://www.bilibili.com/video/BV1vW4y1H7oj/)（12:52）

### 第6讲 随机近似与随机梯度下降

- 6.1 均值不必等齐再算：迭代式均值估计与随机近似的开端 — [BV1NN4y1w712](https://www.bilibili.com/video/BV1NN4y1w712/)（10:27）
- 6.2 Robbins-Monro算法：不知道函数表达式也能解方程 — [BV1ie411V7yq](https://www.bilibili.com/video/BV1ie411V7yq/)（10:37）
- 6.3 Robbins-Monro算法何时一定收敛：三个条件与均值估计的收编 — [BV1qG41177N8](https://www.bilibili.com/video/BV1qG41177N8/)（14:05）
- 6.4 从梯度下降到随机梯度下降：把算不出的期望换成一次采样 — [BV1KW4y1n7K5](https://www.bilibili.com/video/BV1KW4y1n7K5/)（06:58）
- 6.5 SGD是RM算法的一个特例：从例子到收敛性 — [BV11K411S7A1](https://www.bilibili.com/video/BV11K411S7A1/)（09:44）
- 6.6 SGD的两个反直觉之处：远处像梯度下降，没有随机变量也能写成SGD — [BV1kR4y1X7T2](https://www.bilibili.com/video/BV1kR4y1X7T2/)（13:22）
- 6.7 用几个样本做一次梯度：BGD、MBGD、SGD 的对比 — [BV1FV4y157LS](https://www.bilibili.com/video/BV1FV4y157LS/)（09:59）

### 第7讲 时序差分方法

- 7.1 从均值估计到TD：三个例子说明TD的更新式是怎么长出来的 — [BV1Wt4y1M7XG](https://www.bilibili.com/video/BV1Wt4y1M7XG/)（08:33）
- 7.2 TD0预测算法：TD目标与TD误差 — [BV1RP4y1m71w](https://www.bilibili.com/video/BV1RP4y1m71w/)（13:04）
- 7.3 TD算法的收敛性与MC的比较：低方差、有偏、可在线 — [BV1dd4y1k7AE](https://www.bilibili.com/video/BV1dd4y1k7AE/)（15:39）
- 7.4 SARSA算法：同轨策略的TD控制 — [BV16P4y1m7fK](https://www.bilibili.com/video/BV16P4y1m7fK/)（15:42）
- 7.5 期望SARSA：对下一动作求期望的TD目标 — [BV1BY411f7Pe](https://www.bilibili.com/video/BV1BY411f7Pe/)（13:40）
- 7.6 Q-Learning算法与离轨策略 — [BV1je4y1m7vC](https://www.bilibili.com/video/BV1je4y1m7vC/)（17:07）
- 7.7 Q-Learning伪代码与例子 — [BV1kP4y1m7E2](https://www.bilibili.com/video/BV1kP4y1m7E2/)（08:29）
- 7.8 TD算法的统一形式：所有算法只差一个TD目标 — [BV1ce4y117oQ](https://www.bilibili.com/video/BV1ce4y117oQ/)（09:48）

### 第8讲 值函数近似

- 8.1 从表格到参数化函数：为什么一条曲线能替掉整张Q表 — [BV1wP4y117jM](https://www.bilibili.com/video/BV1wP4y117jM/)（13:33）
- 8.2 值函数近似的目标函数：把拟合好坏变成优化问题 — [BV1GY411f7qU](https://www.bilibili.com/video/BV1GY411f7qU/)（12:49）
- 8.3 梯度下降与随机梯度：把目标函数真正优化起来 — [BV1PM411C7jQ](https://www.bilibili.com/video/BV1PM411C7jQ/)（12:34）
- 8.4 线性函数近似的实例与分析：用平面还是曲面拟合价值函数 — [BV1gK411Z7PT](https://www.bilibili.com/video/BV1gK411Z7PT/)（12:53）
- 8.5 Sarsa与Q-learning的函数近似版：从更新表格到更新参数 — [BV1VG411c7Em](https://www.bilibili.com/video/BV1VG411c7Em/)（08:13）
- 8.6 DQN基本原理：目标网络与两套参数 — [BV1tt4y1N7iJ](https://www.bilibili.com/video/BV1tt4y1N7iJ/)（09:40）
- 8.7 经验回放：为什么必须打乱样本顺序 — [BV1kg411q7JG](https://www.bilibili.com/video/BV1kg411q7JG/)（09:39）
- 8.8 DQN伪代码与仿真：1000步够用，100步为何不够 — [BV1jP4y11713](https://www.bilibili.com/video/BV1jP4y11713/)（14:18）

### 第9讲 策略梯度方法

- 9.1 策略为什么要参数化：从查表到带参数的策略函数 — [BV1sD4y1v7Qw](https://www.bilibili.com/video/BV1sD4y1v7Qw/)（10:25）
- 9.2 策略目标函数：平均价值的定义 — [BV1ve4y1g7aH](https://www.bilibili.com/video/BV1ve4y1g7aH/)（08:33）
- 9.3 策略目标函数：平均奖励与两种度量的等价 — [BV1w44y1Q7AB](https://www.bilibili.com/video/BV1w44y1Q7AB/)（11:10）
- 9.4 策略梯度定理：目标函数的梯度 — [BV15D4y1v7fj](https://www.bilibili.com/video/BV15D4y1v7fj/)（10:43）
- 9.5 REINFORCE：用一次采样的回报代替真实梯度 — [BV1gM41167Lz](https://www.bilibili.com/video/BV1gM41167Lz/)（16:18）

### 第10讲 Actor-Critic 方法

- 10.1 最简单的Actor-Critic：QAC — [BV1A44y1U7Bz](https://www.bilibili.com/video/BV1A44y1U7Bz/)（10:46）
- 10.2 A2C：用优势函数代替动作价值，让策略梯度的方差更小 — [BV1sD4y1a7gj](https://www.bilibili.com/video/BV1sD4y1a7gj/)（14:20）
- 10.3 离轨策略的Actor-Critic：用重要性采样把旧数据变成新策略的梯度 — [BV1Te4y1M7KD](https://www.bilibili.com/video/BV1Te4y1M7KD/)（19:27）
- 10.4 DPG：确定性策略的梯度不再对动作求期望，因此天然是 off-policy 的 — [BV1Ag411n7s2](https://www.bilibili.com/video/BV1Ag411n7s2/)（11:28）

## 视频链接

- 1.1：https://www.bilibili.com/video/BV1Dg41127zU/
- 1.2：https://www.bilibili.com/video/BV1hD4y1i75n/
- 2.1：https://www.bilibili.com/video/BV1n8411b7vw/
- 2.2：https://www.bilibili.com/video/BV1f24y1d74Q/
- 2.3：https://www.bilibili.com/video/BV19N4y1N774/
- 2.4：https://www.bilibili.com/video/BV1Le411K7qY/
- 2.5：https://www.bilibili.com/video/BV1cN4y1K7w3/
- 3.1：https://www.bilibili.com/video/BV1jB4y1775Y/
- 3.2：https://www.bilibili.com/video/BV1Ue4y1n7uX/
- 3.3：https://www.bilibili.com/video/BV1KP411n7T5/
- 3.4：https://www.bilibili.com/video/BV1vD4y117mB/
- 4.1：https://www.bilibili.com/video/BV1bd4y1z7nT/
- 4.2：https://www.bilibili.com/video/BV1at4y1P7P4/
- 4.3：https://www.bilibili.com/video/BV16d4y1M7qR/
- 5.1：https://www.bilibili.com/video/BV1U8411x7rv/
- 5.2：https://www.bilibili.com/video/BV1dG411E7Xj/
- 5.3：https://www.bilibili.com/video/BV1um4y1A7YC/
- 5.4：https://www.bilibili.com/video/BV1Ke4y1S7BT/
- 5.5：https://www.bilibili.com/video/BV1id4y1i7W4/
- 5.6：https://www.bilibili.com/video/BV1vW4y1H7oj/
- 6.1：https://www.bilibili.com/video/BV1NN4y1w712/
- 6.2：https://www.bilibili.com/video/BV1ie411V7yq/
- 6.3：https://www.bilibili.com/video/BV1qG41177N8/
- 6.4：https://www.bilibili.com/video/BV1KW4y1n7K5/
- 6.5：https://www.bilibili.com/video/BV11K411S7A1/
- 6.6：https://www.bilibili.com/video/BV1kR4y1X7T2/
- 6.7：https://www.bilibili.com/video/BV1FV4y157LS/
- 7.1：https://www.bilibili.com/video/BV1Wt4y1M7XG/
- 7.2：https://www.bilibili.com/video/BV1RP4y1m71w/
- 7.3：https://www.bilibili.com/video/BV1dd4y1k7AE/
- 7.4：https://www.bilibili.com/video/BV16P4y1m7fK/
- 7.5：https://www.bilibili.com/video/BV1BY411f7Pe/
- 7.6：https://www.bilibili.com/video/BV1je4y1m7vC/
- 7.7：https://www.bilibili.com/video/BV1kP4y1m7E2/
- 7.8：https://www.bilibili.com/video/BV1ce4y117oQ/
- 8.1：https://www.bilibili.com/video/BV1wP4y117jM/
- 8.2：https://www.bilibili.com/video/BV1GY411f7qU/
- 8.3：https://www.bilibili.com/video/BV1PM411C7jQ/
- 8.4：https://www.bilibili.com/video/BV1gK411Z7PT/
- 8.5：https://www.bilibili.com/video/BV1VG411c7Em/
- 8.6：https://www.bilibili.com/video/BV1tt4y1N7iJ/
- 8.7：https://www.bilibili.com/video/BV1kg411q7JG/
- 8.8：https://www.bilibili.com/video/BV1jP4y11713/
- 9.1：https://www.bilibili.com/video/BV1sD4y1v7Qw/
- 9.2：https://www.bilibili.com/video/BV1ve4y1g7aH/
- 9.3：https://www.bilibili.com/video/BV1w44y1Q7AB/
- 9.4：https://www.bilibili.com/video/BV15D4y1v7fj/
- 9.5：https://www.bilibili.com/video/BV1gM41167Lz/
- 10.1：https://www.bilibili.com/video/BV1A44y1U7Bz/
- 10.2：https://www.bilibili.com/video/BV1sD4y1a7gj/
- 10.3：https://www.bilibili.com/video/BV1Te4y1M7KD/
- 10.4：https://www.bilibili.com/video/BV1Ag411n7s2/
