# 高定超模反差喜剧 · Couture model vs. vending machine

15s · 9:16 · 1080p · 视频 MAGI-2 reference · 静帧 gpt-image-2.6

生成于 2026-12-02 15:08 UTC，对应 Skill 版本 `58b2478`（初版提交前的工作区版本 / pre-commit working tree of the initial skill）。下面是这条成片实际用到的全部提示词原文。

Generated 2026-12-02 15:08 UTC, Skill version `58b2478`. Below is every prompt actually used for this clip, verbatim.

## 1. 定妆照 / Still · 苏菲角色参考

模型 / model: `gpt-image-2.6`

<img src="img/vending-machine-1.jpg" width="360" alt="苏菲角色参考">

```text
Cinematic full-body character reference photo, vertical 9:16, shot on 35mm cinema prime lens, real film still, not CG.
Subject "Sophie": an elegant, cool and glamorous woman about 25 years old, high-fashion supermodel look, sculpted bone structure, slightly upturned cat-like eyes, one tiny black beauty mark just below the outer corner of her RIGHT eye, bold matte true-red lipstick, voluminous airy dark-brown long loose wavy curls. She wears a minimalist burgundy (wine-red) velvet slip evening gown with thin spaghetti straps, open back, tailored to her waist and hips, with a high side slit on her leg; clean visible collarbones and shoulders; black 10cm patent-leather stiletto sandals; true-red nail polish. Tasteful, elegant, fully covered, no exposure.
She stands three-quarter view, mid-stride walking toward frame right on a wet night sidewalk beside a convenience store, one hand lightly brushing hair behind her ear, aloof confident expression, eyes not looking at camera. Height about 173cm.
Lighting only from practical sources: 2800K warm orange street lamp rim-lighting her hair and bare shoulders from her right, cool 5600K white neon spill, reflections in thin rain puddles with real shoe contact shadows. Real skin pores and subsurface scattering, velvet with fine dark-red sheen. Color ratio: 60% wet blue-black asphalt and dark glass, 30% burgundy velvet and warm skin, 10% cold white neon and red accents. Shallow depth of field, bokeh background.
No text, no logo, no watermark, no studio lighting, no plastic skin, no anime.
```

## 2. 定妆照 / Still · 贩卖机场景参考

模型 / model: `gpt-image-2.6`

<img src="img/vending-machine-2.jpg" width="360" alt="贩卖机场景参考">

```text
Cinematic environment reference photo, vertical 9:16, 35mm cinema prime lens, real film still, late night after rain.
A wet city sidewalk beside a convenience store at night. On the RIGHT side of the frame, against a wall, stands a slightly old, worn white automatic vending machine about 190cm tall, its glass display window angled toward the front-left of the frame. Inside, rows of snacks on metal spiral coils lit by cold 5600K white LED tubes. On the THIRD row, one glossy plastic snack bag (about 15cm x 10cm) printed with a simple red chili pepper graphic, bright red packaging, is stuck hanging diagonally on the edge of the metal spiral coil, not dropped. Black pickup tray at the bottom. Glass has realistic reflections.
Left side of frame: open wet sidewalk leading in from the left (the path a person would walk in from), thin rain puddles reflecting neon bokeh and a 2800K warm orange street lamp. No people.
Color ratio: 60% wet blue-black asphalt and dark glass, 30% warm amber street light, 10% cold white neon and red snack packaging. Practical light sources only, moody, photoreal texture.
No readable text, no brand logos, no watermark, no UI.
```

## 3. 视频 / Video · 高定超模反差喜剧

模型 / model: `magi-2-reference` · 输入 / input: #1 苏菲角色参考、#2 贩卖机场景参考

