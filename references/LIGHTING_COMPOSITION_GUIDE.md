# 光线、构图与景别操作手册

本手册把原始分类目录中常见的光线、镜头与构图描述整理为可组合的摄影控制项。它们是提示词语言，不代表模型一定能精确执行数值参数。

## 1. 光线选择

| 光线方案 | 适用目标 | 提示词要点 | 常见风险 |
|---|---|---|---|
| 柔和窗光 | 日常、温柔、肖像 | large soft window light, gentle falloff | 过平、缺乏层次 |
| 伦勃朗式侧光 | 半身肖像、沉稳气质 | key light at 45 degrees, subtle triangle on shadow cheek | 阴影过黑、脸部结构改变 |
| 蝴蝶光/正面柔光 | 美妆、干净定妆 | soft frontal key, subtle shadow under nose | 面部扁平 |
| 黄金时刻逆光 | 户外、浪漫、发丝轮廓 | warm backlight, controlled rim light | 脸部欠曝、发丝过曝 |
| 蓝调环境光 | 夜景、冷静、城市氛围 | blue-hour ambient, balanced skin exposure | 肤色偏蓝 |
| 霓虹混合光 | 科幻、夜街、赛博风 | motivated colored practical lights, controlled skin tones | 颜色污染身份识别 |
| 硬质侧光 | 戏剧、力量、编辑大片 | directional hard side light, defined shadow | 皱纹/结构被夸张 |
| 高调均匀光 | 清爽、商品式人物展示 | bright even studio lighting, soft shadows | 轮廓层次不足 |
| 低调单束光 | 悬疑、古堡、电影感 | low-key lighting, one motivated key, preserved facial detail | 暗部丢失锚点 |
| 雾光/丁达尔光束 | 奇幻、森林、空灵 | volumetric rays through haze, subject remains readable | 雾遮脸、细节丢失 |
| 烛光/暖灯 | 室内亲密、节日 | warm practical light, soft flicker impression | 橙色偏色 |
| 雪地漫射光 | 冬景、清冷 | broad diffuse snow bounce, protect highlights | 过曝、脸色灰白 |

### 光线反差建议
- 日常/下厨：暖色主光 + 柔和环境补光。
- 战斗/紧张：方向明确的冷色主光 + 适度高反差；脸部锚点仍需可辨。
- 雪景/湖边：冷环境色 + 适量暖色或服装色锚点，避免整张图单色吞没人物。
- 夜景/城堡：暗背景 + 轮廓光，面部曝光不能低到失去识别信息。
- 商业推广肖像：面部优先，背景和道具不能争夺视觉中心。

## 2. 景别与视角

| 景别/视角 | 用途 | 关键控制 |
|---|---|---|
| 大特写 | 眼妆、表情、面部锚点 | 面部占画面大，避免广角变形 |
| 头肩像 | 定妆、头像、情绪 | 眼睛清晰，头顶留白适度 |
| 半身像 | 推广图、互动、服装上半身 | 脸清晰，手部若入画需完整 |
| 三分之二身 | 兼顾服装与表情 | 腿部比例自然，避免腰腿截断 |
| 全身像 | 服装、体态、角色展示 | 头到鞋完整，留安全边距 |
| 环境远景 | 叙事、旅行、氛围 | 人物仍有可识别轮廓或色彩锚点 |
| 正面 | 身份基准、证件式展示 | 视线与肩线稳定 |
| 四分之三侧 | 自然肖像、转面 | 指定头部方向与身体方向，避免混淆 |
| 侧面 | 鼻梁、下颌、发际线 | 使用侧面参考；避免正面参考硬推极端角度 |
| 背面回眸 | 发型、服装背部、叙事 | 脸部只在可见范围内要求一致，不要强行露出完整正脸 |
| 俯拍/仰拍 | 强化亲近/力量/空间感 | 说明相机位置和人物视线，减少极端透视 |
| 过肩/第一视角 | 对话与沉浸叙事 | 明确镜头属于谁、画面中可见哪些身体部位 |

## 3. 构图检查

- 主体优先：人物是视觉中心，背景细节服务于叙事。
- 视线留白：人物看向画面一侧时，在视线方向留出空间。
- 三分法：用于自然叙事，不必强制每张都遵循。
- 居中对称：适合定妆、海报、仪式感画面。
- 前景遮挡：只遮挡边缘或局部，不应挡住身份标志。
- 头顶/脚部留白：全身图留足边距，除非用户明确要求紧裁切。
- 手部：动作要简单明确；复杂手势是高风险变量。
- 道具：尺寸、握持方式、接触点需明确，避免漂浮或穿模。
- 群像：先明确人数、位置、每人身份参考和关系，再写动作。

## 4. 画幅选择

| 比例 | 推荐用途 | 说明 |
|---|---|---|
| 1:1 | 头像、方形卡片 | 头肩像或居中主体 |
| 3:4 / 4:5 | 人物写真、半身/全身竖图 | 常用肖像画幅，具体支持取决于模型 |
| 9:16 | 手机壁纸、竖版海报 | 需要预留文字安全区时明确留白 |
| 16:9 | 横幅、电影感场景、桌面壁纸 | 人物可偏左/偏右布局 |
| 2:3 | 传统人像、全身展示 | 纵向空间较充足 |
| 自定义 | 特定版式 | 仅在工具实际支持时指定精确尺寸 |

## 5. 人脸占比与任务目标

“脸占画面约三分之一”只能作为某些半身推广图的构图参考，不是所有任务的硬规则：
- 定妆/身份校准：脸部应足够大、清晰、无遮挡。
- 推广半身图：可把脸作为视觉焦点，但不必机械量化到固定比例。
- 全身服装展示：脸仍需可辨，同时优先完整展示服装。
- 环境远景：允许脸较小，但不适合作为主要身份验证样本。

## 6. 提示词组合句式

```text
[shot size + camera angle], [subject placement + gaze direction],
[light source + direction + softness/contrast],
[color palette + background separation],
[aspect ratio if supported].
```

示例：
`Three-quarter medium portrait, subject placed slightly right with negative space in the gaze direction, soft window key light from camera-left, warm neutral palette, softly separated background, vertical 4:5 composition.`

## 7. 一致性优先级

当光线、风格或视角导致脸部难以识别时，优先级为：
身份可辨性 > 任务构图 > 氛围效果 > 装饰细节。
