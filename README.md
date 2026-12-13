# 霓虹砖块 · Neon Breakout

🎮 **在线游玩 / Play Online**：<https://liudongyan13701205717-source.github.io/breakout-neon/>

霓虹赛博风的离线打砖块（Breakout）网页游戏。单文件玩法，**完全离线**，打开即玩，无任何联网请求、无账号、无后端。
Neon cyberpunk offline Breakout. Single-file, fully offline, no network requests, no accounts, no backend.

---

## 中文

### 怎么玩

#### 在线游玩（无需安装）

直接访问：<https://liudongyan13701205717-source.github.io/breakout-neon/>

> 注意：在线版本可以保存进度，但部分浏览器对 github.io 的 localStorage 有限制，建议下载到本地游玩以获得最佳体验。

#### 下载游玩（推荐，进度稳定保存）

1. 点击仓库页面右上角的 **Code** → **Download ZIP**
2. 解压后双击 `index.html` 用浏览器打开即可
3. 所有进度（最高分、成就、霓虹币、存档、自定义地图、每日/每周最佳、图鉴、统计）保存在本机浏览器中

或者直接下载 ZIP：<https://github.com/liudongyan13701205717-source/breakout-neon/archive/refs/heads/main.zip>

### 游戏模式

- **经典模式**：10 关手工关卡（虫洞 / 兵工厂 / 巡逻队 / 混沌 / 终局 BOSS），逐关解锁强化
- **无尽模式**：程序化波次 + 精英词缀，难度永无止境
- **BOSS 突袭**：连续挑战不断强化的巨型砖核（弱点核心、半血狂暴弹幕 + 狂暴 BGM）
- **每日挑战**：按日期种子生成唯一地图，挑战最高分，奖励霓虹币
- **每周挑战**：按 ISO 周种子生成唯一地图，奖励更高（150/80 币）
- **难度分层**：休闲（5命·慢速）/ 标准 / 地狱（1命·球速+15%·得分×2）
- **地图工坊**：画笔绘制自定义地图 / 分享码 / 导入导出，全部离线可用

### 操作

| 按键 / 操作 | 功能 |
| --- | --- |
| `←` `→` 或鼠标 | 移动挡板 |
| `空格` / 点击 / 触屏点按 | 发射小球 |
| `F` / 触屏长按 | 发射激光（有冷却） |
| `G` | 能量满时释放超载 |
| 双指触屏 | 暂停 |
| `P` | 暂停 |
| `M` | 静音 |
| `Esc` | 返回主菜单 |

### 砖块类型

| 砖块 | 说明 |
| --- | --- |
| 普通 | 一击即碎 |
| 硬砖 | 需多次击碎 |
| 爆炸 | 连锁爆炸周围砖块 + 冲击波特效 |
| 坚壁 | 不可破坏 |
| 相位 | 在实体与虚影间周期性切换 |
| 引力井 | 吸引小球 |
| 再生砖 | 被击碎后一段时间再生 |
| 💎 金币 | 击碎获得霓虹币 |
| ⏱ 时间 | 击碎增加时间奖励 |
| ⚡ 闪电 | 连锁击碎整行砖块 |
| 🌀 传送门 | 成对出现，球从入口瞬移到出口 |
| 🗼 炮台 | 周期性向挡板发射弹幕，可被击毁 |
| ⇄ 巡逻 | 整排左右往返巡逻的砖块 |

### 特性

- **手机触屏适配**：点按发射 / 长按激光 / 双指暂停 / 44px 触控目标 / 震动反馈
- **程序化 BGM + 动态变化**：三模式音感；连击≥8 加速节奏；BOSS 半血切紧张变奏
- **精英词缀**：护盾（首击免伤）/ 疾走（砖块漂移）/ 分裂（死亡裂变）
- **Roguelike 霓虹协议**：每关随机增益 + 连击倍率
- **成长系统**：10 项永久升级（多球核心 / 开局护壁 / 金币磁吸 / 暴击核心…）
- **16 项成就**：地狱行者 / 完美主义 / 时空旅人 / 连击传说…
- **收集图鉴**：14 种砖块 + 6 种道具，击碎/拾取自动录入
- **生涯统计**：总局数 / 累计得分 / 击碎数 / 时长 / PERFECT
- **PERFECT 奖励**：无伤清场额外 +200 分
- **通知系统**：成就解锁、连击里程碑、能量就绪等 Toast 提示
- **视觉**：三层视差星空、霓虹网格地平线、CRT 扫描线（可关）、连击边缘泛光、反弹火花、爆炸冲击波、拖尾、碎片、震屏
- **危险区警示 / 低命心跳**：球接近底部红色脉冲，1 命时心跳音 + 暗红 vignette

### 隐私

