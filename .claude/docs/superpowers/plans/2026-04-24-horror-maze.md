# 恐怖迷宫小游戏 - Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 实现一个可运行的第一人称恐怖迷宫 Web 游戏，零依赖单 HTML 文件

**Architecture:** 射线投射（Raycasting）伪 3D 渲染 + Canvas 2D + Web Audio API，单文件内嵌所有 JS/CSS

**Tech Stack:** 原生 JavaScript (ES6+)，Canvas 2D，Web Audio API，无任何外部依赖

---

## 文件结构

```
maze.html   ← 唯一文件，包含所有 HTML/CSS/JS
```

内部模块划分（逻辑分区，非文件分隔）：
- `MazeGenerator` — 递归回溯迷宫生成
- `Raycaster` — 射线投射渲染器
- `Player` — 玩家状态/移动/战斗
- `Monster` — 怪物 AI/战斗
- `SafetyZone` — 安全点检测/物品刷新
- `ItemSystem` — 武器/盾牌/装备数据
- `AudioManager` — Web Audio 音效管理
- `Game` — 主循环/状态管理/存档

---

## Task 1: 项目骨架 - HTML + Canvas + 游戏循环

**Files:**
- Create: `maze.html`

- [ ] **Step 1: 创建 HTML 骨架，搭游戏循环**

```html
<!DOCTYPE html>
<html lang="zh">
<head>
<meta charset="UTF-8">
<title>恐怖迷宫</title>
<style>
* { margin: 0; padding: 0; box-sizing: border-box; }
body { background: #000; overflow: hidden; }
canvas { display: block; margin: 0 auto; }
#ui { position: absolute; top: 10px; left: 10px; color: #fff; font: 16px monospace; }
#stats { position: absolute; top: 10px; right: 10px; color: #fff; font: 16px monospace; text-align: right; }
#death-screen { display: none; position: absolute; top: 50%; left: 50%; transform: translate(-50%,-50%); color: red; font: 32px monospace; text-align: center; }
</style>
</head>
<body>
<canvas id="game"></canvas>
<div id="ui"></div>
<div id="stats"></div>
<div id="death-screen">你死了！<br><br>按 R 复活</div>
<script>
// ==================== GAME LOOP ====================
const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d');

function resize() {
    canvas.width = 640;
    canvas.height = 480;
    canvas.style.width = window.innerWidth + 'px';
    canvas.style.height = window.innerHeight + 'px';
}
resize();
window.addEventListener('resize', resize);

const GAME = {
    state: 'playing', // playing, dead, paused
    lastTime: 0,
    deltaTime: 0,
};

function gameLoop(timestamp) {
    GAME.deltaTime = (timestamp - GAME.lastTime) / 1000;
    GAME.lastTime = timestamp;

    if (GAME.state === 'playing') {
        update(GAME.deltaTime);
    }
    render();
    requestAnimationFrame(gameLoop);
}

function update(dt) {
    // 占位，后续填充
}

function render() {
    ctx.fillStyle = '#000';
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    // 占位，后续填充射线投射画面
}

requestAnimationFrame(gameLoop);
</script>
</body>
</html>
```

- [ ] **Step 2: 验证骨架可运行**

打开 `maze.html`，确认：
- 黑色画面，无报错
- 游戏循环正常运行（可在 console 打点验证）

---

## Task 2: 迷宫生成系统

**Files:**
- Modify: `maze.html` — 添加 `MazeGenerator` 模块

- [ ] **Step 1: 实现 MazeGenerator 类**

在 `<script>` 标签内添加：

