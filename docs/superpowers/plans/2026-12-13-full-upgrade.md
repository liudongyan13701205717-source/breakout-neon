# 霓虹砖块 · 全面升级实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 按已批准设计为霓虹砖块添加四轨道升级：新玩法内容、手机触屏、视听打磨、成长系统。

**Architecture:** 单页浏览器游戏，全部逻辑在 `game.js`（~2040 行 IIFE），HUD 走 DOM。新功能以既有模式嵌入：砖块走 `brickSpec`+`addBrick`+`collisionStart`+`drawBrick`，持久化走 localStorage 版本化键，音效走 `voice()`/`noiseVoice()`，自动化验证走 `window.__neon` 测试钩子（`?test=1` 时启用）。

**Tech Stack:** 原生 HTML/CSS/JS + Matter.js（保持原样）+ WebAudio。

**Spec:** `docs/superpowers/specs/2026-12-13-full-upgrade-design.md`

## Global Constraints

- 完全离线、单文件玩法、`file://` 可玩；不引入任何外部资源或网络请求
- 新增 localStorage 键：`CODEX_KEY="neon-breakout-codex-v1"`、`STATS_KEY="neon-breakout-stats-v1"`、`WEEKLY_KEY="neon-breakout-weekly-v1"`；设置并入 `META_KEY` 的 `meta.settings`（缺省 `{crt:true, vibration:true}`，向后兼容）
- 新砖块 code：12=传送门、13=炮台、14=巡逻；新难度值：`"chill"|"normal"|"hell"`
- HUD 文字走 DOM，canvas 只画游戏画面；所有读取 try/catch 包裹 localStorage
- 每任务完成必须：`node --check game.js` 通过 + 浏览器验证通过 + git commit

## Review Focus

- 旧存档兼容：`meta` 无 `settings` 字段 / codex/stats 键不存在时不得抛错（Task 5 验证：清空 localStorage 后正常开局）
- 传送门死循环：球连续触碰同一对门必须被 300ms 冷却挡住（Task 1 验证）
- 巡逻砖越界：巡逻组整体位移必须钳制在左右墙内（x∈[padSide, LOGICAL_W-padSide]）（Task 1 验证）
- 触屏双触发：`touchstart` 后浏览器合成的 `click` 不得二次发射（Task 5 验证）
- 每周种子稳定性：同 ISO 周内多次刷新种子不变（Task 14 验证）

---

### Task 1: 新机制砖块（传送门/炮台/巡逻）

**Files:**
- Modify: `game.js`（brickSpec、addBrick、update、collisionStart、drawBrick、cleanupBricks）

**Interfaces:**
- Produces: `brickSpec(12..14, r)` 返回 `{type:"portal"|"turret"|"patrol", ...}`；portal 砖带 `pairId`，turret 带 `fireAt`，patrol 带 `patrolGroup`
- Produces: `update()` 内 turret 发弹用现有 `bossShots` 数组（`{x,y,vx,vy,r}` 向下）；patrol 移动经 `Body.setPosition` 每帧 ≤2px，组内砖共享 `patrolT` 相位，组 x 范围钳制 `[padSide+brickW/2, LOGICAL_W-padSide-brickW/2]`
- Produces: 传送逻辑：球碰撞 portal 且 `now > brick.portalCd` → 找同 `pairId` 另一块 → `Body.setPosition(ball, 出口中心 + 入球方向偏移 20px)`，两块砖 `portalCd = now + 300`，`sfxPower()`
- Produces: turret hp=2、patrol hp=1、portal hp=1 均可被击碎，走既有 `breakBrick`