本游戏无任何联网功能，不上传任何数据。所有进度仅保存在你自己浏览器的 `localStorage` 中。

---

## English

### How to Play

#### Online (no install)

Visit: <https://liudongyan13701205717-source.github.io/breakout-neon/>

> Note: The online version can save progress, but some browsers restrict localStorage on github.io. For the best experience, download and play locally.

#### Download (recommended, stable save)

1. Click **Code** → **Download ZIP** on the repo page
2. Extract and double-click `index.html` to play
3. All progress (high scores, achievements, credits, saves, custom maps, daily/weekly bests, codex, stats) is saved in your browser

Or download ZIP directly: <https://github.com/liudongyan13701205717-source/breakout-neon/archive/refs/heads/main.zip>

### Game Modes

- **Classic**: 10 handcrafted levels (Wormhole / Armory / Patrol / Chaos / Finale Boss) with roguelike perk unlocks
- **Endless**: Procedural waves + elite affixes, ever-increasing difficulty
- **Boss Rush**: Escalating boss cores with weak-point targeting, enrage phases and rage BGM
- **Daily Challenge**: A unique map generated from today's date
- **Weekly Challenge**: A unique map from the ISO week seed, higher credit rewards
- **Difficulty tiers**: Chill (5 lives, slower) / Normal / Hell (1 life, +15% speed, 2x score)
- **Map Editor**: Paint levels, share via codes, import/export — all offline

### Controls

| Key / Action | Function |
| --- | --- |
| `←` `→` or mouse | Move paddle |
| `Space` / click / tap | Launch ball |
| `F` / touch long-press | Fire laser (has cooldown) |
| `G` | Release overload when energy is full |
| Two-finger touch | Pause |
| `P` | Pause |
| `M` | Mute |
| `Esc` | Return to menu |

### Brick Types

| Brick | Description |
| --- | --- |
| Normal | Breaks in one hit |
| Hard | Requires multiple hits |
| Explosive | Chain-explodes nearby bricks + shockwave VFX |
| Indestructible | Cannot be destroyed |
| Phase | Cycles between solid and ghost |
| Vortex | Attracts the ball |
| Regen | Regenerates after a short delay |
| 💎 Coin | Drops neon credits when broken |
| ⏱ Time | Adds time bonus to level clear |
| ⚡ Lightning | Chain-breaks entire row |
| 🌀 Portal | Paired; teleports the ball from entry to exit |
| 🗼 Turret | Fires shots at the paddle periodically; destructible |
| ⇄ Patrol | Rows of bricks patrolling left-right |

### Features

- **Mobile touch support**: tap to launch, long-press laser, two-finger pause, 44px touch targets, vibration
- **Procedural BGM + dynamic layers**: 3 mode profiles; combo≥8 speeds tempo; boss half-HP switches to a tense rage variation
- **Elite affixes**: Shield (absorbs first hit) / Drift (bricks wander) / Split (dies into two)
- **Roguelike mods**: random per-level buffs + combo multiplier
- **Progression**: 10 permanent upgrades (multiball core / shield wall / coin magnet / crit core…)
- **16 achievements**: Hellwalker / Perfectionist / Time Traveler / Combo Legend…
- **Collection codex**: 14 bricks + 6 powerups, auto-recorded
- **Lifetime stats**: games / total score / bricks broken / time / PERFECT
- **PERFECT bonus**: +200 for a no-damage clear
- **Toasts**: achievement unlocks, combo milestones, energy ready
- **Visuals**: 3-layer parallax starfield, neon grid horizon, CRT scanlines (toggleable), combo edge glow, bounce sparks, explosion shockwaves, trails, shards, screen shake
- **Danger zone / low-life heartbeat**: red pulse near the bottom, heartbeat audio at 1 life

### Tech

- Pure HTML / CSS / JavaScript, no build step
- Physics: `matter.min.js` (Matter.js, MIT, bundled)
- Audio: WebAudio API real-time synthesis, no external audio files

### Privacy

No network requests, no data uploaded. All progress stays in your browser's `localStorage`.

---

## 文件 / Files

```
index.html        Page & UI / 页面与 UI
style.css         Styles / 样式
game.js           All game logic / 全部游戏逻辑
matter.min.js     Physics engine (3rd-party, MIT) / 物理引擎（第三方，MIT）
```

## 参与贡献 / Contributing

发现 Bug 或有新想法？欢迎提 Issue / Found a bug or have an idea? Open an Issue:

- 🐛 **Bug 反馈 / Bug report**: Open Issues → New → **Bug 反馈** template
- 💡 **功能建议 / Feature request**: Choose **功能建议** template

提 Issue 前请先搜索是否已有相似问题 / Please search existing issues before creating a new one.