```text
参考图绑定：@Image1（图1）= 【苏菲】的唯一造型基准（脸部五官、右眼角下方泪痣、正红唇妆、深棕大波浪卷发、酒红色丝绒吊带露背高开叉长裙、黑色漆皮细高跟凉鞋、正红指甲）；@Image2（图2）= 场景与道具基准（雨后湿润便利店人行道、画右靠墙的陈旧白色自动贩卖机、第三排螺旋弹簧上斜卡着的红色辣椒图案辣条）。全片严格保持与参考图一致。

高定超模反差喜剧，15秒，9:16竖屏，单条连续四镜头叙事。
整体风格：35mm 电影实拍质感，真实皮肤毛孔与次表面散射，180°快门自然运动模糊。色彩 60% 深夜湿冷蓝黑柏油路与玻璃暗部 / 30% 酒红丝绒长裙与暖调肌肤 / 10% 贩卖机冷白霓虹与正红零食包装。只用场景内实际光源（5600K 贩卖机冷白 LED、2800K 暖橙路灯、水洼反射光），无影棚补光、无 CG 塑料肌。第 0.0 秒人物已在运动中。无字幕、无水印、无 UI。
角色：【苏菲】约25岁，性感冷艳高定超模，骨相立体，微挑猫系眼，右眼角下方极小黑色泪痣，烈焰正红哑光唇，蓬松深棕大波浪长卷发；酒红色丝绒吊带露背高开叉长裙，黑色10cm漆皮细高跟凉鞋，正红指甲。造型全片不变，绝不走光。身高含高跟鞋约183cm，贩卖机190cm，真实比例。夜风轻拂发丝与裙摆，水洼有鞋底接触阴影与倒影。
道具：一包约15×10cm、印红色辣椒图案的亮面塑料袋辣条，初始卡在贩卖机第三排金属螺旋弹簧之间。
空间轴线：苏菲从画左走来，贩卖机在画右靠墙，玻璃橱窗朝画左斜前方；苏菲全程从左向右移动、面向贩卖机，绝不越轴。

SHOT 1（0.0–3.5s）顶级香水广告级登场：50mm f/1.8 浅景深，低机位仰拍跟拍，从左向右平稳推进，前景虚化掠过霓虹灯牌边缘。苏菲踩细高跟在湿地面大步款款走来，右肩微斜，左手食指与中指撩过耳侧卷发向后一撩，高开叉裙摆随步伐扬起露出修长小腿；2.2s 行至贩卖机斜前方放慢，下颌微扬，朝画右贩卖机投去冷艳侧颜眼神，红唇微启轻吐夜气。暖路灯为右侧发丝和裸背勾金边，背景蓝调散景。不直视镜头。
SHOT 2（3.5–7.0s）优雅按钮与致命卡货：85mm 近景特写，轻微手持呼吸感。3.5s 红指甲右手食指优雅轻点发光按钮；4.2s 拉焦到橱窗内，第三排螺旋弹簧转半圈后卡死，红色辣条斜挂在铁丝边缘左右晃两下后不动；5.5s 小幅拉远带入她贴近玻璃的侧脸，迷离双眼瞬间定格，冷艳凝固成不可置信的怨念，眉心克制微蹙，下颌绷紧，死盯辣条。冷白LED照亮脸庞，玻璃上有同步的半透明倒影。手指自然，不穿透玻璃。
SHOT 3（7.0–11.5s）优雅崩塌与硬核物理：35mm 全身中景，固定机位正侧面。7.0s 她面无表情，左手把裙摆向上提少许，高跟鞋前脚掌稳稳蹬地；8.2s 右手掌按住贩卖机顶部边缘稳住重心，腰臀后沉蓄力；9.3s 爆发，用右侧臀胯狠狠撞向贩卖机侧面金属板，一记“铁山靠”；9.5s 贩卖机真实物理微震、顶部微晃；10.2s 卡住的辣条脱离铁丝垂直落入底部黑色取货槽。全程冷酷女杀手般的严肃扑克脸。因果顺序：先撞击，后震动，再掉落。无穿模、无走光。
SHOT 4（11.5–15.0s）王者战利品与绝美退场：50mm 中近景转后撤跟拍，微仰。11.5s 她优雅屈膝下蹲又利落起身，左手已从取货槽抓出红色辣条，甩一下大波浪长发，瞬间切回超模气场；12.6s 低头用红唇和牙齿咬住包装袋左上角，手腕一扯撕开缺口，两根红指甲手指捏出一根油亮鲜红辣条叼进嘴角；13.5–15.0s 叼着半截辣条，高冷傲娇目不斜视，踩着猫步走向画右深处，留下摇曳的酒红色露背长裙背影与湿地面修长倒影。袋子始终拿在左手，不凭空消失。绝不笑场。

声音（严格按时间，无任何对白与旁白）：0.0–3.5s 慵懒迷离的爵士萨克斯广告配乐，细高跟敲击湿润石板路“哒、哒、哒”；4.2s 清脆金属按键“滴”声与弹簧电机“嗡——咔哒”卡死声；5.5s 爵士乐刺耳“滋啦”断音骤停，只剩贩卖机压缩机低沉“嗡嗡”底噪；9.0s 高跟鞋摩擦地面“吱”；9.4s 沉闷厚重金属撞击“哐当！”；10.2s 包装袋掉进取货槽“啪嗒”；11.5s 炫酷自信的爵士萨克斯重新满血响起；12.8s 牙齿咬撕塑料包装“嘶啦”；随后远去的高跟鞋清脆脚步声。

负面约束：静止发呆开场、机械定格、慢动作子弹时间、字幕、花字、水印、品牌Logo、UI、塑料皮肤、过度磨皮、动漫渲染、廉价CG、影棚强补光、服装漂移、面部漂移、泪痣消失或移位、衣衫不整、走光、衣物破损、低俗特写、多手多指、手部穿模、手指穿透玻璃、关节反折、高跟鞋扭曲、越轴、左右反转、无接触机器自震、辣条凭空出现或消失。
```
