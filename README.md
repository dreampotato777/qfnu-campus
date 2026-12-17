# 曲园漫游 · 曲阜师范大学曲阜校区

**本项目由 [@dreampotato777](https://github.com/dreampotato777) 与 AI（OpenAI Codex）共同开发。**

**[进入三维校园 →](https://dreampotato777.github.io/qfnu-campus/)**　手机和电脑都能玩，打开浏览器就能出发。

如果四季可以重来，你想先走哪条路？

从老南门走进曲园，在林荫大道上看秋叶，或是等到天黑，看文渊楼的灯光落进水里。地图上有 **48 个地点**，可以沿路步行，也可以切到空中，看看每天上课走过的路。

## 选一个季节出发

点击图片，直接到达图中的地点。

| 春 · 老南门 | 夏 · 文渊楼 |
| :---: | :---: |
| [![春日老南门，树影落在校门前](./02_001.webp)](https://dreampotato777.github.io/qfnu-campus/?season=spring&time=day#gate) | [![夏夜文渊楼，灯光映在水面上](./05_091.webp)](https://dreampotato777.github.io/qfnu-campus/?season=summer&time=night&mode=air#newlib) |
| **秋 · 林荫大道** | **冬 · 萃华园** |
| [![林荫大道两侧的金黄与深红秋叶](./18_121.webp)](https://dreampotato777.github.io/qfnu-campus/?season=autumn&time=sunset#avenue) | [![雪中的萃华园红墙和八角门](./12_181.webp)](https://dreampotato777.github.io/qfnu-campus/?season=winter&time=day#cuihua) |

## 第一次来，怎么逛？

试试从 [西区公寓九号楼](https://dreampotato777.github.io/qfnu-campus/?season=spring&time=day#nine) 出发。打开地图，搜索「西区9号楼中庭」，选「步行导航」，再点「自动走」。穿过门洞，就能看见中庭里的花树。

| 操作 | 手机 | 电脑 |
| --- | --- | --- |
| 行走与环视 | 左下角摇杆移动，单指拖动环视 | `WASD` 或方向键移动，鼠标拖动环视 |
| 查找地点 | 点小地图 | 按 `M` 打开地图 |
| 切换四季与光线 | 点上方季节按钮 | `Y` 换季，`T` 切换昼夜，`G` 看黄昏，`P` 切换雨后效果 |
| 俯瞰与拍照 | 点「俯瞰」或「拍照」，双指缩放 | `V` 切换航拍，`C` 进入拍照模式，空格保存照片 |

## 开发与建模

项目作者提出创意，提供校区地图与参考资料，确定漫游功能和视觉风格。Codex 参与资料整理、三维建模、交互功能开发、测试和部署。

《曲园漫游》是一个非官方的校园漫游项目。项目参考曲阜校区地图和校园照片，使用 Blender 建模，在浏览器里通过 WebGL 2 实时渲染。这个仓库存放网页、三维场景数据和地点预览图。

部分建筑立面和道路尺寸仍在根据实拍调整，导航仅供虚拟校园内游览。如果你发现哪栋楼、哪个门或哪段路和记忆里不一样，欢迎[留下反馈](https://github.com/dreampotato777/qfnu-campus/issues/new)，写上地点、观察方向和具体差异。
