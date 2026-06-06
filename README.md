# 强化学习的数学原理 — 学习笔记

基于 **Shiyu Zhao** 所著 *Mathematical Foundations of Reinforcement Learning* 整理的中文学习笔记。

## 📖 内容

| 章节 | 主题 | 核心内容 |
|------|------|----------|
| Ch1 | 基本概念 | 状态、动作、策略、奖励、回报、MDP |
| Ch2 | 状态价值与贝尔曼方程 | 状态价值、贝尔曼方程、策略评估 |
| Ch3 | 最优状态价值与 BOE | 贝尔曼最优方程、压缩映射定理 |
| Ch4 | 价值迭代与策略迭代 | 动态规划算法、GPI |
| Ch5 | 蒙特卡洛方法 | MC 估计、探索与利用、ε-greedy |
| Ch6 | 随机逼近 | RM 算法、Dvoretzky 定理、SGD |
| Ch7 | 时序差分方法 | TD(0)、Sarsa、Q-learning、统一框架 |
| Ch8 | 值函数方法 | 函数逼近、TD-Linear、DQN |
| Ch9 | 策略梯度方法 | 策略梯度定理、REINFORCE |
| Ch10 | Actor-Critic 方法 | A2C、重要性采样、确定性策略梯度、DDPG |

## 🚀 使用

直接用浏览器打开 `notes.html` 即可查看全书目录和速查表。

点击各章卡片或底部导航可跳转到对应的详细笔记页面。

## 📁 文件结构

```
├── notes.html          # 全书目录 + 核心公式速查 + 算法对比表
├── ch1-notes.html      # 第1章 基本概念
├── ch2-notes.html      # 第2章 状态价值与贝尔曼方程
├── ...
├── ch10-notes.html     # 第10章 Actor-Critic 方法
└── Book-all-in-one.pdf # 原书（仅供个人学习使用）
```

## ✨ 特色

- 深色主题，护眼阅读
- 核心公式、定理证明可折叠展开
- 关键概念对比卡片（表格 vs 函数、On-policy vs Off-policy 等）
- 每章含"承上启下"衔接说明和可编辑的学习笔记区
- 算法伪代码结构化展示

## ⚠️ 声明

本笔记仅供个人学习参考，内容基于原书整理。原书版权归作者所有。