```javascript
// ==================== MAZE GENERATOR ====================
const MAZE_SIZE = 32; // 每区块 32x32 格子
const CELL_SIZE = 64;  // 每格 64 像素

class MazeGenerator {
    constructor(seed = Date.now()) {
        this.seed = seed;
        this.cache = new Map(); // key: "chunkX,chunkY" -> maze grid
    }

    // 递归回溯生成单区块迷宫
    generateChunk(chunkX, chunkY) {
        const key = `${chunkX},${chunkY}`;
        if (this.cache.has(key)) return this.cache.get(key);

        const width = MAZE_SIZE;
        const height = MAZE_SIZE;
        const grid = Array.from({ length: height }, () => Array(width).fill(1)); // 1=墙

        // 递归回溯
        const stack = [];
        const startX = 1 + (Math.abs(chunkX * 7 + chunkY * 13) % (width - 2));
        const startY = 1 + (Math.abs(chunkY * 11 + chunkX * 17) % (height - 2));
        // 确保奇数坐标
        const sx = startX % 2 === 0 ? startX + 1 : startX;
        const sy = startY % 2 === 0 ? startY + 1 : startY;
        grid[sy][sx] = 0;
        stack.push([sx, sy]);

        const dirs = [[0,-2],[2,0],[0,2],[-2,0]];

        while (stack.length > 0) {
            const [cx, cy] = stack[stack.length - 1];
            const neighbors = [];
            for (const [dx, dy] of dirs) {
                const nx = cx + dx, ny = cy + dy;
                if (nx > 0 && nx < width-1 && ny > 0 && ny < height-1 && grid[ny][nx] === 1) {
                    neighbors.push([nx, ny, dx/2, dy/2]);
                }
            }
            if (neighbors.length > 0) {
                const [nx, ny, wx, wy] = neighbors[Math.floor(this._rand() * neighbors.length)];
                grid[cy + wy][cx + wx] = 0;
                grid[ny][nx] = 0;
                stack.push([nx, ny]);
            } else {
                stack.pop();
            }
        }

        // 在通道中放置安全点（2）和怪物（3）
        const intersections = this._findIntersections(grid);
        for (const [ix, iy] of intersections) {
            if (this._rand() < 0.25) {
                grid[iy][ix] = 2; // 安全点
            } else if (this._rand() < 0.30) {
                grid[iy][ix] = 3; // 怪物
            }
        }

        // 确保区块边缘有通道连通
        this._ensureEdges(grid, chunkX, chunkY);

        this.cache.set(key, grid);
        return grid;
    }

    _findIntersections(grid) {
        const result = [];
        for (let y = 1; y < grid.length - 1; y++) {
            for (let x = 1; x < grid[0].length - 1; x++) {
                if (grid[y][x] === 0) {
                    let walls = 0;
                    if (grid[y-1][x] === 1) walls++;
                    if (grid[y+1][x] === 1) walls++;
                    if (grid[y][x-1] === 1) walls++;
                    if (grid[y][x+1] === 1) walls++;
                    if (walls === 2) result.push([x, y]);
                }
            }
        }
        return result;
    }

    _ensureEdges(grid, cx, cy) {
        // 简单处理：随机在边缘开一些洞
        const w = grid[0].length;
        const h = grid.length;
        const holes = 2 + Math.floor(this._rand() * 3);
        for (let i = 0; i < holes; i++) {
            if (this._rand() < 0.5) {
                const x = Math.floor(this._rand() * (w - 2)) + 1;
                grid[0][x] = 0;
                grid[1][x] = 0;
            } else {
                const y = Math.floor(this._rand() * (h - 2)) + 1;
                grid[y][0] = 0;
                grid[y][1] = 0;
            }
        }
    }

    _rand() {
        this.seed = (this.seed * 9301 + 49297) % 233280;
        return this.seed / 233280;
    }

    // 获取某像素坐标对应的区块
    getChunkKey(pixelX, pixelY) {
        const chunkX = Math.floor(pixelX / (MAZE_SIZE * CELL_SIZE));
        const chunkY = Math.floor(pixelY / (MAZE_SIZE * CELL_SIZE));
        return { chunkX, chunkY };
    }

    // 获取像素坐标在区块内的局部坐标（像素）
    getLocalPos(pixelX, pixelY) {
        const chunkX = Math.floor(pixelX / (MAZE_SIZE * CELL_SIZE));
        const chunkY = Math.floor(pixelY / (MAZE_SIZE * CELL_SIZE));
        return {
            localX: pixelX - chunkX * MAZE_SIZE * CELL_SIZE,
            localY: pixelY - chunkY * MAZE_SIZE * CELL_SIZE,
        };
    }
}
```

- [ ] **Step 2: 验证迷宫生成**

在 `gameLoop` 前添加测试代码：
```javascript
const maze = new MazeGenerator(12345);
const testGrid = maze.generateChunk(0, 0);
console.log('Grid 32x32:', testGrid.length === 32 && testGrid[0].length === 32);
console.log('Has paths:', testGrid.some(row => row.includes(0)));
console.log('Has walls:', testGrid.some(row => row.includes(1)));
```

打开页面，console 无报错即为通过。

---

## Task 3: 射线投射渲染器

**Files:**
- Modify: `maze.html` — 添加 `Raycaster` 模块

- [ ] **Step 1: 实现射线投射（Raycasting）渲染**

