# 山建漫游 3.5

在山东建筑大学济南凤鸣路校区，从东大门出发，走过月泉广场、文德路和玉兰路，看看映雪湖、铁路文化园和图书馆。支持第三人称跟随、第一人称步行、校园地图、自动导览和室内漫游。

[打开游戏](https://www.modelscope.cn/studios/zzr1234567895/shanjian-walk) · [下载离线网页](https://raw.githubusercontent.com/zzzzzzrrr12-ops/shanjian-walk/main/index.html) · [下载 3.5 源码](https://github.com/zzzzzzrrr12-ops/shanjian-walk/raw/refs/heads/main/source-3.5.zip)

![同一位置的第三人称游戏截图](preview.jpg)

## 游玩

使用支持 WebGL 2 的 Edge 或 Chrome。下载 index.html 后可断网直接打开。需要空间对照时，把 compare.html 放在同一目录。

| 操作 | 电脑 | 手机横屏 |
| --- | --- | --- |
| 走路和奔跑 | WASD 或方向键，Shift 加速 | 左手摇杆，推到底奔跑 |
| 转向和缩放 | 拖动画面、滚轮 | 右侧滑动、双指缩放 |
| 跳跃 | 空格 | 跳跃按钮，移动中也可跳 |
| 切换视角 | V | 眼睛图标 |
| 进出建筑 | 靠近入口按 G | 点门图标 |

## 源码与本地构建

将 source-3.5.zip 解压，进入包含 package.json 的目录。项目使用 Three.js 和 esbuild，在 Windows、Node.js 24、Microsoft Edge 上验证。游戏构建不需要服务器，生成空间对照页和浏览器测试需要本机 Edge。

~~~sh
npm ci
npm run site
node walk-test.mjs
node camera-test.mjs
~~~

生成的公开网页在「山建漫游·新站」目录。完整测试可执行 npm test 和 npm run test:play。

## 还原范围

本项目为非官方校园漫游。位置和尺度基于公开地图、实拍、地形资料及人工估计，树木和车位仅示意。部分入口与路段为可玩性做了调整，不能用于实地导航或工程测量。

## 数据、素材与署名

[OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright) © 地理数据及派生数据按 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) 提供。校方照片只作建模参考。渲染使用 [Three.js](https://github.com/mrdoob/three.js)，叶片使用 [EZ-Tree](https://github.com/dgreenheck/ez-tree) 的 oak、ash、aspen 素材，两项 MIT 许可已随游戏 HTML 保留。

[Poly Haven](https://polyhaven.com/license) 的 CC0 贴图和天空已转为 WebP，包括 [Kloofendal](https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky)、[Industrial Sunset](https://polyhaven.com/a/industrial_sunset_puresky)、[Leafy Grass](https://polyhaven.com/a/leafy_grass)、[Trident Maple Bark](https://polyhaven.com/a/trident_maple_bark)、[Granite Tile 03](https://polyhaven.com/a/granite_tile_03)、[Concrete Pavement 02](https://polyhaven.com/a/concrete_pavement_02)、[Clean Asphalt](https://polyhaven.com/a/clean_asphalt)、[Beige Wall 002](https://polyhaven.com/a/beige_wall_002) 和 [Roof Tiles](https://polyhaven.com/a/roof_tiles)。

校园和雪山地形使用 [Copernicus DEM GLO-30](https://registry.opendata.aws/copernicus-dem/) 的 N36E117 局部采样，参考 [Mapzen Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) 核对变化方向。游戏用平滑地面衔接楼基、水面、球场和路口。公开地表高程包含楼顶和树冠影响，实际路面与短坡需要现场复核。数据说明见 `src/relief-data.js`、`src/hill-elevation.js` 与 源码内的 data/说明.md。

> produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved. The licensor and the organisations responsible for the Copernicus programme or data delivery accept no liability in connection with Copernicus WorldDEM-30.
