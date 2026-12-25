# 余地 · INTERVAL

A game of influence. 一场关于边界的对弈。

**[开始游戏](https://liangebra.github.io/unfinished-atlas/)**

手机优先的极简抽象策略游戏，无依赖、无注册、无计时压力。

## 规则

双方在 7×7 棋盘同时选择一个空格落子。每枚棋子影响周围八格；空地由相邻棋子更多的一方控制，相等则中立。棋子本身始终归其落子方。如果双方选中同一格，该格成为中立障碍。十一轮后，控制格子更多的一方获胜。

对手在玩家选择前即确定本轮位置，使用候选行动和可能回应的评分，不读取玩家本轮选择。随机初始障碍中心对称。对局自动保存在浏览器中。

## 部署

GitHub Pages：main / root。直接打开 index.html 即可运行。

## 旧版本

原《未尽之地》沙盒保留在 [sandbox.html](https://liangebra.github.io/unfinished-atlas/sandbox.html)，其存档键与新游戏独立。

规则模拟：100 个种子、1100 个回合通过落子合法性、冲突处理、计分一致性和状态检查。
