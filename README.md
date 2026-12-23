# 画风志 · Frame Atlas

[打开 AI 视频审美图鉴 ↗](https://lhlGitHub.github.io/frame-atlas/)　·　策划与整理 [Hailey](https://x.com/HaileyAILabs)

[![逆光绘本奇幻](images/216a-sm.webp)](https://lhlGitHub.github.io/frame-atlas/#style-216)

四辑共收录 **101 种画风、102 张参考图**，完整对应知识库 `styles/` 的 **69 种画风**。每种配有通用风格词、画面提示词与动态建议，第二至四辑另附负面提示词。支持按 10 个统一分类标签和辑数（Vol. 01–04）筛选，或直接搜索材质、色彩和造型。

- **换题材**　复制通用风格词，补上新的主体、动作和景别。
- **研究原图**　打开画风详情，对照色板与美术拆解，切换到「画面复现」。[欧式手绘电影](https://lhlGitHub.github.io/frame-atlas/#style-202) 的两张图各有对应提示词。
- **做短片**　第一辑提供动态建议，第二至四辑提供视频动态与负面提示词。

收藏保存在当前浏览器。下载整个仓库并解压后，可以直接打开 `index.html` 离线浏览。

## 第四辑新增画风（知识库 69 种全量补齐）

Vol. 04（编号 401–451）收录第三辑未覆盖的其余 **51 种知识库画风**。加上 Vol. 03（301–318）直接对应的 18 种，`kbStyle` 字段已覆盖知识库 `styles/` 全部 **69 个编号（001–069，无遗漏、不重复）**；图鉴原有的 32 种画风也提供了相近视觉参考。全部条目通过 `kbStyle` 可回溯到知识库编号。

第四辑参考图在 LibTV 按画风匹配模型**纯文生图**生成（不使用参考图），模型记在 `model` 字段。生成中有一条经验提示：部分画面含文字标识容易触发审核或假字，提示词与负面词已做去文字处理。

## 统一分类标签（10 类）

全部 101 种画风统一归入以下 10 个分类标签（`category` 字段），「本次新增」筛选对应 Vol. 04（`recent: true`）：

东方传统画（12）、民间工艺（12）、绘画插画（15）、二维动画（16）、风格化 3D（9）、手工定格（7）、奇幻影像（4）、混合媒介（3）、图形与平面（10）、科幻与未来（13）

## 第四辑条目清单（按知识库编号排序）

- [柴油朋克重工业复古未来风](https://lhlgithub.github.io/frame-atlas/#style-401)　知识库 #003 · 铁灰飞艇 · 琥珀仪表光　（Style Image V7）
- [射线哥特古奇建筑风](https://lhlgithub.github.io/frame-atlas/#style-402)　知识库 #004 · 上翘飞檐 · 火箭灯柱　（Style Image V7）
- [太空时代有机现代风](https://lhlgithub.github.io/frame-atlas/#style-403)　知识库 #005 · 蛋形圆椅 · 太空针塔窗景　（Style Image V7）
- [磁带未来主义机箱风](https://lhlgithub.github.io/frame-atlas/#style-404)　知识库 #006 · 控制台前 · 磁带与绿荧光　（General image Pro）
- [赛博朋克霓虹雨夜风](https://lhlgithub.github.io/frame-atlas/#style-405)　知识库 #007 · 窄巷雨夜 · 霓虹与全息伞　（Style Image V7）
- [Y2K液态铬金属风](https://lhlgithub.github.io/frame-atlas/#style-406)　知识库 #008 · 液态金属 · 透明果冻椅　（Style Image V7）
- [光泽气泡自然科技风](https://lhlgithub.github.io/frame-atlas/#style-407)　知识库 #009 · 蓝天绿地 · 玻璃泡泡里的鱼　（General image Pro）
- [合成器浪潮落日网格风](https://lhlgithub.github.io/frame-atlas/#style-408)　知识库 #010 · 落日地平线 · 网格与跑车　（Style Image V7）
- [蒸汽波石膏拼贴风](https://lhlgithub.github.io/frame-atlas/#style-409)　知识库 #011 · 空商场 · 石膏像与棕榈窗　（Style Image V7）
- [太阳能朋克生态建筑风](https://lhlgithub.github.io/frame-atlas/#style-410)　知识库 #012 · 藤蔓穹顶 · 阳光垂直农场　（Style Image V7）
- [非洲未来主义王冠星舰风](https://lhlgithub.github.io/frame-atlas/#style-411)　知识库 #013 · 星舰王座 · 金饰与未来纹章　（Style Image V7）
- [废土拼装生存风](https://lhlgithub.github.io/frame-atlas/#style-412)　知识库 #014 · 荒漠孤站 · 拼装车与锈铁皮　（Style Image V7）
- [六边晶格未来界面风](https://lhlgithub.github.io/frame-atlas/#style-413)　知识库 #015 · 黑色终端 · 蓝色六边晶格　（General image Pro）
- [工笔三矾九染国风画](https://lhlgithub.github.io/frame-atlas/#style-414)　知识库 #017 · 绢本花鸟 · 海棠与绶带鸟　（Seedream 5.5）
- [日系经典赛璐璐平涂风](https://lhlgithub.github.io/frame-atlas/#style-415)　知识库 #021 · 放学电车口 · 海蓝与制服　（Style Image Niji 7）
- [吉卜力风水彩乡野手绘风](https://lhlgithub.github.io/frame-atlas/#style-416)　知识库 #022 · 风过草坡 · 红屋顶与自行车　（Style Image Niji 7）
- [新海诚式光斑天光动画风](https://lhlgithub.github.io/frame-atlas/#style-417)　知识库 #023 · 黄昏站台 · 电车与积雨云　（Seedream 5.5）
- [橡皮管美式复古卡通](https://lhlgithub.github.io/frame-atlas/#style-418)　知识库 #026 · 螺旋尾巴 · 吹号小乐手　（Style Image V7）
- [皮克斯式暖光3D动画风](https://lhlgithub.github.io/frame-atlas/#style-419)　知识库 #027 · 发光灯泡 · 小机器人的凝视　（Style Image V7）
- [梦工厂式丑萌喜剧3D风](https://lhlgithub.github.io/frame-atlas/#style-420)　知识库 #028 · 头顶蘑菇 · 抱臂小怪物　（Style Image V7）
- [文艺复兴古典蛋彩油画风](https://lhlgithub.github.io/frame-atlas/#style-421)　知识库 #029 · 拱廊庭院 · 持卷哲人与穹顶　（Style Image V7）
- [表现主义扭曲木刻色彩风](https://lhlgithub.github.io/frame-atlas/#style-422)　知识库 #032 · 斜街长影 · 青绿人脸与赤墙　（Style Image V7）
- [立体主义多视点切面风](https://lhlgithub.github.io/frame-atlas/#style-423)　知识库 #033 · 桌上吉他 · 瓶与乐谱切面　（Style Image V7）
- [极简硬边几何场域风](https://lhlgithub.github.io/frame-atlas/#style-424)　知识库 #036 · 灰白空间 · 三块锈红体　（General image Pro）
- [欧普视错觉波纹风](https://lhlgithub.github.io/frame-atlas/#style-425)　知识库 #037 · 颤动场 · 黑白波纹与红点　（General image Pro）
- [酸性液态金属迷幻图形风](https://lhlgithub.github.io/frame-atlas/#style-426)　知识库 #038 · 荧光黑场 · 液态金属与线框球　（Style Image V7）
- [限色像素点阵风](https://lhlgithub.github.io/frame-atlas/#style-427)　知识库 #039 · 暮色车站 · 32色像素小景　（General image Pro）
- [低多边形切面折纸风](https://lhlgithub.github.io/frame-atlas/#style-428)　知识库 #040 · 折面山谷 · 低模白鹿与松石　（General image Pro）
- [手捏指纹黏土定格风](https://lhlgithub.github.io/frame-atlas/#style-429)　知识库 #041 · 黏土厨房 · 偷吃果酱的圆滚偶　（General image Pro）
- [抖线速写淡彩插画](https://lhlgithub.github.io/frame-atlas/#style-430)　知识库 #042 · 老街转角 · 钢笔线与小提琴　（Style Image V7）
- [纯色几何扁平设计风](https://lhlgithub.github.io/frame-atlas/#style-431)　知识库 #043 · 骑行城市 · 六色几何块　（General image Pro）
- [2.5D分层视差看板风](https://lhlgithub.github.io/frame-atlas/#style-432)　知识库 #044 · 纸面山谷 · 四层景片小径　（Lib Image 2.6 Pro）
- [等距轴测微缩街区风](https://lhlgithub.github.io/frame-atlas/#style-433)　知识库 #045 · 袖珍街区 · 咖啡屋与小电车　（General image Pro）
- [现成物异质拼贴风](https://lhlgithub.github.io/frame-atlas/#style-434)　知识库 #046 · 城市切片 · 报纸、旧照与蓝布　（Lib Image 2.6 Pro）
- [没骨色韵晕染画](https://lhlgithub.github.io/frame-atlas/#style-435)　知识库 #048 · 没骨折枝 · 紫藤与粉荷　（Seedream 5.5）
- [白描十八描线韵画](https://lhlgithub.github.io/frame-atlas/#style-436)　知识库 #049 · 高士抚松 · 一线一呼吸　（Seedream 5.5）
- [界尺楼阁宫廷画](https://lhlgithub.github.io/frame-atlas/#style-437)　知识库 #050 · 水殿风来 · 重楼飞阁　（Seedream 5.5）
- [浅绛文人山水](https://lhlgithub.github.io/frame-atlas/#style-438)　知识库 #051 · 富春秋山 · 淡赭渔隐　（Seedream 5.5）
- [汉帛画漆绘三界风](https://lhlgithub.github.io/frame-atlas/#style-439)　知识库 #053 · 帛画三界 · 日乌金蟾与云龙　（Seedream 5.5）
- [清明上河风俗长卷风](https://lhlgithub.github.io/frame-atlas/#style-440)　知识库 #054 · 汴水虹桥 · 百业晨市　（Seedream 5.5）
- [木版年画套印娃娃画](https://lhlgithub.github.io/frame-atlas/#style-441)　知识库 #055 · 抱鱼胖娃娃 · 莲年与有余　（Seedream 5.5）
- [传统木雕木偶偶头风](https://lhlgithub.github.io/frame-atlas/#style-442)　知识库 #057 · 戏箱一隅 · 文武木偶与提线　（General image Pro）
- [惠山凤翔彩绘泥塑风](https://lhlgithub.github.io/frame-atlas/#style-443)　知识库 #058 · 案头泥娃 · 大阿福与泥咕咕　（General image Pro）
- [傩面彩绘脸谱符号风](https://lhlgithub.github.io/frame-atlas/#style-444)　知识库 #059 · 傩神面具 · 朱黑金纹与雉羽　（Lib Image 2.6 Pro）
- [唐卡描金坛城重彩画](https://lhlgithub.github.io/frame-atlas/#style-445)　知识库 #060 · 青金背光 · 度母与莲台　（Style Image V7）
- [纳西东巴神路图画风](https://lhlgithub.github.io/frame-atlas/#style-446)　知识库 #061 · 神路之旅 · 山川神兽与祭司　（Seedream 5.5）
- [竹骨灯彩透光绘风](https://lhlgithub.github.io/frame-atlas/#style-447)　知识库 #064 · 上元灯夜 · 走马宫灯与兔灯　（Lib Image 2.6 Pro）
- [内画鼻烟壶微景风](https://lhlgithub.github.io/frame-atlas/#style-448)　知识库 #065 · 方寸壶天 · 山水与粉彩瓶　（General image Pro）
- [青花釉下分水瓷画风](https://lhlgithub.github.io/frame-atlas/#style-449)　知识库 #066 · 青花缠枝 · 山水罐身　（General image Pro）
- [海派木偶片定格风](https://lhlgithub.github.io/frame-atlas/#style-450)　知识库 #067 · 神笔入画 · 少年与木刻贪吏　（General image Pro）
- [现代国漫东方重彩CG风](https://lhlgithub.github.io/frame-atlas/#style-451)　知识库 #069 · 沧海烈焰 · 少年战神与混天绫　（Style Image V7）

## 第三辑新增画风

Vol. 03（编号 301–318）对应知识库中 18 种适配图鉴审美的画风（编号见各条目 `kbStyle`），参考图在 LibTV 按画风选用合适模型生成（所用模型已记录在 `model` 字段）。

- [水墨留白写意动画风](https://lhlgithub.github.io/frame-atlas/#style-301)　溪山牧笛 · 墨牛与游鱼　（Seedream 5.5）
- [敦煌壁画岩彩风](https://lhlgithub.github.io/frame-atlas/#style-302)　石窟流云 · 伎乐天与九色鹿　（Seedream 5.5）
- [浮世绘锦绘版画动画风](https://lhlgithub.github.io/frame-atlas/#style-303)　大浪远山 · 木桥行人　（Style Image Niji 7）
- [装饰艺术几何摩登风](https://lhlgithub.github.io/frame-atlas/#style-304)　金色阶梯 · 翡翠裙与灵缇　（Style Image V7）
- [新艺术曲线装饰画](https://lhlgithub.github.io/frame-atlas/#style-305)　鸢尾圆环 · 红发女子与蜻蜓　（Style Image V7）
- [皮影透光镂刻动画风](https://lhlgithub.github.io/frame-atlas/#style-306)　灯影幕布 · 武将骑瑞兽　（Lib Image 2.6 Pro）
- [折纸折面定格动画风](https://lhlgithub.github.io/frame-atlas/#style-307)　折纸森林 · 红狐与纸鹤　（General image Pro）
- [民间剪纸套色动画风](https://lhlgithub.github.io/frame-atlas/#style-308)　葫芦藤架 · 背篓女孩与神鹿　（Seedream 5.5）
- [青绿山水金碧长卷风](https://lhlgithub.github.io/frame-atlas/#style-309)　金线青峰 · 水榭高士与长桥　（Seedream 5.5）
- [泼彩泼墨交融山水风](https://lhlgithub.github.io/frame-atlas/#style-310)　云涛泼彩 · 山脊一点红　（Seedream 5.5）
- [印象派外光笔触油画风](https://lhlgithub.github.io/frame-atlas/#style-311)　午后河岸 · 红阳伞与波光　（Style Image V7）
- [巴洛克明暗对照油画风](https://lhlgithub.github.io/frame-atlas/#style-312)　斜光红帷幕 · 披风旅人　（Style Image V7）
- [超现实梦境油画风](https://lhlgithub.github.io/frame-atlas/#style-313)　荒原长影 · 拱门与悬浮怀表　（Style Image V7）
- [波普丝网本戴点画风](https://lhlgithub.github.io/frame-atlas/#style-314)　蓝波点头巾 · 条纹汽水　（Style Image V7）
- [丝线刺绣针脚工艺风](https://lhlgithub.github.io/frame-atlas/#style-315)　青缎花鸟 · 翠鸟与山茶　（General image Pro）
- [靛蓝蜡染冰纹工艺风](https://lhlgithub.github.io/frame-atlas/#style-316)　蓝白山居 · 蜡刀花蝶　（Lib Image 2.6 Pro）
- [原子朋克复古未来插画](https://lhlgithub.github.io/frame-atlas/#style-317)　飞碟屋顶 · 橘衣女子与机械犬　（Style Image V7）
- [蒸汽朋克黄铜手绘电影风](https://lhlgithub.github.io/frame-atlas/#style-318)　云海飞艇 · 黄铜望远镜　（Style Image V7）

## 第二辑新增画风

- [东方青蓝工笔幻想](https://lhlgithub.github.io/frame-atlas/#style-215)　月下荷塘 · 石桥仕女
- [逆光绘本奇幻](https://lhlgithub.github.io/frame-atlas/#style-216)　森林灵兽 · 花灯相遇
- [高彩植物童话水粉](https://lhlgithub.github.io/frame-atlas/#style-217)　夏日花坡 · 白蝶
- [欧美复古赛璐璐](https://lhlgithub.github.io/frame-atlas/#style-218)　复古梳妆镜 · 金发女性
- [高精材质童话3D](https://lhlgithub.github.io/frame-atlas/#style-219)　星月女巫 · 肩头的猫