```javascript
// ==================== RAYCASTER ====================
class Raycaster {
    constructor(canvas, ctx) {
        this.canvas = canvas;
        this.ctx = ctx;
        this.fov = Math.PI / 3; // 60度视场角
        this.numRays = 320;     // 射线数量
        this.maxDepth = 20 * CELL_SIZE; // 最大渲染距离
        this.wallColors = {
            1: '#3a3a4a',    // 普通墙
            2: '#4a6a3a',    // 安全点墙
        };
    }

    render(playerX, playerY, playerAngle, grid, chunkX, chunkY) {
        const { width, height } = this.canvas;
        const halfHeight = height / 2;

        // 绘制天空和地面
        this.ctx.fillStyle = '#0a0a12';
        this.ctx.fillRect(0, 0, width, halfHeight);
        this.ctx.fillStyle = '#1a1a1a';
        this.ctx.fillRect(0, halfHeight, width, halfHeight);

        // 获取当前区块的局部坐标
        const localX = playerX - chunkX * MAZE_SIZE * CELL_SIZE;
        const localY = playerY - chunkY * MAZE_SIZE * CELL_SIZE;

        const rayWidth = width / this.numRays;

        for (let i = 0; i < this.numRays; i++) {
            const rayAngle = playerAngle - this.fov / 2 + (i / this.numRays) * this.fov;
            const dist = this._castRay(localX, localY, rayAngle, grid);
            const correctedDist = dist * Math.cos(rayAngle - playerAngle);

            const wallHeight = Math.min(height * 2, (height / correctedDist) * CELL_SIZE * 0.8);
            const wallTop = halfHeight - wallHeight / 2;

            // 根据距离计算颜色明暗
            const brightness = Math.max(0.2, 1 - correctedDist / this.maxDepth);
            const shade = Math.floor(brightness * 80 + 40);

            this.ctx.fillStyle = `rgb(${shade},${shade},${shade + 10})`;
            this.ctx.fillRect(i * rayWidth, wallTop, rayWidth + 1, wallHeight);
        }
    }

    _castRay(px, py, angle, grid) {
        const dx = Math.cos(angle);
        const dy = Math.sin(angle);
        let x = px, y = py;
        const step = 8; // 步进像素

        for (let d = 0; d < this.maxDepth; d += step) {
            x += dx * step;
            y += dy * step;

            const cellX = Math.floor(x / CELL_SIZE);
            const cellY = Math.floor(y / CELL_SIZE);

            if (cellX < 0 || cellX >= MAZE_SIZE || cellY < 0 || cellY >= MAZE_SIZE) {
                return d;
            }
            if (grid[cellY][cellX] === 1 || grid[cellY][cellX] === 2) {
                return d;
            }
        }
        return this.maxDepth;
    }
}

const raycaster = new Raycaster(canvas, ctx);
```

- [ ] **Step 2: 更新 render 函数，调用 Raycaster**

将 Task 1 的 `render()` 函数替换为：

```javascript
function render() {
    ctx.fillStyle = '#000';
    ctx.fillRect(0, 0, canvas.width, canvas.height);

    const { chunkX, chunkY } = maze.getChunkKey(player.x, player.y);
    const grid = maze.generateChunk(chunkX, chunkY);

    raycaster.render(player.x, player.y, player.angle, grid, chunkX, chunkY);
    updateUI();
}
```

- [ ] **Step 3: 添加 Player mock 对象供渲染测试**

在 `gameLoop` 前添加：
```javascript
const player = { x: 96, y: 96, angle: 0 };
```

打开页面，应能看到第一人称迷宫画面（灰色墙壁）。

---

## Task 4: 玩家移动与碰撞检测

**Files:**
- Modify: `maze.html` — 扩展 Player 和 update 逻辑

- [ ] **Step 1: 添加 WASD + 鼠标控制**

```javascript
// ==================== PLAYER INPUT ====================
const keys = { w: false, a: false, s: false, d: false, space: false, e: false };

window.addEventListener('keydown', e => {
    if (e.key === 'w' || e.key === 'W') keys.w = true;
    if (e.key === 'a' || e.key === 'A') keys.a = true;
    if (e.key === 's' || e.key === 'S') keys.s = true;
    if (e.key === 'd' || e.key === 'D') keys.d = true;
    if (e.code === 'Space') { keys.space = true; e.preventDefault(); }
    if (e.key === 'e' || e.key === 'E') keys.e = true;
});

window.addEventListener('keyup', e => {
    if (e.key === 'w' || e.key === 'W') keys.w = false;
    if (e.key === 'a' || e.key === 'A') keys.a = false;
    if (e.key === 's' || e.key === 'S') keys.s = false;
    if (e.key === 'd' || e.key === 'D') keys.d = false;
    if (e.code === 'Space') keys.space = false;
    if (e.key === 'e' || e.key === 'E') keys.e = false;
});

window.addEventListener('mousemove', e => {
    if (document.pointerLockElement === canvas) {
        player.angle += e.movementX * 0.002;
    }
});

canvas.addEventListener('click', () => {
    canvas.requestPointerLock();
});
```

- [ ] **Step 2: 实现玩家移动和碰撞检测**