- [ ] **Step 1:** 在 `brickSpec` 增加 case 12/13/14（颜色：portal `#818cf8`、turret `#f97316`、patrol `#38bdf8`；points 30/35/25）
- [ ] **Step 2:** `addBrick` 传递 `pairId`（spec 增补字段）/初始化 `fireAt = now + 2000 + rand*2000`；`buildLevel` 网格支持成对 portal（同数字标记 12a/12b → 用相邻同码视为一对，`pairId = r*100+c` 简化为：每行内成对出现时左块 pairId=行号，或关卡数据直接给 `code` 数组 + `pairs` 列表——采用：LEVELS 新关数据格式仍为纯数字矩阵，portal 成对规则 = 同一关卡中第 1 块与第 2 块 portal 自动配对）
- [ ] **Step 3:** `update()` 加 turret 开火（`now > fireAt` → push bossShots 向下 `vy=4+level*0.3`，重置 `fireAt = now + 2600 - level*100` 下限 1400）与 patrol 组移动
- [ ] **Step 4:** `collisionStart` 加 portal 传送分支（在 boss 判定前、pierce 之后）；`drawBrick` 加三种砖绘制（portal 画双环旋涡、turret 画炮口+充能进度、patrol 画左右箭头纹理）
- [ ] **Step 5:** `node --check game.js` → 浏览器（`?test=1`）：编辑器画 12×2/13/14 各若干 → 试玩 → 断言：球碰 portal 后位置跳到配对砖附近、turret 每 2.6s 发弹、patrol 砖 x 随时间变化且不出墙。console 零 error
- [ ] **Step 6:** Commit `feat: portal/turret/patrol bricks`

### Task 2: 经典关卡 6-10 + 关卡扩容

**Files:**
- Modify: `game.js`（LEVELS 数组、TOTAL_LEVELS）

**Interfaces:**
- Consumes: Task 1 的三种砖
- Produces: `LEVELS` 10 项（0-4 不动，新增 5-9）；`TOTAL_LEVELS = 10`

- [ ] **Step 1:** 设计 5 关：L6「虫洞」（2 对 portal+普通/硬砖）、L7「兵工厂」（3-4 turret 混排）、L8「巡逻队」（3 组 patrol 三层）、L9「混沌」（portal+turret 混合）、L10「终局」（全机制 + 既有 `level>=5` BOSS 规则改为 `>=10` 关底 BOSS——保持 `classic && level >= 5` 改为 `level >= 10`）
- [ ] **Step 2:** `node --check` → 浏览器：`startGame("classic")` 后用测试钩子逐关 `state.level` 校验 10 关可进入（直接改 LEVELS 索引调试或连打），L6/L7/L8 砖型正确出现
- [ ] **Step 3:** Commit `feat: classic levels 6-10 with new mechanics`

### Task 3: 精英词缀

**Files:**
- Modify: `game.js`（buildEndlessWave、spawnBoss/bossDamageAt、HUD、breakBrick）

**Interfaces:**
- Produces: `ELITE_AFFIXES = [{id:"shield",name:"护盾"},{id:"drift",name:"疾走"},{id:"split",name:"分裂"}]`；`applyEliteAffix()` 在无尽每第 3 波（`level % 3 === 0`）与 BOSS 层 30% 概率调用，写入 `state.affix`
- Produces: shield → 本波所有 breakable 砖 `shielded=true`（首次 hp-- 时吸收：hp 不减、`shielded=false`、白闪特效）；drift → `state.driftAmp=0.5`，`update()` 对本波砖加正弦漂移；split → breakBrick 时若 `brick.splitLeft>0` 在原位生成 2 个 hp1 普通小砖（尺寸 60%，`splitLeft=0`）
- Produces: HUD `#affix-pill`（复用 `.meta-pill` 样式），`syncHud` 更新文本

- [ ] **Step 1:** 实现词缀应用与三种行为 + HUD pill
- [ ] **Step 2:** `node --check` → 浏览器：无尽模式跑到第 3 波断言 `state.affix` 存在且对应行为生效（护盾砖首击不碎 / 砖块位置漂移 / 分裂砖死后 +2 砖）；console 零 error
- [ ] **Step 3:** Commit `feat: elite affixes (shield/drift/split)`

### Task 4: 难度分层（休闲/标准/地狱）

**Files:**
- Modify: `game.js`（META_DEFS/meta、startGame、ballSpeed、addScore、index.html、style.css）
- Test: 浏览器三难度开局对比

