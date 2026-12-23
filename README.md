# Sky Raiders — Metal Storm HD

<p align="center">
  <strong>柴油朋克第三人称街机空战</strong><br>
  Brass Bay 上空的单文件 WebGL 飞行射击游戏
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Web-201A25?style=flat-square">
  <img alt="Engine" src="https://img.shields.io/badge/engine-Three.js%200.185.0-EF3618?style=flat-square">
  <img alt="Runtime" src="https://img.shields.io/badge/runtime-WebGL%20%2B%20Web%20Audio-1CC5B7?style=flat-square">
  <img alt="Delivery" src="https://img.shields.io/badge/delivery-single%20HTML-FFBF20?style=flat-square&labelColor=201A25">
  <img alt="Network" src="https://img.shields.io/badge/offline-ready-105E66?style=flat-square">
</p>

---

**Sky Raiders — Metal Storm HD** 是一款可直接在浏览器中游玩的第三人称 3D 街机空战游戏。玩家驾驶废土改装战斗机，在 Brass Bay 的海港、浮空工业岛与装甲飞艇之间执行四场任务。

整款游戏封装在单一 `index.html` 中：引擎、样式、着色器、模型、字体与许可声明均已内嵌。文件可离线双击打开，也可作为静态站点部署到 Vercel 或其他静态托管。

| 项目信息 | 说明 |
| --- | --- |
| 类型 | 第三人称街机飞行射击 |
| 视角 | 机翼后方追踪镜头 |
| 界面语言 | English |
| 交付形态 | 自包含 `index.html`（约 0.8 MB） |
| 运行环境 | 支持 WebGL 与 Web Audio 的现代浏览器 |
| 存档 | 浏览器 `localStorage` |
| 默认难度 | Raider |
| 默认座机 | Red Jackal |

---

## 目录