```javascript
// ==================== PLAYER ====================
class Player {
    constructor(x, y) {
        this.x = x;
        this.y = y;
        this.angle = 0;
        this.speed = 180; // 像素/秒
        this.radius = 12; // 碰撞半径
        this.hp = 20;
        this.maxHp = 20;
        this.defense = 2;
        this.attack = 3;
        this.weapon = null;
        this.shield = null;
        this.armor = null;
        this.boots = null;
        this.kills = 0;
        this.distance = 0;
        this.safetyZonesVisited = []; // 记录已访问的安全点坐标
        this.invincible = false;
        this.invincibleTimer = 0;
    }

    update(dt, keys, grid) {
        if (this.invincible) {
            this.invincibleTimer -= dt;
            if (this.invincibleTimer <= 0) this.invincible = false;
        }

        let moveX = 0, moveY = 0;
        const cos = Math.cos(this.angle);
        const sin = Math.sin(this.angle);

        if (keys.w) { moveX += cos * this.speed * dt; moveY += sin * this.speed * dt; }
        if (keys.s) { moveX -= cos * this.speed * dt; moveY -= sin * this.speed * dt; }

        const bootsMult = this.boots ? (this.boots.id === 'speed-boots' ? 1.5 : 1) : 1;
        moveX *= bootsMult;
        moveY *= bootsMult;

        // 碰撞检测（简化为检查目标点是否为墙）
        const newX = this.x + moveX;
        const newY = this.y + moveY;

        if (!this._isWall(newX, this.y, grid)) this.x = newX;
        if (!this._isWall(this.x, newY, grid)) this.y = newY;

        this.distance += Math.sqrt(moveX * moveX + moveY * moveY);
    }

    _isWall(px, py, grid) {
        const cellX = Math.floor(px / CELL_SIZE);
        const cellY = Math.floor(py / CELL_SIZE);
        if (cellX < 0 || cellX >= MAZE_SIZE || cellY < 0 || cellY >= MAZE_SIZE) return true;
        return grid[cellY][cellX] === 1;
    }

    takeDamage(amount) {
        if (this.invincible) return;
        let final = amount - this.defense;
        if (final < 1) final = 1;
        this.hp -= final;
        audioManager.play('hurt');
        if (this.hp <= 0) {
            this.hp = 0;
            GAME.state = 'dead';
            document.getElementById('death-screen').style.display = 'block';
            audioManager.play('death');
        }
    }

    respawn(safetyZones) {
        if (safetyZones.length === 0) return;
        const zone = safetyZones[Math.floor(Math.random() * safetyZones.length)];
        this.x = zone.x * CELL_SIZE + CELL_SIZE / 2;
        this.y = zone.y * CELL_SIZE + CELL_SIZE / 2;
        this.hp = Math.floor(this.maxHp / 2);
        this.invincible = true;
        this.invincibleTimer = 3;
        // 装备掉落：保留武器，其他置空
        this.shield = null;
        this.armor = null;
        this.boots = null;
        this.defense = 2;
        this.attack = 3;
        GAME.state = 'playing';
        document.getElementById('death-screen').style.display = 'none';
        audioManager.play('respawn');
    }

    getTotalAttack() {
        return this.attack + (this.weapon ? this.weapon.attack : 0);
    }
}
```

- [ ] **Step 3: 更新 gameLoop 中的 update 函数**

```javascript
function update(dt) {
    const { chunkX, chunkY } = maze.getChunkKey(player.x, player.y);
    const grid = maze.generateChunk(chunkX, chunkY);
    player.update(dt, keys, grid);
}
```

- [ ] **Step 4: 验证**

打开页面，鼠标点击锁定后 WASD 移动，视角跟随鼠标转动。穿墙应被阻挡。

---

## Task 5: 怪物系统

**Files:**
- Modify: `maze.html` — 添加 Monster 类和怪物 AI

- [ ] **Step 1: 实现 Monster 类**

```javascript
// ==================== MONSTER ====================
class Monster {
    constructor(x, y) {
        this.x = x;
        this.y = y;
        this.hp = 40;
        this.maxHp = 40;
        this.attack = 5;
        this.speed = 60; // 像素/秒
        this.radius = 16;
        this.active = true;
        this.lastAttack = 0;
        this.attackCooldown = 1.0; // 秒
    }

    update(dt, playerX, playerY, grid) {
        if (!this.active) return;

        const dx = playerX - this.x;
        const dy = playerY - this.y;
        const dist = Math.sqrt(dx * dx + dy * dy);

        // 检测玩家血量安全点
        const cellX = Math.floor(this.x / CELL_SIZE);
        const cellY = Math.floor(this.y / CELL_SIZE);
        const playerCellX = Math.floor(playerX / CELL_SIZE);
        const playerCellY = Math.floor(playerY / CELL_SIZE);

        // 安全点内怪物不追击
        if (grid[playerCellY] && grid[playerCellY][playerCellX] === 2) return;
        if (cellX === playerCellX && cellY === playerCellY) return;

        // 视野范围 200 像素
        const sightRange = 200;

        if (dist < sightRange && dist > 20) {
            // 追逐玩家
            const nx = this.x + (dx / dist) * this.speed * dt;
            const ny = this.y + (dy / dist) * this.speed * dt;
            if (!this._isWall(nx, ny, grid)) {
                this.x = nx;
                this.y = ny;
            }
        }

        // 攻击玩家（距离 < 30）
        if (dist < 30) {
            this.lastAttack += dt;
            if (this.lastAttack >= this.attackCooldown) {
                this.lastAttack = 0;
                player.takeDamage(this.attack);
                audioManager.play('monster-attack');
            }
        }
    }

    _isWall(px, py, grid) {
        const cellX = Math.floor(px / CELL_SIZE);
        const cellY = Math.floor(py / CELL_SIZE);
        if (cellX < 0 || cellX >= MAZE_SIZE || cellY < 0 || cellY >= MAZE_SIZE) return true;
        return grid[cellY][cellX] === 1 || grid[cellY][cellX] === 2;
    }

    takeDamage(amount) {
        this.hp -= amount;
        audioManager.play('hit');
        if (this.hp <= 0) {
            this.active = false;
            player.kills++;
        }
    }
}
```