**Interfaces:**
- Produces: `meta.difficulty`（默认 "normal"，缺失时兼容旧档）；`DIFF_DEFS = {chill:{lives:5,speed:0.85,score:0.7,label:"休闲"}, normal:{...1,1,1}, hell:{lives:1,speed:1.15,score:2}}`
- Produces: `ballSpeed()` 乘 `DIFF.speed`；`startGame` 用 `DIFF.lives`；`addScore` 末尾 `Math.round(pts * DIFF.score)`——**注意**：保留既有 comboMult 逻辑，得分系数只乘一次
- Produces: 主菜单 mode-row 上方难度三选 pill（`#diff-row`，`localStorage` 持久）；地狱通关解锁成就 `hell`

- [ ] **Step 1:** 实现难度定义、meta 持久、菜单选择 UI、三处数值接入
- [ ] **Step 2:** `node --check` → 浏览器：切地狱开局断言 lives=1 且 `ballSpeed()`≈6.9（6×1.15，钩子有 `ballSpeed()`）；切休闲 lives=5；刷新页面难度保持；console 零 error
- [ ] **Step 3:** Commit `feat: difficulty tiers (chill/normal/hell)`

### Task 5: 手机触屏 + 震动 + 移动布局

**Files:**
- Modify: `game.js`（touch 事件、vibrate）、`index.html`（viewport 检查）、`style.css`（@media）

**Interfaces:**
- Produces: `touchstart` 单指：playing+stuck→`launchBall()`，并记录 `touchHeldSince`；按住 ≥400ms 且激光就绪→`fireLaser()`（每接触一次只发一发，`touchFired` 标记）；双指（`e.touches.length>=2`）→`togglePause()`
- Produces: 防双触发：`touchstart` 里 `e.preventDefault()`（canvas 已是 passive:false 的 touchmove，touchstart 同样注册 passive:false），避免合成 click
- Produces: `vibrate(pattern)` 包装：`meta.settings.vibration` 开且 `navigator.vibrate` 存在才调用；掉命 200ms、BOSS 死亡 [100,50,100]
- Produces: CSS `@media (max-width:700px)`：触控目标 ≥44px、HUD 字号缩小、`.editor-code`/面板 `max-height:60vh; overflow-y:auto`、`.mode-row` 竖排已有则保持

- [ ] **Step 1:** 实现三段触屏逻辑 + vibrate 包装 + CSS
- [ ] **Step 2:** `node --check` → 浏览器：390×844 视口模拟——touch 事件用 CDP 触发或 `page.touchscreen`；断言 tap 发射、双指暂停、无二次发射（launch 后 300ms 内 balls.length===1）；按钮可点中
- [ ] **Step 3:** Commit `feat: mobile touch controls + vibration + responsive layout`

### Task 6: 设置面板（CRT/震动开关）

**Files:**
- Modify: `game.js`（meta.settings、设置 UI）、`index.html`（`#btn-settings` + `#screen-settings`）、`style.css`

**Interfaces:**
- Consumes: Task 5 的 vibration 开关
- Produces: `loadMeta` 合并默认 `settings:{crt:true,vibration:true}`（旧档兼容）；主菜单 link-row「设置」按钮 → 面板两个开关（toggle class），改动即存

- [ ] **Step 1:** 实现 settings 合并读取 + 设置面板 UI
- [ ] **Step 2:** `node --check` → 浏览器：关 CRT 后（Task 7 接入前先断言 settings 持久化）刷新仍为关；console 零 error
- [ ] **Step 3:** Commit `feat: settings panel (crt/vibration)`

### Task 7: 视差星空背景 + CRT 扫描线

**Files:**
- Modify: `game.js`（draw 开头背景层、draw 末尾后处理）

