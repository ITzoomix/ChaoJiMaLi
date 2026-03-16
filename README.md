# 魂斗罗 - Contra

经典街机游戏的一比一复刻版本，使用纯HTML5 Canvas和JavaScript实现。

## 游戏特性

- 🎮 经典魂斗罗玩法复刻
- ⌨️ 完整键盘控制（方向键左右移动，J跳跃，K射击）
- 🎯 多平台跳跃系统
- 👾 智能敌人AI
- 💥 爆炸特效
- 📊 分数、生命和关卡系统
- 🎨 复古街机风格UI设计

## 本地运行

### 方法1：Python HTTP服务器
```bash
python -m http.server 3997 --bind 0.0.0.0
```

访问地址：
- 本地：`http://localhost:3997/HunDouLuo.html`
- 局域网：`http://[你的IP]:3997/HunDouLuo.html`

### 方法2：直接打开
直接用浏览器打开 `HunDouLuo.html` 文件

## 游戏控制

- **← / A** - 向左移动
- **→ / D** - 向右移动
- **J** - 跳跃
- **K** - 射击

## 游戏规则

1. 使用方向键控制红色主角移动
2. 按J键跳跃，可以在平台间移动
3. 按K键发射黄色子弹
4. 消灭绿色敌人获得分数（每个100分）
5. 避免与敌人碰撞或被敌人子弹击中
6. 碰撞或被击中会损失一条生命
7. 生命值耗尽则游戏结束
8. 每1000分进入下一关，敌人数量和速度会增加

## 技术栈

- HTML5 Canvas
- CSS3
- 原生JavaScript（无依赖）

## 游戏机制

### 玩家系统
- 红色主角，带武器
- 支持左右移动和跳跃
- 物理引擎：重力、碰撞检测
- 射击冷却系统

### 敌人系统
- 绿色敌人，会自动巡逻
- 敌人会发射红色子弹攻击玩家
- 在平台上随机生成
- 智能边界检测

### 平台系统
- 多层平台设计
- 不同颜色区分（天空平台和地面平台）
- 完整的碰撞检测

### 特效系统
- 子弹飞行效果
- 爆炸动画
- 渐变消失效果

## 项目结构

```
.
├── HunDouLuo.html       # 魂斗罗游戏主文件（包含HTML、CSS、JavaScript）
└── README.md          # 项目说明文档
```

## 游戏演示

- 🎮 点击"开始游戏"按钮开始
- 📊 顶部显示当前分数、关卡和生命值
- 💀 游戏结束显示最终分数，可重新开始

## CloudBase部署

游戏已成功部署到CloudBase，可在线访问：

🎮 **在线游戏地址**：https://huijin-5glva7gr2f75ab34-1410833878.tcloudbaseapp.com/hundouluo/

### 部署信息

- **环境ID**: huijin-5glva7gr2f75ab34
- **环境名称**: huijin
- **部署路径**: /hundouluo
- **部署文件**: HunDouLuo.html
- **静态网站域名**: https://huijin-5glva7gr2f75ab34-1410833878.tcloudbaseapp.com
- **状态**: 已上线

### CloudBase控制台

访问CloudBase控制台管理环境：
- 静态网站托管：https://tcb.cloud.tencent.com/dev?envId=huijin-5glva7gr2f75ab34#/static-hosting
- 环境概览：https://tcb.cloud.tencent.com/dev?envId=huijin-5glva7gr2f75ab34#/overview

## Gitee仓库

仓库地址：https://gitee.com/itzoomixhk/HunDouLuo

## 游戏截图

游戏采用经典8位机风格，包含：
- 蓝色天空背景
- 棕色地面平台
- 银色天空平台
- 红色玩家角色
- 绿色敌人角色
- 黄色和红色子弹

## 开发说明

本游戏完全使用原生HTML、CSS和JavaScript开发，无需任何外部依赖。

### 核心特性
- 60FPS流畅游戏循环
- 精确的碰撞检测
- 流畅的动画效果
- 响应式键盘控制

### 性能优化
- 使用requestAnimationFrame实现动画
- 对象池管理子弹和敌人
- 高效的碰撞检测算法

## 许可证

MIT License

## 作者

itzoomixhk

## 致谢

致敬经典《魂斗罗》游戏，本作品为学习和致敬目的制作。