- [ ] **Step 2: 实现怪物管理器**

```javascript
// ==================== MONSTER MANAGER ====================
const monsterManager = {
    monsters: [],

    spawn(grid) {
        for (let y = 0; y < grid.length; y++) {
            for (let x = 0; x < grid[0].length; x++) {
                if (grid[y][x] === 3) {
                    this.monsters.push(new Monster(
                        x * CELL_SIZE + CELL_SIZE / 2,
                        y * CELL_SIZE + CELL_SIZE / 2
                    ));
                }
            }
        }
    },

    update(dt, playerX, playerY, grid) {
        for (const m of this.monsters) {
            m.update(dt, playerX, playerY, grid);
        }
    },

    getNearMonster(playerX, playerY, range) {
        for (const m of this.monsters) {
            if (!m.active) continue;
            const dx = m.x - playerX;
            const dy = m.y - playerY;
            if (Math.sqrt(dx*dx + dy*dy) < range) return m;
        }
        return null;
    }
};
```

- [ ] **Step 3: 在 update 中集成怪物管理，在 render 前添加战斗攻击逻辑**

在 `update()` 函数末尾添加：
```javascript
monsterManager.update(dt, player.x, player.y, grid);
```

在 `render()` 函数开头 `raycaster.render` 之前添加玩家攻击逻辑：
```javascript
// 玩家攻击
if (keys.space) {
    const target = monsterManager.getNearMonster(player.x, player.y, 50);
    if (target) {
        target.takeDamage(player.getTotalAttack());
    }
    keys.space = false; // 防连按
}
```

- [ ] **Step 4: 验证**

站在怪物附近按空格，怪物血量减少，死亡后消失。

---

## Task 6: 安全点系统

**Files:**
- Modify: `maze.html` — 扩展 SafetyZone 和物品系统

- [ ] **Step 1: 实现 SafetyZone 类**

```javascript
// ==================== SAFETY ZONE ====================
class SafetyZone {
    constructor(x, y) {
        this.x = x;
        this.y = y;
        this.items = [];
        this.generated = false;
    }

    generateItems() {
        if (this.generated) return;
        this.generated = true;
        const count = 1 + Math.floor(Math.random() * 3);
        for (let i = 0; i < count; i++) {
            this.items.push(ItemSystem.randomItem());
        }
    }
}

const safetyZones = []; // 全局安全点列表
```

- [ ] **Step 2: 扫描安全点并收集坐标**

在 `maze.generateChunk` 返回后，添加安全点收集逻辑。修改 `render` 函数中生成 grid 后的部分：

```javascript
// 收集安全点坐标（用于死亡复活）
safetyZones.length = 0;
for (let y = 0; y < grid.length; y++) {
    for (let x = 0; x < grid[0].length; x++) {
        if (grid[y][x] === 2) {
            safetyZones.push({ x, y, chunkX, chunkY });
        }
    }
}
```

- [ ] **Step 3: 物品系统 ItemSystem**

```javascript
// ==================== ITEM SYSTEM ====================
const ItemSystem = {
    weapons: [
        { id: 'spear', name: '长矛', attack: 8, type: 'weapon' },
        { id: 'dagger', name: '短刀', attack: 5, type: 'weapon' },
        { id: 'greatsword', name: '双手剑', attack: 15, type: 'weapon' },
        { id: 'bow', name: '弓箭', attack: 12, type: 'weapon', ranged: true },
    ],
    shields: [
        { id: 'wood-shield', name: '木盾', defense: 5, blockChance: 0.30, type: 'shield' },
        { id: 'iron-shield', name: '铁盾', defense: 10, blockChance: 0.40, type: 'shield' },
        { id: 'magic-shield', name: '魔盾', defense: 15, blockChance: 0.50, type: 'shield' },
    ],
    armors: [
        { id: 'leather', name: '皮甲', defense: 3, type: 'armor' },
        { id: 'chain', name: '锁甲', defense: 7, type: 'armor' },
    ],
    boots: [
        { id: 'speed-boots', name: '速度之靴', speedBonus: 1.5, type: 'boots' },
    ],

    randomItem() {
        const r = Math.random();
        if (r < 0.4) return { ...this.weapons[Math.floor(Math.random() * this.weapons.length)] };
        if (r < 0.6) return { ...this.shields[Math.floor(Math.random() * this.shields.length)] };
        if (r < 0.8) return { ...this.armors[Math.floor(Math.random() * this.armors.length)] };
        return { ...this.boots[Math.floor(Math.random() * this.boots.length)] };
    }
};

// 当前安全点物品（显示在屏幕上）
let nearbyItems = [];
```

- [ ] **Step 4: 安全点检测与物品拾取**

修改 `update` 函数，添加：

