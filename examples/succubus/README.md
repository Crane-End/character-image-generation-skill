# 彩蛋：魅魔绯樱（结衣生成）

![绯樱基准](01-baseline.webp)
![绯樱月夜露台](02-terrace.webp)
![绯樱窗边茶彩蛋](03-tea-egg.webp)

收到Kirito通知：3 张绯樱魅魔当彩蛋放 GitHub 示例，完整提示词发来放 README 推广。人物词三张共用，场景词各一张，都在这里了。

人物词（绯樱，三张共用）

中文：绯樱，成年女性，外貌约 26 岁；粉色大波浪长发及腰、粉色小犄角、尖耳、紫眼（眼尾微挑）、红唇、皮肤白皙；粉色蝠翼、爱心尾巴；深酒红丝绒束身长裙 + 蕾丝；气质慵懒优雅，带一点危险的玩味。

英文：Photorealistic vertical portrait, full-body shot of an adult female succubus, about 26 years old, standing and facing the camera. Long wavy pink hair falling to her waist, small curved pink horns, pointed ears, vivid purple eyes with slightly upturned outer corners, red lips, and fair skin. Pink bat wings folded behind her back, and a slender tail with a heart-shaped tip curls beside her. She wears an elegant deep burgundy velvet corset gown with lace trim. Her expression is a subtle enchanting half-smile, eyes looking directly at the viewer, graceful, alluring and refined, with a hint of playful danger. Dark luxurious background with soft violet ambient light, cinematic lighting, shallow depth of field, extremely detailed, photorealistic, no deformities, no extra fingers, no text, no watermark.

场景词

图 1 基准：正面全身，暗紫华丽背景，全部锚点一次亮相，脸锁死。场景已在上面英文里（dark luxurious background, soft violet ambient light）。

图 2 月夜露台：只改场景 + 角度。以基准图为身份参考，脸、粉发、犄角、尖耳、紫眼、红唇、蝠翼、爱心尾、酒红长裙全部不变；月夜露台，三分侧身回眸，蝠翼微展。英文：Moonlit garden terrace at night, three-quarter side view, head turned back over her shoulder, pink bat wings slightly spread, cool moonlight with warm terrace lights.

图 3 窗边茶彩蛋：只改场景 + 道具。以基准图为身份参考，其他全部不变；黄昏窗边坐着喝茶，室内暖光、窗外暮蓝；彩蛋：爱心尾巴尖卷成爱心、窗台藏一只小黑蝙蝠、茶杯上有爱心。英文：Sitting by a window at dusk holding a teacup, warm indoor light against dusky blue outside; her heart-tipped tail curls into a heart shape, a tiny black bat hides on the windowsill, a heart on the teacup.

批量做法都是一样的：先立基准，再带基准图做身份参考，一次只改一项，所以三张脸是一张脸。


## v1.3 示例评估说明

这三张图可作为“同一角色、不同场景”的定性示例，但不能单凭三张成功图证明普遍一致性。当前记录没有模型名称、完整参数、全部失败候选或独立身份相似度测量，因此不标注量化身份分数。

建议复现实验时补充：模型/工具名称、生成日期、每次输入的参考图、完整提示词、候选总数、失败候选、用户确认状态，以及身份/任务/画质三项独立评价。

## Kirito 生成（2027-01-01，待 Crane 审核）

同一人物绯樱（成年 26 岁，粉色大波浪及腰、粉色犄角、尖耳、紫色上挑眼、红唇、白皙皮肤、粉色蝠翼、心形尾尖），以 01-baseline.webp 为身份基准图锁脸生成，服装端庄。

| 文件 | 类型 | 内容 | 状态 |
|---|---|---|---|
| 04-kirito-baseline-hall.webp | 基准全身 | 暗厅正面全身，深酒红丝绒长裙，紫色氛围光 | 候选图，待 Crane 审核 |
| 05-kirito-side-window.webp | 侧面半身 | 城堡拱窗边侧面半身，月光轮廓光 | 候选图，待 Crane 审核 |
| 06-kirito-cafe-daily.webp | 日常换装 | 明亮咖啡馆，米白针织长裙，双手捧茶 | 候选图，待 Crane 审核 |
| 07-kirito-terrace-dusk.webp | 黄昏场景 | 城堡露台三分之二身，紫橙黄昏天空 | 候选图，待 Crane 审核 |

![04 基准全身](04-kirito-baseline-hall.webp)
![05 侧面半身](05-kirito-side-window.webp)
![06 日常换装](06-kirito-cafe-daily.webp)
![07 黄昏场景](07-kirito-terrace-dusk.webp)

### 身份词（Kirito 4 张共用，逐字）

- EN: Photorealistic vertical portrait of an adult woman, about 26 years old, long wavy pink hair falling to her waist, small curved pink horns, pointed ears, vivid purple eyes with slightly upturned outer corners, red lips, fair skin, pink bat wings folded behind her back, slender tail with a heart-shaped tip, elegant deep burgundy velvet long gown with lace trim, fully modest coverage, lazy elegant and playfully dangerous expression, extremely detailed, no text, no watermark.
- 中文：写实竖版人像，成年女性约26岁，粉色大波浪长发及腰，小巧弯曲的粉色犄角，尖耳，鲜明紫色眼睛眼尾微微上挑，红唇，白皙皮肤，粉色蝠翼收拢在背后，纤细尾巴带心形尾尖，优雅深酒红丝绒长裙带蕾丝边，服装端庄完整覆盖，慵懒优雅带一点危险玩味的表情，极致细节，无文字，无水印。