**Interfaces:**
- Consumes: Task 6 的 `meta.settings.crt`
- Produces: `stars` 三层（各 60/40/25 颗，速度 0.2/0.5/1.0，`startLevel` 重播种）；`drawGrid()` 底部透视网格（青色 alpha 0.12）
- Produces: CRT pass：`draw()` 最后——每 4px 一条 `rgba(0,0,0,0.06)` 横线 + 四角径向暗角；`settings.crt===false` 时跳过

- [ ] **Step 1:** 实现背景与 CRT pass
- [ ] **Step 2:** `node --check` → 浏览器截图对比开关 CRT 效果；游戏性能：连续 200 帧无掉帧告警（console 无 error）；开关设置即时生效
- [ ] **Step 3:** Commit `feat: parallax starfield + CRT scanline overlay`

### Task 8: 破坏感升级（连击泛光 + 大爆炸扭曲）

**Files:**
- Modify: `game.js`（draw、breakBrick/shockwaveRing）

**Interfaces:**
- Produces: `state.combo>=8` 时 draw 末尾画四边霓虹泛光（强度 `min(1,(combo-8)/12)`，颜色随 combo 段位青→紫→金）
- Produces: `shockwaveRing` 增强：爆炸砖为大砖（w≥40 或 boss）时额外两层错相位圆环 + `screenFlashFx` 强度按爆炸规模 0.22→0.35

- [ ] **Step 1:** 实现泛光与增强冲击波
- [ ] **Step 2:** `node --check` → 浏览器：把 combo 打到 8+ 断言泛光绘制路径执行（钩子读 state.combo+截图）；爆炸砖观察双环；console 零 error
- [ ] **Step 3:** Commit `feat: combo edge glow + enhanced shockwaves`

### Task 9: 动态 BGM（连击密度 + BOSS 狂暴变奏）

**Files:**
- Modify: `game.js`（bgmTick、spawnBoss/bossDamageAt）

**Interfaces:**
- Consumes: 既有 `bgm`/`BGM` 结构
- Produces: `bgmTick` 内：`state.combo>=8` → 实际 tempo ×0.75（琶音更密）；BOSS `hp < maxHp*0.5` → 临时替换 arp 音阶为小二度紧张音阶 + tempo ×0.85，BOSS 死亡/清场恢复
- Produces: 恢复逻辑：`bgm.baseProfile` 保存原配置，狂暴只改运行时副本

- [ ] **Step 1:** 实现动态密度与狂暴变奏
- [ ] **Step 2:** `node --check` → 浏览器：钩子 `getBgm()` 扩展返回当前 `effTempo`；combo≥8 断言 effTempo 下降；BOSS 半血断言 profile 变化、死后恢复
- [ ] **Step 3:** Commit `feat: dynamic BGM (combo density + boss rage)`

### Task 10: 永久升级 6→10

**Files:**
- Modify: `game.js`（META_DEFS、applyMeta、defaultPerks、startLevel/startGame 接入）

**Interfaces:**
- Consumes: 既有 META_DEFS 渲染循环（UI 自动生成，无需改 buildUpgradesUI）
- Produces: 新 4 项——`multiball`（起始球+1，max2，cost 200+l*120）、`shield`（每关开局挡板上方一次性护壁横条 hp3，max1，cost 300）、`magnetcoin`（金币砖收益 ×(1+0.5l)，max2，cost 160+l*90）、`crit`（击碎 10%×l 概率双倍分，飘字「暴击！」，max3，cost 180+l*110）
- Produces: `startLevel` 里 shield 升级 → 生成 `shieldBar = {hp:3}`（绘制在挡板上方 12px，球触弹开并 hp--，hp0 消失）
- Produces: `breakBrick` 接入 crit 掷骰与金币加成

- [ ] **Step 1:** 实现 4 项升级 + 护盾条 + 暴击
- [ ] **Step 2:** `node --check` → 浏览器：seed 霓虹币后升级购买；开局断言多球/护盾条存在；金币砖收益翻倍断言；console 零 error
- [ ] **Step 3:** Commit `feat: 4 new permanent upgrades (multiball/shield/magnetcoin/crit)`

### Task 11: 成就 6→16