```javascript
// 安全点检测
const pCellX = Math.floor(player.x / CELL_SIZE) % MAZE_SIZE;
const pCellY = Math.floor(player.y / CELL_SIZE) % MAZE_SIZE;
// 确保非负
const cx = ((pCellX % MAZE_SIZE) + MAZE_SIZE) % MAZE_SIZE;
const cy = ((pCellY % MAZE_SIZE) + MAZE_SIZE) % MAZE_SIZE;

if (grid[cy] && grid[cy][cx] === 2) {
    // 玩家在安全点
    let zone = safetyZones.find(z => z.x === cx && z.y === cy && z.chunkX === chunkX && z.chunkY === chunkY);
    if (!zone) {
        zone = new SafetyZone(cx, cy);
        zone.generateItems();
        safetyZones.push({ ...zone, chunkX, chunkY });
    }
    nearbyItems = zone.items;

    // 记录已访问（用于复活）
    const key = `${chunkX},${chunkY},${cx},${cy}`;
    if (!player.safetyZonesVisited.some(z => z.key === key)) {
        player.safetyZonesVisited.push({ key, x: cx, y: cy, chunkX, chunkY });
    }
} else {
    nearbyItems = [];
}

// 拾取物品
if (keys.e && nearbyItems.length > 0) {
    const item = nearbyItems.pop();
    if (item.type === 'weapon') player.weapon = item;
    else if (item.type === 'shield') player.shield = item;
    else if (item.type === 'armor') player.armor = item;
    else if (item.type === 'boots') player.boots = item;
    // 更新防御力
    player.defense = 2 + (player.shield ? player.shield.defense : 0) + (player.armor ? player.armor.defense : 0);
    audioManager.play('pickup');
    keys.e = false;
}
```

- [ ] **Step 5: 死亡复活**

在 `Player` 的 `respawn` 方法中更新复活逻辑：

```javascript
respawn() {
    // 从已访问的安全点中随机选一个
    if (player.safetyZonesVisited.length === 0) {
        // 没有任何已访问安全点，随机初始化一个
        player.x = MAZE_SIZE * CELL_SIZE * 0.5;
        player.y = MAZE_SIZE * CELL_SIZE * 0.5;
    } else {
        const zone = player.safetyZonesVisited[Math.floor(Math.random() * player.safetyZonesVisited.length)];
        player.x = zone.x * CELL_SIZE + CELL_SIZE / 2 + zone.chunkX * MAZE_SIZE * CELL_SIZE;
        player.y = zone.y * CELL_SIZE + CELL_SIZE / 2 + zone.chunkY * MAZE_SIZE * CELL_SIZE;
    }
    this.hp = Math.floor(this.maxHp / 2);
    this.invincible = true;
    this.invincibleTimer = 3;
    // 装备掉落
    this.shield = null;
    this.armor = null;
    this.boots = null;
    this.defense = 2;
    this.attack = 3;
    GAME.state = 'playing';
    document.getElementById('death-screen').style.display = 'none';
    audioManager.play('respawn');
}
```

在死亡画面上按 R 复活，添加监听：

```javascript
window.addEventListener('keydown', e => {
    if (e.key === 'r' || e.key === 'R') {
        if (GAME.state === 'dead') {
            player.respawn();
        }
    }
    // ... 之前的 keydown 处理
});
```

---

## Task 7: 音效系统

**Files:**
- Modify: `maze.html` — 添加 AudioManager

- [ ] **Step 1: 实现 Web Audio 音效系统**