- [核心特性](#核心特性)
- [快速开始](#快速开始)
- [部署](#部署)
- [操作说明](#操作说明)
- [机库与武装](#机库与武装)
- [任务战役](#任务战役)
- [难度与进度](#难度与进度)
- [战场与对手](#战场与对手)
- [界面与抬头显示](#界面与抬头显示)
- [技术架构](#技术架构)
- [项目结构](#项目结构)
- [存档格式](#存档格式)
- [系统要求](#系统要求)
- [第三方许可](#第三方许可)

---

## 核心特性

- **完整可玩战役。** 四场任务覆盖清剿、竞速、护航与王牌猎杀，每场任务在三种难度下均可独立结算。
- **三架差异化座机。** Red Jackal、Yellowjacket 与 Iron Tusk 在装甲、速度、机动、射速、后坐与引擎音色上各自独立。
- **四套特种武器全程可用。** 起飞时即装备 Rocket Swarm、Tesla Cannon、Flamethrower 与 Magnetic Harpoon，各自拥有独立装填计时。
- **九种机炮组合。** 第一扇区改装与第二扇区弹药可自由搭配，Gun Range 提供实弹试射。
- **多输入设备。** 鼠标、键盘与触控可在同一局内切换；移动端提供虚拟摇杆与动作键。
- **手绘柴油朋克视效。** 低多边形机体、深色描边、硬边明暗、铆钉焊缝与半色调纹理，天空可在白昼、黄昏、雷暴与夜间之间切换。
- **程序化音效。** 主炮、螺旋桨、风噪、火箭、电弧、火焰与结构解体均由 Web Audio 实时合成。
- **本地进度。** 星级、奖牌、最快时间、最高分与设置在刷新后保留。

---

## 快速开始

本项目无需安装依赖，也无需构建步骤。

### 离线打开

1. 下载或克隆本仓库。
2. 用现代浏览器直接打开 `index.html`。
3. 在机库选择座机、特种武器与难度，点击 **TAKE OFF**。

首次点击或按键会解锁音频。建议使用桌面浏览器以获得完整的鼠标瞄准与键盘飞行体验。

### 本地静态服务

部分浏览器对 `file://` 协议的全屏或存储策略更严格。可用任意静态服务器打开：

```bash
# Python 3
python3 -m http.server 8080

# Node.js
npx --yes serve -l 8080
```

然后访问 [http://localhost:8080](http://localhost:8080)。

---

## 部署

游戏是纯静态页面，部署时只需发布包含 `index.html` 的目录。

### Vercel

将本目录作为站点根目录导入即可。无需环境变量、构建命令或服务端函数。

```bash
npx vercel --prod
```

若仓库根目录不是本游戏目录，请在 Vercel 项目设置中将 **Root Directory** 指向 `index.html` 所在文件夹。

### 其他静态托管

GitHub Pages、Netlify、Cloudflare Pages 或任意对象存储均可。确保：

- 站点根路径能返回 `index.html`
- 响应 `Content-Type` 为 `text/html`
- 无需额外静态资源路径，因为引擎、字体与样式均已内嵌

---

## 操作说明

飞机持续向前飞行。菜单点击、暂停、失焦与界面切换会清空当前按住的输入，避免误触导致俯冲。

### 鼠标

| 操作 | 功能 |
| --- | --- |
| 相对屏幕中心移动 | 转向。中心有小范围死区，越靠近边缘响应越强 |
| 按住左键 | 主炮射击 |
| 右键 | 发射当前特种武器 |
| 滚轮 | 切换特种武器 |
| 中键点按 | 横滚 |
| 按住中键 | 加力 |
| 点击 **PURSUE** | 追击辅助，带可见冷却 |

整局游戏可以只使用鼠标完成。

### 键盘

| 按键 | 功能 |
| --- | --- |
| `W` `A` `S` `D` / 方向键 | 转向 |
| `Space` | 主炮 |
| `X` | 特种武器 |
| `C` 或 `1`–`4` | 选择特种武器 |
| `Q` / `E` | 左右横滚 |
| `Shift` | 加力 |
| `F` | 追击辅助 |
| `Esc` | 暂停 |

### 触控

横向或纵向屏幕均可显示 HUD。触控层提供：

- 左侧虚拟飞行摇杆
- **GUNS**、**SPECIAL**、**BOOST**、**ROLL**、**PURSUE**、**WPN**

### 机库快捷控制

标题栏提供 **GUN RANGE**、天空覆盖、音效开关、全屏与许可声明。暂停菜单可继续飞行、切换天空、重开任务、返回任务列表或回到机库。

---

## 机库与武装

### 座机

| 座机 | 定位 | 主炮 | 装甲 | 巡航 / 加力 | 特点 |
| --- | --- | --- | --- | --- | --- |
| **Red Jackal** | 全能废土战斗机 | Twin Heavy MGs | 110 | 98 / 158 | 均衡火力与机动，双联重机枪 |
| **Yellowjacket** | 敏捷截击机 | 6-Barrel Gatling | 84 | 112 / 178 | 高速、高射速，装甲较薄 |
| **Iron Tusk** | 装甲炮艇 | Twin Autocannons | 152 | 84 / 136 | 重装甲、高单发伤害，转向更沉 |

Gun Range 可切换座机并试射当前主炮与特种武器，便于在起飞前确认手感。

### 特种武器

四套特种武器在起飞时全部装填，各自独立冷却。

| 武器 | 快捷键 | 冷却 | 有效距离 | 效果 |
| --- | --- | --- | --- | --- |
| **Rocket Swarm** | `1` | 8.5 s | 520 m | 发射 6 枚追踪前方目标的微型火箭 |
| **Tesla Cannon** | `2` | 9.0 s | 340 m | 高压电弧在邻近敌机之间连锁并造成眩晕 |
| **Flamethrower** | `3` | 7.5 s | 165 m | 宽锥形火焰，命中后持续燃烧 |
| **Magnetic Harpoon** | `4` | 8.0 s | 380 m | 锁定敌机并将其拉近至机炮射程 |

### 主炮改装

第一扇区结束后选择一门改装，第二扇区结束后选择一种弹药。九种组合均可在任务与 Gun Range 中使用。

**Tier 1 — 机炮改装**

| 改装 | 效果 |
| --- | --- |
| Heavy Bore | 机炮伤害 +45%，曳光更重 |
| Belt Drive | 射速 +50% |
| Scattergun | 每发射击形成三发散射弹幕 |

**Tier 2 — 弹药改装**

| 改装 | 效果 |
| --- | --- |
| Arc Rounds | 命中后向附近敌人迸发电弧 |
| Blast Caps | 每第 4 轮射击产生空爆 |
| Frost Core | 热量积累降低 45%，冷却更快 |

持续射击会积累热量。热量达到上限后主炮过热并强制冷却。精准连击可将得分倍率提升至 ×5。

---

## 任务战役

通过标题界面的 **MISSIONS** 选择任务。每场任务默认绑定一种天空，也可手动覆盖。

| 编号 | 任务 | 副标题 | 默认天空 | 挑战条件 |
| --- | --- | --- | --- | --- |
| 01 | **METAL STORM** | Airship Dreadjaw Assault | Day | 95 秒内完成 |
| 02 | **GATE CRASH** | Brass Bay Grand Prix | Sunset | 45 秒内完成 |
| 03 | **SKY FREIGHT** | Convoy Escort | Storm | 货舱完整度不低于 70% |
| 04 | **BLACK ACES** | Ace Squadron Hunt | Night | 66 秒内完成 |

### 01 METAL STORM

肃清三波巡逻机，摧毁三座高射炮台，击毁装甲飞艇 **Dreadjaw** 的四台引擎以暴露反应堆，最后完成飞艇解体。巡逻机总数随难度变化：Rookie 9 架、Raider 12 架、Ace 15 架。

### 02 GATE CRASH

在三个扇区中穿越 12 道金色航门。每道航门补充时间；从中心环穿过可获得额外加速。航线上布置截击机，干净的 racing line 与适时加力可以节省秒数。

### 03 SKY FREIGHT

护送蓝色运输机完成三段各 20 秒的航程。来袭轰炸机以红色菱形标记，并从不同方向协同进攻。货舱完整度单独计算；运输机被击毁则任务失败。

### 04 BLACK ACES

按顺序猎杀 **Red Fang**、**Iron Maw** 与 **Volt Viper**。王牌由发光护盾链连接的僚机保护，必须先摧毁链接僚机才能暴露首领。战局升级后会出现独立护航机与预备僚机。

任务结束后可重试、返回任务列表或回到机库。

---

## 难度与进度

### 难度

| 难度 | 备用机 | 追击辅助 | 同时敌机上限 | Metal Storm 敌机总数 |
| --- | --- | --- | --- | --- |
| **Rookie** | 3 | 持续辅助 | 5 | 9 |
| **Raider** | 3 | 4 秒追击 / 3 秒恢复 | 7 | 12 |
| **Ace** | 2 | 2.5 秒追击 / 4 秒恢复 | 9 | 15 |

难度升高时，敌机伤害、射速与耐久同步提升。追击辅助始终可选。

### 星级

每场任务、每个难度最多三星，战役合计 **36** 星。

| 星级 | 条件 |
| --- | --- |
| ★ | 完成任务 |
| ★ | 全程未损失座机 |
| ★ | 达成该任务的挑战条件 |

同一任务在同一难度下的奖牌会累计保留。结算界面同时记录用时、得分与击坠数，并保存最快时间与最高分。

### 星级解锁

| 解锁 | 所需总星数 | 效果 |
| --- | --- | --- |
| **TURBO** | 2 | 加力恢复加快 35% |
| **GYRO** | 5 | 横滚与冷却加快 30% |
| **RACK** | 9 | 特种武器装填加快 25% |

---

## 战场与对手

行动空域为 **Brass Bay**：青绿海面、远山、积云、起重机、缆索、雷达与带推进器的浮空工业岛。天空可在 Day、Sunset、Storm、Night 之间自动推进，也可手动锁定。雷暴包含降雨与闪电，夜间保留航标灯。剪影与目标在各种天气下保持可读。

| 单位 | 战术 |
| --- | --- |
| **Iron Hunter** | 追击并侧翼包抄 |
| **Siege Bomber** | 执行攻击航线，Sky Freight 中优先打击运输机 |
| **Spike Rammer** | 冲锋前有明确预兆 |
| **Black Ace** | 规避、释放干扰弹，并从新角度重新接敌 |

敌机按攻击、掩护、盘旋与爬升分配槽位。部分单位施压，其余单位爬升、盘旋或掩护受损友机。飞行员会规避地形并中止危险接近。命中可作用在机翼、尾翼、引擎与机身；擦伤与致命撞击按弹道和相对速度区分。机体可因炮火、撞击结构、空中相撞或坠海解体，部件继承速度、旋转与重力。

---

## 界面与抬头显示

标题画面左侧为 SKY RAIDERS 翼徽，右侧为当前座机特写。**TAKE OFF** 与 **MISSIONS** 位于翼徽下方，座机与武器选择位于飞机下方。

飞行 HUD 分区如下：

| 位置 | 内容 |
| --- | --- |
| 左上 | 装甲、备用机；Sky Freight 额外显示货舱完整度 |
| 中上 | 当前目标、进度与计时 |
| 右上 | 得分、连击倍率、暂停 |
| 左下 | 速度、高度、加力、热量、特种武器冷却、PURSUE |
| 右下 | 战术雷达 |
| 中央 | 准星、目标名称、距离、威胁指示与警告 |

目标切换时，横幅会给出下一步行动。系统会尊重 `prefers-reduced-motion`，减弱镜头震动等动态效果。

---

## 技术架构

```
index.html
├── Embedded licenses     Three.js MIT、Anton / Barlow Condensed OFL
├── CSS                   漫画风面板、HUD、标题界面、触控层、响应式布局
├── Markup                机库、Gun Range、任务、升级、暂停、结算
└── Bundled runtime
    ├── Three.js 0.185.0  WebGL 渲染、场景图、材质与后期
    ├── World             Brass Bay 海面、天空、工业岛与天气
    ├── Flight            惯性飞行、自动回正、阻尼追踪镜头
    ├── Combat            弹道、部位损伤、解体、特种武器
    ├── Missions          四场任务状态机与难度参数
    ├── AI                Hunter / Bomber / Rammer / Ace
    ├── Audio             Web Audio 合成与峰值限制
    └── Persistence       localStorage 记录与设置
```

运行时要点：

- 使用 `requestAnimationFrame` 驱动主循环。
- 模拟以不超过 `1/90` 秒的子步推进，单帧最多追赶有限步数。
- 重复几何与特效通过实例化绘制；像素比随帧时自适应，上限为 `min(devicePixelRatio, 2)`。
- 音频在首次用户手势后解锁，输出经过动态压缩以限制峰值。
- 渲染与 HUD 在横屏、竖屏以及窄屏下保持可读。

---

## 项目结构

```
.
├── index.html    # 完整游戏：引擎、资源、逻辑与界面
└── README.md     # 项目说明
```

`index.html` 是唯一运行时产物。打开该文件即可游玩，无需 `node_modules`、打包器或外部 CDN。

---

## 存档格式

进度写入浏览器本地存储，键名为：

```text
sky_raiders_metal_storm_hd_v1
```

默认结构：

```json
{
  "records": {},
  "settings": {
    "aircraft": "red_jackal",
    "difficulty": "raider",
    "mission": "metal_storm",
    "skyOverride": "auto",
    "muted": false,
    "specialIndex": 0
  }
}
```

`records` 以 `{missionId}_{difficultyId}` 为键，例如 `metal_storm_raider`，保存星级、最快时间、最高分与三枚奖牌。清除站点数据会重置战役进度。

---

## 系统要求

| 项目 | 要求 |
| --- | --- |
| 浏览器 | 近年版本的 Chrome、Edge、Firefox 或 Safari |
| 图形 | WebGL |
| 音频 | Web Audio API |
| 输入 | 鼠标、键盘或触控，至少一种 |
| 显示 | 桌面与移动浏览器；建议横屏游玩空战 |
| 网络 | 首次打开与后续游玩均可离线 |

若页面无法启动，请确认浏览器已启用硬件加速，并且当前环境允许 WebGL。

---

## 第三方许可

游戏内 **LICENSES** 面板收录完整声明。摘要如下：

| 组件 | 版本 / 来源 | 许可 |
| --- | --- | --- |
| [Three.js](https://threejs.org/) | 0.185.0 | MIT License |
| [Anton](https://github.com/googlefonts/AntonFont) | The Anton Project Authors | SIL Open Font License 1.1 |
| [Barlow Condensed](https://github.com/jpt/barlow) | The Barlow Project Authors | SIL Open Font License 1.1 |

Three.js 版权归 three.js authors 所有。字体文件按 SIL Open Font License 1.1 嵌入与再分发。

---

<p align="center">
  <sub>Sky Raiders — Metal Storm HD · Brass Bay Air Corps</sub>
</p>
