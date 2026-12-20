# Freelancer 复刻项目

一个使用 Three.js 复刻《自由枪骑兵》(Freelancer) 宇宙战斗部分的 Web 游戏项目。

## 项目简介

这是一个致敬经典太空飞行模拟游戏《自由枪骑兵》的项目，目标是在浏览器中重现其标志性的鼠标飞行控制和激烈的太空战斗体验。

### 核心特性（计划中）
- 🎮 **鼠标飞行控制** - 鼠标移动即可控制飞船，如同原作
- 🚀 **惯性飞行** - 真实的太空物理模拟
- 🔫 **多样化武器** - 能量武器、等离子炮、导弹系统
- 🤖 **智能AI** - 环绕攻击、躲避射击、编队作战
- 💥 **视觉特效** - 护盾、引擎尾焰、爆炸效果
- 📡 **完整HUD** - 雷达、锁定系统、状态显示

## 当前状态

### 已实现 ✅
- 基础 Three.js 3D 场景
- 键盘控制（WASD移动，空格射击）
- 基础碰撞检测系统
- 生命值、得分、击杀统计
- 粒子爆炸效果
- 音效支持
- 游戏状态管理（游戏结束、重新开始）

### 开发中 🚧
- 鼠标飞行控制系统
- 惯性物理引擎
- 敌人环绕AI

查看完整开发计划：[ROADMAP.md](ROADMAP.md)

## 快速开始

### 环境要求
- 现代浏览器（支持 WebGL）
- Python 3.x（用于本地服务器）

### 运行步骤

1. **克隆/下载项目**
```bash
cd e:\development\shooter
```

2. **启动本地服务器**
```bash
# Windows
.\server.bat

# 或手动运行
python -m http.server 8000
```

3. **打开浏览器**
```
http://localhost:8000/index.html
```

## 操作说明

### 当前控制（临时）
- **WASD / 方向键** - 移动飞船
- **空格** - 射击
- **R** - 游戏结束后重新开始

### 未来控制（Freelancer 风格）
- **鼠标移动** - 控制飞船转向
- **左键** - 主武器射击
- **右键** - 导弹/副武器
- **空格** - 引擎加速
- **Z** - 刹车/减速
- **Tab** - 切换锁定目标

## 项目结构

```
shooter/
├── index.html          # 游戏入口页面
├── game.js             # 游戏主逻辑
├── three.min.js        # Three.js 库 (r128)
├── sounds/             # 音效资源
│   └── laser_shot.wav  # 激光射击音效
├── server.bat          # Windows 服务器启动脚本
├── README.md           # 项目说明
└── ROADMAP.md          # 开发计划
```

## 技术栈

- **渲染引擎**: Three.js r128
- **语言**: JavaScript (ES6+)
- **音频**: Web Audio API
- **输入**: Gamepad API, Keyboard API, Mouse API

## 开发计划

项目分为 6 个开发阶段：

1. **基础飞行系统** - 鼠标控制、惯性物理、相机跟随
2. **武器系统** - 多种武器、冷却机制、弹道效果
3. **敌人AI** - 环绕攻击、躲避逻辑、编队作战
4. **战斗反馈** - 护盾系统、特效、HUD升级
5. **进阶功能** - 小行星、空间站、任务系统
6. **打磨优化** - 性能优化、视觉升级、用户体验

详细计划请查看 [ROADMAP.md](ROADMAP.md)

## 性能优化

- ✅ 几何体和材质复用（减少内存分配）
- ✅ 倒序遍历数组（安全删除元素）
- ⏳ 对象池系统（计划中）
- ⏳ LOD（细节层次）系统（计划中）

## 已知问题

- ~~射击时卡顿~~ ✅ 已修复（复用几何体）
- ~~音效无法播放~~ ✅ 已修复（需通过HTTP服务器运行）
- 当前使用键盘控制，需改为鼠标控制
- 敌人AI过于简单，只会直线冲过来

## 贡献指南

欢迎提交 Issue 和 Pull Request！

### 开发建议
1. 遵循现有代码风格
2. 性能优先（复用对象，避免频繁创建/销毁）
3. 注重玩家体验（平滑的动画，清晰的反馈）

## 致谢

- 灵感来源：《自由枪骑兵》(Freelancer) by Microsoft & Digital Anvil
- 渲染引擎：[Three.js](https://threejs.org/)

## 许可证

本项目仅用于学习和娱乐目的。

---

**开发进度追踪**: 查看 [ROADMAP.md](ROADMAP.md)  
**当前版本**: v0.2.0-alpha  
**最后更新**: 2025-10-27

---

> **License notice (2026-12-20):** this repository is licensed under the **MIT + NO CLAUDE License (MITNC-1.0)** — see [LICENSE](LICENSE). It supersedes earlier license statements in this README. Third-party components keep their original licenses. Upstream license: https://github.com/the-shop/mitnc