```javascript
// ==================== AUDIO MANAGER ====================
class AudioManager {
    constructor() {
        this.ctx = new (window.AudioContext || window.webkitAudioContext)();
        this.masterGain = this.ctx.createGain();
        this.bgmGain = this.ctx.createGain();
        this.sfxGain = this.ctx.createGain();
        this.masterGain.connect(this.ctx.destination);
        this.bgmGain.connect(this.masterGain);
        this.sfxGain.connect(this.masterGain);

        this.sounds = {};
        this.bgm = null;
        this.masterGain.gain.value = 0.8;
        this.bgmGain.gain.value = 0.5;
        this.sfxGain.gain.value = 0.8;

        this._generateSounds();
    }

    _generateSounds() {
        // 使用振荡器生成程序化音效
        this.sounds = {
            step: this._makeBuffer(this._stepSound.bind(this)),
            attack: this._makeBuffer(this._attackSound.bind(this)),
            hurt: this._makeBuffer(this._hurtSound.bind(this)),
            death: this._makeBuffer(this._deathSound.bind(this)),
            respawn: this._makeBuffer(this._respawnSound.bind(this)),
            pickup: this._makeBuffer(this._pickupSound.bind(this)),
            'monster-attack': this._makeBuffer(this._monsterAttackSound.bind(this)),
            hit: this._makeBuffer(this._hitSound.bind(this)),
            ambient: this._makeBuffer(this._ambientSound.bind(this)),
        };
    }

    _makeBuffer(generator) {
        return generator();
    }

    _stepSound() {
        const duration = 0.15;
        const sampleRate = this.ctx.sampleRate;
        const buffer = this.ctx.createBuffer(1, sampleRate * duration, sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < data.length; i++) {
            data[i] = (Math.random() * 2 - 1) * Math.exp(-i / (sampleRate * 0.05));
        }
        return buffer;
    }

    _attackSound() {
        const duration = 0.3;
        const sampleRate = this.ctx.sampleRate;
        const buffer = this.ctx.createBuffer(1, sampleRate * duration, sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < data.length; i++) {
            const t = i / sampleRate;
            const freq = 200 + 400 * Math.exp(-t * 10);
            data[i] = Math.sin(2 * Math.PI * freq * t) * Math.exp(-t * 8);
        }
        return buffer;
    }

    _hurtSound() {
        const duration = 0.4;
        const sampleRate = this.ctx.sampleRate;
        const buffer = this.ctx.createBuffer(1, sampleRate * duration, sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < data.length; i++) {
            const t = i / sampleRate;
            data[i] = Math.sin(2 * Math.PI * 150 * t) * Math.exp(-t * 5) * 0.5;
            data[i] += Math.sin(2 * Math.PI * 80 * t) * Math.exp(-t * 8) * 0.3;
        }
        return buffer;
    }

    _deathSound() {
        const duration = 1.0;
        const sampleRate = this.ctx.sampleRate;
        const buffer = this.ctx.createBuffer(1, sampleRate * duration, sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < data.length; i++) {
            const t = i / sampleRate;
            data[i] = Math.sin(2 * Math.PI * 100 * t) * Math.exp(-t * 3) * 0.4;
            data[i] += Math.sin(2 * Math.PI * 50 * t) * Math.exp(-t * 4) * 0.3;
        }
        return buffer;
    }

    _respawnSound() {
        const duration = 0.6;
        const sampleRate = this.ctx.sampleRate;
        const buffer = this.ctx.createBuffer(1, sampleRate * duration, sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < data.length; i++) {
            const t = i / sampleRate;
            const freq = 300 + 600 * t;
            data[i] = Math.sin(2 * Math.PI * freq * t) * Math.min(1, t * 5) * 0.3;
        }
        return buffer;
    }

    _pickupSound() {
        const duration = 0.3;
        const sampleRate = this.ctx.sampleRate;
        const buffer = this.ctx.createBuffer(1, sampleRate * duration, sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < data.length; i++) {
            const t = i / sampleRate;
            const freq = 600 + 200 * t;
            data[i] = Math.sin(2 * Math.PI * freq * t) * Math.exp(-t * 6) * 0.3;
        }
        return buffer;
    }

    _monsterAttackSound() {
        const duration = 0.5;
        const sampleRate = this.ctx.sampleRate;
        const buffer = this.ctx.createBuffer(1, sampleRate * duration, sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < data.length; i++) {
            const t = i / sampleRate;
            data[i] = (Math.random() * 2 - 1) * Math.exp(-t * 4) * 0.3;
            data[i] += Math.sin(2 * Math.PI * 60 * t) * Math.exp(-t * 3) * 0.4;
        }
        return buffer;
    }

    _hitSound() {
        const duration = 0.2;
        const sampleRate = this.ctx.sampleRate;
        const buffer = this.ctx.createBuffer(1, sampleRate * duration, sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < data.length; i++) {
            const t = i / sampleRate;
            data[i] = Math.sin(2 * Math.PI * 250 * t) * Math.exp(-t * 12) * 0.4;
        }
        return buffer;
    }

    _ambientSound() {
        const duration = 4.0;
        const sampleRate = this.ctx.sampleRate;
        const buffer = this.ctx.createBuffer(1, sampleRate * duration, sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < data.length; i++) {
            const t = i / sampleRate;
            data[i] = Math.sin(2 * Math.PI * 40 * t) * 0.05;
            data[i] += Math.sin(2 * Math.PI * 60 * t) * 0.03;
            data[i] += (Math.random() * 2 - 1) * 0.02 * Math.sin(t * 0.5);
        }
        return buffer;
    }

    play(name) {
        if (!this.sounds[name]) return;
        if (this.ctx.state === 'suspended') this.ctx.resume();
        const source = this.ctx.createBufferSource();
        source.buffer = this.sounds[name];
        source.connect(name === 'ambient' ? this.bgmGain : this.sfxGain);
        source.start();
    }

    setMaster(v) { this.masterGain.gain.value = v; }
    setBGM(v) { this.bgmGain.gain.value = v; }
    setSFX(v) { this.sfxGain.gain.value = v; }
}

const audioManager = new AudioManager();
```

- [ ] **Step 2: 在 UI 上添加音量控制**

在 `updateUI` 函数中添加音量滑块显示（通过悬浮菜单）。同时在死亡和复活时触发音效。

- [ ] **Step 3: 验证**

音效在操作时触发，无报错即为通过。

---

## Task 8: UI 系统

**Files:**
- Modify: `maze.html` — 完善 UI 布局和显示

- [ ] **Step 1: 实现 updateUI 函数**

