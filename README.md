# 90烟山坦克游戏

一个经典的90烟山坦克风格HTML5游戏，使用纯HTML、CSS和JavaScript实现。

## 游戏特性

- 🎮 经典坦克游戏玩法
- ⌨️ 键盘控制（方向键/WASD移动，空格射击）
- 👾 多方向敌人生成
- 💥 爆炸特效
- 📊 分数和生命系统
- 🎨 现代化UI设计

## 本地运行

### 方法1：Python HTTP服务器
```bash
python -m http.server 3998 --bind 0.0.0.0
```

访问地址：
- 本地：`http://localhost:3998`
- 局域网：`http://[你的IP]:3998`

### 方法2：直接打开
直接用浏览器打开 `index.html` 文件

## 游戏控制

- ↑ / W - 向上移动
- ↓ / S - 向下移动
- ← / A - 向左移动
- → / D - 向右移动
- 空格键 - 发射子弹

## 游戏规则

1. 使用方向键控制绿色坦克移动
2. 按空格键发射黄色子弹
3. 消灭红色敌方坦克获得分数（每100分）
4. 避免与敌人碰撞，碰撞会损失一条生命
5. 生命值耗尽则游戏结束
6. 游戏结束后可点击"重新开始"按钮重新游戏

## 技术栈

- HTML5 Canvas
- CSS3
- 原生JavaScript（无依赖）

## 项目结构

```
.
├── index.html          # 游戏主文件（包含HTML、CSS、JavaScript）
└── README.md          # 项目说明文档
```

## Gitee仓库

仓库地址：https://gitee.com/itzoomixhk/90tank

## CloudBase部署

游戏已成功部署到CloudBase，可在线访问：

🎮 **在线游戏地址**：https://huijin-5glva7gr2f75ab34-1410833878.tcloudbaseapp.com/tankgame/

### 部署信息

- **环境ID**: huijin-5glva7gr2f75ab34
- **环境名称**: huijin
- **部署路径**: /tankgame
- **静态网站域名**: https://huijin-5glva7gr2f75ab34-1410833878.tcloudbaseapp.com
- **状态**: 已上线

### CloudBase控制台

访问CloudBase控制台管理环境：
- 静态网站托管：https://tcb.cloud.tencent.com/dev?envId=huijin-5glva7gr2f75ab34#/static-hosting
- 环境概览：https://tcb.cloud.tencent.com/dev?envId=huijin-5glva7gr2f75ab34#/overview

## 许可证

MIT License

## 作者

itzoomixhk
