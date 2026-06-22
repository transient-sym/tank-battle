# 🎮 坦克大战 (Tank Battle)

一个使用原生 HTML5 Canvas + JavaScript 实现的经典坦克大战游戏，无需任何框架，打开浏览器即可游玩。

## 🚀 在线试玩

GitHub Pages 地址：https://transient-sym.github.io/tank-battle

## 🎯 游戏玩法

- **移动**：WASD 或方向键 ↑↓←→
- **射击**：空格键
- **目标**：消灭所有敌方坦克，保护基地不被摧毁
- **胜利条件**：消灭每关所有敌人后进入下一关
- **失败条件**：生命耗尽或基地被摧毁

## 🛠️ 本地运行

直接双击 `index.html`，或用任意静态服务器打开：

```bash
# Python 3
python -m http.server 8000

# Node.js
npx serve .
```

然后在浏览器访问 `http://localhost:8000`。

## ✨ 特性

- 经典像素风格坦克大战
- 玩家坦克、敌方 AI 坦克
- 砖墙、钢墙、基地等地形
- 子弹碰撞、爆炸粒子效果
- 多关卡递进难度
- 得分、生命、关卡 UI 显示

## 📁 文件结构

```
.
├── index.html    # 游戏主文件（HTML + CSS + JS）
└── README.md     # 项目说明
```

## 📄 许可证

MIT License