```javascript
// ==================== UI ====================
function updateUI() {
    const ui = document.getElementById('ui');
    const stats = document.getElementById('stats');

    const hpPercent = (player.hp / player.maxHp) * 100;
    const hpBar = '█'.repeat(Math.ceil(hpPercent / 10)) + '░'.repeat(10 - Math.ceil(hpPercent / 10));

    ui.innerHTML = `
        HP: [${hpBar}] ${player.hp}/${player.maxHp}<br>
        武器: ${player.weapon ? player.weapon.name : '徒手'} (+${player.getTotalAttack()})<br>
        防御: ${player.defense}<br>
        ${player.invincible ? '<span style="color:yellow">无敌 ' + player.invincibleTimer.toFixed(1) + 's</span>' : ''}
    `;

    const distanceM = Math.floor(player.distance / CELL_SIZE);
    stats.innerHTML = `
        探索: ${distanceM}m<br>
        击杀: ${player.kills}<br>
        <button onclick="toggleVolume()" style="background:#333;color:#fff;border:none;padding:4px 8px;cursor:pointer">音量</button>
        <div id="volume-panel" style="display:none;position:absolute;right:10px;top:60px;background:#222;padding:10px;border:1px solid #444;">
            Master: <input type="range" id="vol-master" min="0" max="100" value="80" onchange="audioManager.setMaster(this.value/100)"><br>
            BGM: <input type="range" id="vol-bgm" min="0" max="100" value="50" onchange="audioManager.setBGM(this.value/100)"><br>
            SFX: <input type="range" id="vol-sfx" min="0" max="100" value="80" onchange="audioManager.setSFX(this.value/100)">
        </div>
    `;

    // 显示附近物品
    if (nearbyItems.length > 0) {
        stats.innerHTML += `<br><span style="color:#4f4">附近物品: </span>`;
        for (const item of nearbyItems) {
            stats.innerHTML += `<span style="color:#ff4">[${item.name}]</span> `;
        }
        stats.innerHTML += `<br><span style="color:#aaa">按 E 拾取</span>`;
    }
}

function toggleVolume() {
    const panel = document.getElementById('volume-panel');
    panel.style.display = panel.style.display === 'none' ? 'block' : 'none';
}
```

- [ ] **Step 2: 添加移动时的脚步声**

在 `Player.update` 开头添加脚步声计时：

```javascript
this.stepTimer = (this.stepTimer || 0) + dt;
if ((moveX !== 0 || moveY !== 0) && this.stepTimer > 0.4) {
    this.stepTimer = 0;
    audioManager.play('step');
}
```

- [ ] **Step 3: 渲染无敌闪烁效果**

在 `render()` 函数中，玩家无敌时叠加闪烁效果：

```javascript
// 无敌闪烁
if (player.invincible && Math.floor(Date.now() / 100) % 2 === 0) {
    ctx.fillStyle = 'rgba(255,255,0,0.3)';
    ctx.fillRect(0, 0, canvas.width, canvas.height);
}
```

---

## Task 9: 整合调试与验收

**Files:**
- Modify: `maze.html` — 整合所有模块，修复问题

- [ ] **Step 1: 整合所有模块到一个完整 HTML 文件**

确保加载顺序：
1. HTML skeleton + CSS
2. Constants (MAZE_SIZE, CELL_SIZE)
3. MazeGenerator
4. Raycaster
5. ItemSystem + SafetyZone
6. Monster + MonsterManager
7. Player
8. AudioManager
9. Input handlers
10. Game state (GAME, canvas, ctx)
11. gameLoop + update + render
12. updateUI + toggleVolume
13. requestAnimationFrame 启动

- [ ] **Step 2: 验收检查清单**

| 检查项 | 验证方法 |
|--------|---------|
| 单 HTML 文件，零外部依赖 | 文件内无 CDN/外链 |
| 迷宫可无限探索 | 向任意方向走 10 分钟无边界 |
| WASD + 鼠标控制 | 移动、转身正常 |
| 战斗扣血 | 空格攻击怪物，怪物血量减少 |
| 死亡后随机复活 | 死亡按 R，观察复活位置 |
| 安全点内怪物不追 | 站在安全点内观察 |
| 物品随机刷新 | 多次进出安全点，物品变化 |
| 音量三通道可调 | 拖动滑块，音效音量变化 |
| 装备生效 | 拾取武器后攻击力显示增加 |

- [ ] **Step 3: 提交**

```bash
git add maze.html
git commit -m "feat: 恐怖迷宫小游戏 v1.0

- 第一人称射线投射渲染
- 无限迷宫动态生成
- 即时战斗系统
- 安全点复活机制
- 装备/武器/盾牌系统
- Web Audio 音效
- 三通道音量控制"
```

---

## 依赖关系

```
Task 1 (骨架)
    ↓
Task 2 (迷宫) → Task 3 (渲染)
    ↓
Task 4 (玩家移动) → Task 5 (怪物)
    ↓                         ↓
Task 6 (安全点/物品) ← ← ← ← ← ←
    ↓
Task 7 (音效)
    ↓
Task 8 (UI)
    ↓
Task 9 (整合验收)
```