**Files:**
- Modify: `game.js`（ACH_DEFS、各触发点）

**Interfaces:**
- Produces: 新 10 成就 id：`hell`(地狱通关)、`perfect3`(累计 PERFECT×3，计数入 STATS)、`daily1`(完成每日)、`weekly1`(完成每周)、`codex`(图鉴全收集)、`portal`(单局传送 10 次)、`turret`(击毁 5 炮台)、`lvl10`(通关经典 10 关)、`crit`(暴击 20 次)、`combo40`(单次连击 40)
- Produces: 触发点：winGame/gameOver/levelCleared/breakBrick/portal 传送处；计数器入 `state.runStats`（局内）与 STATS（跨局）

- [ ] **Step 1:** ACH_DEFS 扩容 + 全部触发点 + 图鉴/统计依赖位（Task 13/14 完成后自动可用，此处先埋调用）
- [ ] **Step 2:** `node --check` → 浏览器：构造触发（combo 40、hell 通关）断言 unlock 与 toast；console 零 error
- [ ] **Step 3:** Commit `feat: 10 new achievements`

### Task 12: 收集图鉴

**Files:**
- Modify: `game.js`（CODEX_KEY、unlock 逻辑、图鉴面板）、`index.html`（`#btn-codex` + `#screen-codex`）、`style.css`

**Interfaces:**
- Produces: `codex = {bricks:{normal:true,...}, powerups:{wide:true,...}}`；首次 `breakBrick` 各类型、首次 `maybeDropPowerup` 拾取时录入并 `saveCodex()`
- Produces: 主菜单「图鉴」→ 网格列出全部砖块（含未解锁 ??? 灰格）与道具；集齐时 unlock("codex")

- [ ] **Step 1:** 实现录入、存储、图鉴 UI
- [ ] **Step 2:** `node --check` → 浏览器：新档玩一局断言 codex 增长、UI 正常渲染、??? 显示；console 零 error
- [ ] **Step 3:** Commit `feat: collection codex`

### Task 13: 每周挑战 + 统计页

**Files:**
- Modify: `game.js`（WEEKLY_KEY、STATS_KEY、菜单入口、startGame("weekly")）、`index.html`、`style.css`

**Interfaces:**
- Consumes: Task 2 的 `buildDailyLevel`（参数化种子）
- Produces: `isoWeekKey()` → `"2026-W51"`；`weeklySeed = hashStr(isoWeekKey)`；`buildDailyLevel(seed)` 参数化（每日传日期、每周传周键）；每周奖励 150/80 币，最佳入 `WEEKLY_KEY`
- Produces: `stats = {games:0,score:0,bricks:0,time:0,perfect:0}`，gameOver/winGame/doExit 时累计落盘；主菜单「统计」面板显示 + `perfect3` 成就读 stats.perfect
- Produces: 主菜单新增「每周挑战」mode-card（金色样式复用 daily）

- [ ] **Step 1:** 参数化种子 + 每周模式 + 统计累计与 UI
- [ ] **Step 2:** `node --check` → 浏览器：两次刷新断言 weeklySeed 不变；统计页数字随一局增长；console 零 error
- [ ] **Step 3:** Commit `feat: weekly challenge + lifetime stats`

### Task 14: 全量回归 + 发布

**Files:**
- Modify: 无新改动（回归修复若有）

- [ ] **Step 1:** `node --check`；浏览器全模式走查：经典 10 关抽 3 关、无尽 3 波（含词缀）、BOSS 1 层（狂暴 BGM）、每日、每周、地狱 1 关、工坊（新砖 12-14 可画可玩）、图鉴/统计/设置面板、390×844 视口整局
- [ ] **Step 2:** 旧档兼容：预置 v2 旧 meta JSON（无 settings）→ 加载不报错
- [ ] **Step 3:** 修复所有发现的问题并逐项提交；更新 README（新特性 + 双语）
- [ ] **Step 4:** `git push origin main`（需要用户提供新机器的 GITHUB_TOKEN）
