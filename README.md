# 北宋东京·汴京 · 清明上河图东南角 3D 复原

依据《东京梦华录》《宋史》与张择端《清明上河图》复原的北宋汴京交互式 3D 场景，聚焦外城东南角一带的城垣、汴河、虹桥与市井人群。

[![汴京东南角场景演示](preview.gif)](https://chaojibai.github.io/gewu-song-capital/demo.mp4)

> 上图为场景实录（GIF 预览，画面在动）；**点击画面观看完整演示视频**（1920×1080，48 秒）。

- **在线体验 · 原版（第 41 轮）**：<https://chaojibai.github.io/gewu-song-capital/>
- **在线体验 · v2 优化版（第 42 轮）**：<https://chaojibai.github.io/gewu-song-capital/v2/index.html>
- **新旧版本对比**：<https://chaojibai.github.io/gewu-song-capital/v2/compare.html>（拖动分割线看同机位差异 + 指标表 + 双栏并排体验）
- **宋构 · 一座宋殿**：<https://chaojibai.github.io/gewu-song-capital/palace.html>（同一仓库托管的宋代宫殿单殿精模）
- **完整视频**：<https://chaojibai.github.io/gewu-song-capital/demo.mp4>（48 秒，1080p）

> 两版与对比页现均收纳在**本仓库**：原版为根目录 `index.html`（未改动），v2 版与对比页在 `v2/` 目录。
> 旧链接 <https://chaojibai.github.io/gewu-song-capital-v2/> 保留为镜像，仍可打开 v2 版。

![页面类型](https://img.shields.io/badge/three.js-WebGL-0b7285) ![交付形态](https://img.shields.io/badge/single--file-offline-2f9e44) ![模型性质](https://img.shields.io/badge/%E7%A4%BA%E6%84%8F%E5%A4%8D%E5%8E%9F-%E9%9D%9E%E8%80%83%E5%8F%A4%E5%AE%9E%E6%B5%8B-b5651d)

## 两个版本（v2 优化版）

第 42 轮在**不改变主题与考据口径**的前提下做了系统优化：修复全场无阴影（根因是 three r147 的 `scene.environment` 顶掉阴影贴图）、地面重做、配光重平衡、天空与大气透视、全局设色、新增炊烟飞鸟幌子货摊、宋式 HUD 与键盘操作；同时把三角形从 448 万降到 234 万（−47.8%）、加载从 24.2 秒降到 8.8 秒。原版保持原样，便于对照。详见 [`v2/README.md`](v2/README.md)。

## 这是什么

一个单文件、可离线打开的 Three.js 场景：以北宋东京（汴京）三重城垣为骨架，在外城东南角呈现《清明上河图》的郊野与市井图景——木拱虹桥、汴河漕船、茅檐农舍、土阜置石、茶棚酒肆，以及沿路往来的人群。

收录内容刻意收束在「东南角」：城内、主虹桥与其它机位不放活动人物，避免把长卷的散点叙事摊成一座空城的全域填充。

![汴京全城俯瞰（画面下方为东南角清明上河图片区）](overview.jpg)

> 全城俯瞰：三重城垣、御街中轴与汴河水系；画面下方是外城东南角的清明上河图片区——溪河、木拱虹桥、茅舍、土阜置石与田间小路。

## 考据依据

### 一、史料与考古

| 来源 | 用于场景的要点 |
|---|---|
| 孟元老《东京梦华录》 | 三重城垣、御街、朱雀门、州桥、虹桥、相国寺、樊楼、护龙河两岸杨柳、汴河漕运与夜市 |
| 《宋史·地理志》 | 「大内据阙城之西北，周回五里」，东京开封府为北宋都城 |
| 《宋史·河渠志》 | 汴都「有惠民、金水、五丈、汴水等四渠……咸会天邑」的水系框架 |
| 《汴京遗迹志》及现代考古勘探 | 外城约五十里、十二陆门六水门；内城约二十里；宫城约五里；州桥、朱雀门位置与瓮城形制 |
| 开封日报《〈清明上河图〉中李东阳题跋应是伪跋》 | 卷中土山为「圆锥形、上边平顶」的疏浚淤泥堆，不是太湖石叠山 |
| 故宫博物院《张择端清明上河图卷》（杨新撰） | 画卷写「汴京东角子门内外和汴河两岸」；首段「茅檐低伏，阡陌纵横」；虹桥「车马来往如梭，商贩密集，行人熙攘」；全卷 814 人、牛骡驴等 73 匹 |

### 二、《清明上河图》画面依据

| 画面元素 | 场景落点 |
|---|---|
| 「规模宏敞、状如飞虹」的木结构虹桥（正名上土桥），桥面无柱、朱红木构 | 东南角溪河木拱虹桥：从河道切线求垂直角，桥台落岸、桥下无墩 |
| 「桥面上挤得水泄不通」，南来北往、凭栏看船 | 桥面随机散点人群 + 贴栏凭栏者，不做等距两列纵队 |
| 「茅檐低伏」的郊野农舍、茶馆、敞棚小铺 | 茅草农舍、茶棚、篱笆院与门前踏步 |
| 「小溪旁边的大路」「阡陌纵横」「田里的禾苗」 | 郊野溪河、田间路网、菜畦与麦田 |
| 「小桥旁一只小舢板拴在树蔸上」「依次泊在岸边」的漕船 | 溪河泊船、小舢板与放倒桅杆的漕船 |
| 「打麦场上的石碾子」「几户农家小院错落有序」 | 打麦场、石碾、草垛与农家院墙 |
| 「酒店……撑起招揽顾客的旗幡」 | 酒肆与「川」字酒旗 |
| 「每个坊都设有一座望火楼」 | 城墙外的木架望火楼（取形制，不画守卒） |
| 「赵太丞家」医铺落地招牌、「十千脚店」「久住王员外家」 | 街市店招与纸灯箱 |
| 「孙羊正店」彩楼欢门：绣球花枝、栅栏、三地灯 | 樊楼门前彩楼欢门与红栀子灯 |
| 卷首小桥西侧的太湖石孤石 | 溪河湾南岸单块透孔孤石，不叠艮岳式假山 |

> 服饰与人物依据雅昌《北宋张择端〈清明上河图〉服饰考析》、山东轻工职业学院《质朴保守、清新自然——宋朝服饰》等：劳作百姓裹巾、交领短衫、行缠、麻鞋；女子对襟褙子、褶裙、高髻；货郎肩担双箱。

## 3D 场景元素

**城垣与城门**
- 外城：夯土墙身、垛口、马面、角台、敌楼、巡道，南薰门（直门两重）、东水门、西水门
- 内城：朱雀门与较矮的城垣
- 宫城：宣德门（五凤楼形制）、大庆殿、白石台基与重檐

**水系与桥梁**
- 汴河、护龙河、漕运四河水系；石砌河岸、水门闸板、码头踏步与系船柱
- 州桥（低平石拱、青石栏板）
- 东南角木拱虹桥（朱红拱肋、无柱、垂直跨溪河）

**建筑与街市**
- 大相国寺塔、樊楼（三层五楼、飞桥栏槛、彩楼欢门、红栀子灯、覆扣酒坛堆）
- 青瓦店铺、御廊、瓦舍戏棚、望火楼、公秤

**东南郊**
- 茅草农舍与院落、茶棚、酒肆、货运栈、打麦场、草垛、菜畦、麦田
- 土阜置石（平顶淤泥堆意象）、太湖石孤石、溪桥、河埠、水井、羊圈与鸡鸭圈

**人物与牲畜**
- 精模演员：挑担货郎、骑驴妇人、牵驴人、双牛车、漕船船工
- 情节角色：茶棚坐卖摊主与坐客、酒肆招客店家
- 200 余名实例化平民：短褐、褙子、行缠、软帽/头巾/斗笠，沿桥面、村路与游春环线往来；城墙巡道另有一队行人

**植物**
- 垂柳（河岸）、榆、槐（村口）、桃李梨杏（御街）、竹（院角）、松、荷

**声音（程序化合成，无外部音频文件）**
- 宫调五声的拨弦、笛、编钟与鼓板配乐
- 远处的商贩吆喝（共振峰合成，随机间隔）

## 操作

- 鼠标拖动 / 单指拖动：旋转视角
- 滚轮 / 双指捏合：缩放
- 首次点击或滚动：开启配乐与环境音
- `M`：静音 / 恢复
- `R`：回到默认机位

页面默认静止、不自动转动；开启 `prefers-reduced-motion` 时人物与水面动画停止。

## 技术说明

- 单文件 HTML，内联 Three.js 与全部贴图/几何，无 CDN、无外部资源，双击即可离线打开
- 建筑、墙体、道路、植物按材质合批；活动人物与船单独成组，避免破坏静态阴影缓存
- 人群沿净距扫描过的路线行走，逐帧检查水面/房舍/土阜碰撞；桥面按拱高重算落脚高度
- 音频全部由 Web Audio 现场合成，不引入音频文件

## 附：宋构 · 一座宋殿

![宋构·一座宋殿：重檐歇山顶、朱红立柱、斗栱与石台基栏杆](palace.jpg)

[`palace.html`](palace.html) 是同一仓库托管的单殿精模：重檐歇山顶、朱红立柱、斗栱层叠、石台基与望柱栏杆、板门门钉、檐下悬灯。取宋代官式建筑（《营造法式》）的形制意象做示意搭建，可拖动旋转、滚轮缩放，单文件离线打开。

> 与全城场景一样，这是形制示意模型，不是考古测绘；梁架、铺作与举折比例做了简化。

## 边界声明

- 本场景是**风格化示意复原**，不是考古测绘：坐标、比例与建筑细部均为阅读史料与画面后的重建，不宣称实测。
- 东南角木拱虹桥是《清明上河图》虹桥意象的示意再现，**不是**汴河上土桥本体。
- 人物衣冠为宋代平民形制的示意复原，不指认画中具体人物；不复现惊马、税务、纤夫拉纤等情节。
- 郊野溪河为示意支渠，不冒充汴河主航道。

## 标签

`threejs` · `webgl` · `3d-reconstruction` · `song-dynasty` · `qingming-shanghe-tu` · `bianjing` · `kaifeng` · `chinese-architecture` · `digital-humanities` · `historical-visualization` · `procedural-audio` · `single-file`

## English Summary

A single-file, offline Three.js reconstruction of Bianjing (modern Kaifeng), the Northern Song capital, focused on the southeast corner depicted in Zhang Zeduan's *Along the River During the Qingming Festival* (c. 1100–1125).

**What is inside**

- Triple city walls (outer city, inner city, palace city), the Bian River and its water gates, an imperial axis avenue
- A pierless timber arch "rainbow bridge", thatched farmhouses, earthen mounds with half-buried rocks, tea stalls, wine shops, a fire-watch tower and market signage
- 200+ animated townsfolk, including peddlers, a donkey rider, an ox cart and boatmen, plus a procedural Web Audio score with distant street vendor calls
- A separate single-hall Song palace model: [`palace.html`](https://chaojibai.github.io/gewu-song-capital/palace.html)

**Sources**

Primary texts: *Dongjing Meng Hua Lu* by Meng Yuanlao, *Song Shi* (Treatise on Geography and Waterways), *Bianjing Yiji Zhi* and modern archaeological surveys. Visual reference: the Palace Museum's *Qingming Shanghe Tu*, with details checked against published scholarship on Song clothing, bridges and market life. All geometry is a stylized reconstruction, **not** an archaeological survey.

**Links**

- Live scene: <https://chaojibai.github.io/gewu-song-capital/>
- Palace model: <https://chaojibai.github.io/gewu-song-capital/palace.html>
- Demo video: <https://chaojibai.github.io/gewu-song-capital/demo.mp4>

**License**

Text, 3D models, images and video are released under CC BY-NC-SA 4.0 (attribution, non-commercial, share-alike); original code is MIT. See [LICENSE](LICENSE) for the full text.

## 许可

- 3D 场景、模型、图片、视频与文字：**CC BY-NC-SA 4.0**（署名—非商业—相同方式共享），全文见 [LICENSE](LICENSE)
- 本项目原创代码：**MIT License**
- 内联的 Three.js：MIT License（© 2010–2023 three.js authors）
- 史料引文版权归原作者与出版机构；本仓库仅用于学习、教学与文化交流
