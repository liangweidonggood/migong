# CLAUDE.md

## 项目概述

恐怖迷宫小游戏 — 第一人称恐怖冒险游戏，单 HTML 文件零依赖。

## 技术架构

- **渲染:** Canvas 2D + 射线投射（Raycasting）
- **音频:** Web Audio API（程序化生成音效）
- **迷宫生成:** 递归回溯算法，7×7 无限区块扩展

## 文件结构

```
maze.html   ← 唯一源文件，包含所有 HTML/CSS/JS
```

## 关键常量

- `MAZE_SIZE = 32` — 每区块 32×32 格子
- `CELL_SIZE = 64` — 每格 64 像素

## 模块

| 类/对象 | 职责 |
|---------|------|
| `MazeGenerator` | 迷宫生成与缓存 |
| `Raycaster` | 第一人称射线投射渲染 |
| `Player` | 玩家状态/移动/战斗/装备 |
| `Monster` | 怪物 AI 与属性 |
| `monsterManager` | 怪物出生与更新管理 |
| `SafetyZone` | 安全点物品生成 |
| `ItemSystem` | 武器/盾牌/护甲/靴子数据 |
| `AudioManager` | Web Audio 音效播放 |
| `GAME` | 游戏状态（playing/dead/paused） |

## 开发

```bash
# 本地运行
open maze.html   # macOS
start maze.html  # Windows
```

## Git 工作流

- 所有 AI 生成的设计文档存放在 `.claude/docs/` 目录下
- 规格文档: `.claude/docs/superpowers/specs/`
- 实施计划: `.claude/docs/superpowers/plans/`
