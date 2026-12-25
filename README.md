# OneFile Roguelite

An offline, top-down pixel roguelite starter kit. The complete playable game is **index.html**. No server, build, packages, fonts, external assets, audio or network required. All sprites and effects are drawn in code.

**[▶ Play online](https://474747awa.github.io/onefile-roguelite/)**

## Quick start

Unzip the package and double-click **index.html**. On mobile open the extracted HTML in a JavaScript-capable browser, not a file previewer. Landscape gives the playfield more space. Choose **New run**, then walk through the center of a glowing doorway. Ordinary combat rooms grant an upgrade; previously cleared rooms do not pay twice. Reach and defeat the Boss to win. Optional branches allow extra upgrades.

| Input | Movement | Aim / fire | Switch weapon | Pause |
|---|---|---|---|---|
| Desktop | WASD or arrow keys | Point mouse, hold left button | 1 / 2 / 3 or loadout buttons | Esc or Menu |
| Touch | Left stick | Push right stick in the firing direction | Tap loadout | Menu |

## Systems

- Connected seeded graph of eight rooms. A breadth-first search selects a farthest room for Boss. The full minimap shows current room (white), open rooms (mint) and Boss (gold). Doors lock during encounters.
- Fixed-step simulation independent of rendering. Weapon 1 fires straight, Weapon 2 spreads, Weapon 3 homes with a limited turn rate. All are available immediately.
- Enemy A pursues, Enemy B keeps distance and fires, Enemy C telegraphs a dash. Boss has a dedicated health bar and changes phase at half HP.
- Three distinct upgrade choices per room from a seeded pool. Integer-upscaled 240 × 152 pixel display, bounded particles, hit flash, screen shake. Combat pauses and stale inputs clear on focus loss.
- Versioned local checkpoint with explicit backup-code export, validation and import.

## Saves

Entry, clear, reward selection, weapon changes and run end update the local checkpoint. **Reloading during combat restarts that encounter from its entrance** with its entry HP; bullets and enemy damage are not saved. A pending upgrade restores the same three choices. Pausing and resuming without reloading preserves the live fight. Starting a new run replaces only this template’s checkpoint.

**Menu → Backup → Export**, then copy the selected code. In a different browser open **Backup**, paste the code, press **Import** and review before confirming. Invalid data leaves the current save unchanged. Codes use an `OFR1.` prefix and are not anti-cheat tokens. Browser save key: `onefile-roguelite:run:v1`. No other game's saves are read. Some browsers isolate or disable local-file storage; export before clearing data, moving the file, or closing a private window.

## Extending the template

Edit the numbered sections of the inline script: registries, map, persistence, simulation, input, rendering and UI. Keep registry IDs stable, unique and ASCII; migrate/version saves if changing the schema or the meaning of saved IDs.

**Weapon:** Append to `WEAPONS`. Buttons are generated automatically. Interval is seconds, speed is logical pixels per second; an optional fourth argument to `shot` steers the projectile (radians/sec).

```js
{id:'w4', name:'Weapon 4', note:'PAIR', color:C.blue, interval:.39,
 fire:(angle,shot)=>[-.09,.09].forEach(d=>shot(angle+d,115,2))}
```

**Enemy:** Add a key to `ENEMIES`. Non-Boss entries automatically join the normal spawn pool. Reuse a behavior or write a new `step(e,dt)` function using `walk`, `toward` and `foeShot`. To add a visual, add a small mask to `glyphs`.

```js
d:{name:'Enemy D', hp:6, speed:19, color:C.blue, shape:'cross', step:chase}
```

**Upgrade:** Append to `BUFFS`. Mutate only the temporary stats accumulator in `apply`; do not change live health, write a save or grant rewards inside it. Stats rebuild from the saved ID list. Keep at least three distinct entries.

```js
{id:'swift', name:'Swift', note:'+3 movement speed.', apply:s=>s.speed+=3}
```

## License

These template files are released under the **MIT License**; see [LICENSE](LICENSE) for the complete terms. Example numbers are new demo tuning. The package contains no imported names, art, story, sound, data tables or legacy save files.

---

## 中文说明

**OneFile Roguelite** 是可离线运行的单文件俯视角像素 roguelite 模板。电脑解压后双击 **index.html**；手机用支持 JavaScript 的浏览器打开，不要使用文件预览器。无需安装依赖或构建。上方试玩地址是占位链接，尚未发布。

- **操作：** WASD / 方向键移动，鼠标瞄准并按住左键射击，数字键或底栏换武器，Esc / Menu 暂停。手机左杆移动，右杆瞄准并射击，点底栏换武器。
- **流程：** 从发光门中央进房，普通房清完后三选一，每次选择额外回复 2 点生命。已清房可回访，不会重复领奖。小地图白色是当前位置，金色是首领。可直接找首领，也可先走支路获得增益。
- **功能：** 种子生成八个连通房间、小地图、三种弹道（直线 / 散射 / 追踪）、三种普通 AI（追击 / 远程 / 冲刺）、首领血条与半血变招、三选一增益、存档与备份、整数倍像素放大、震屏和粒子。切后台会暂停并清除输入。
- **存档：** 进房、清房、选增益、换武器或结算自动记录房间检查点。战斗中刷新从房间入口重开，不保存每发子弹或敌方残血；待选奖励会保留。Menu → Backup → Export 复制备份码；换浏览器后粘贴，点 Import 再确认。坏码不覆盖进度。移动文件或清理浏览器数据前请先导出。
- **加武器：** 在 `WEAPONS` 添加稳定 ID 和 `fire` 回调，参考英文示例 Weapon 4；`shot(角度,速度,伤害,最大转向速率)` 的第四项可选。
- **加敌人：** 在 `ENEMIES` 添加条目，填写血量、速度、颜色、图形与 AI，普通敌人自动入池。可复用 `chase` 或自写 `step(e,dt)`。像素外形在 `glyphs` 内新增。
- **加增益：** 在 `BUFFS` 添加稳定 ID、说明和 `apply`，只修改临时属性对象。武器、敌人、增益各有一个可直接照写的英文示例。
- **开源范围：** 模板采用 MIT 协议，见 **LICENSE**；再分发请保留版权和许可文本。只保留通用框架设计；示例数值为独立设置，无原游戏剧情、素材、音频或原存档。
