# 上游资产模板：三格人物设定参考图 & 35mm 角色剧照

当用户需要从零创建角色、或现有单张人物图缺少背面/细节导致视频生成容易漂移时，先使用以下模板生成标准上游资产。

---

## 模板 1：三格人物设定参考图（18% 中灰无影标准版）

> 适用场景：为 Seedance 2.5 / MAGI-2 提供标准角色卡（左格无头正面全身 + 中格背面全身 + 右格齐胸特写）。

```text
基于所附参考图，生成一张三格人物设定参考图。构图为一个横向画面，等分为三个并排的竖直分格 (three-panel character reference sheet)，格与格之间是干净纤细的分隔线。严格保持参考图中人物的面部、发型发色、身材比例、服装造型、配饰完全一致，三格中为同一人物、同一套造型。

左格 —— 正面全身，无头。人物身体正对镜头，从肩部以下直到脚部，双臂自然垂放身侧，双手放松张开，重心均匀落在双脚。没有头部、没有头发——没有任何东西高出肩线，胸前与肩上没有头发垂落。颈部在喉咙根部以一条干净、平整、边缘清晰的水平切口收束，如同无头人台模特，利落的雕塑感切边，不模糊、不虚化、不消散、无烟雾、无残影、无透明、无血迹、无解剖细节；切口之上只有空白背景。此格保留完整头顶空间，肩线上方留有充足空白，使人物在画面中的比例与位置与正常全身像一致。

中格 —— 背面全身，带头。同一人物从正后方拍摄，站姿笔直，头发从背后自然垂落，服装背面构造、裙摆/裤型、鞋履清晰可见，双臂自然垂放身侧，双手放松，重心均匀落在双脚，从头顶到鞋子完整入镜。

右格 —— 齐胸大特写，身份锁定。同一人物从头顶略上方到锁骨、仅露出服装最上缘的紧凑构图，脸部占据画面大部分，真正的近景特写。身体正对镜头，头部平视，双眼直视镜头，双唇闭合放松，中性克制的神情。只保留参考图里已经有的眉眼、睫毛与唇部。参考图没有的痣、印记不要添加。

三格统一背景：平坦均匀的 18% 中灰无缝背景，单一色值，无渐变无衰减 (flat 18% gray seamless)。无方向无阴影的正面照明，四周补光均匀一致，无主光侧、无阴影侧、无轮廓光、无边缘光 (shadowless frontal illumination)，背景无任何投影，脚下无接触阴影 (zero cast shadow)，三格光照完全一致。

真实照片级质感 (photorealistic)。右格面部为二十岁出头的成年女性，水光匀净，额与眼周平滑，无法令纹、无眼角细纹、无抬头纹、无面颊凹陷、无下颌松弛、无熟龄妆、无脸部粗颗粒。毛孔与轻微胶片颗粒只留在衣料和 18% 灰底上。发丝根根分明，织物纹理清晰 (fabric weave)。真实人类，真实相机拍摄，绝非塑料感、绝非渲染、绝非 CGI、无 AI 磨皮、无过度平滑。
```

用户写了具体岁数或年长人设时，把最后一句换成：

```text
真实照片级质感 (photorealistic)，皮肤可见细腻均匀毛孔与次表面散射，发丝根根分明，织物纹理清晰 (fabric weave)，轻微胶片颗粒。真实人类，真实相机拍摄，绝非塑料感、绝非渲染、绝非 CGI、无 AI 磨皮、无过度平滑。
```

右格的中性闭合嘴只用于角色卡锁身份。笑和微张唇写在定妆图与下游视频里。

---

## 模板 2：35mm 电影感单人剧照（英文版，用于直接起手定调）

> 结构公式：`[器材与景别] + [身份与微标记] + [服装与材质细节] + [场景与双动机光源] + [镜头参数与去CG胶片质感]`

```text
A cinematic <time of day> still photograph captured on a 35mm motion picture camera — an intimate <shot size> of <character identity; East Asian unless the user named another ethnicity; a numeric age only if the user gave one> <action> in <setting>, framed vertically in a <aspect ratio, e.g. 3:4 portrait>.

<Subject> is an East Asian woman in her early twenties unless the user named another ethnicity, age, or older role. Dewy even skin, smooth forehead and eye area. No numeric age, no fixed face formula, no invented mole or beauty mark. Expression and hair stay as the scene needs. An identity mark appears only when the user or the reference already has it.

<Subject> wears <garments the user described, with fabric, cut, and color>. Hands hold a prop only when the user or the reference includes one.

The setting is <environment details>. The primary lighting comes from <motivated practical light source 1, color & direction>, contrasted against <motivated light source 2 / rim light>.

Captured on a <focal length, e.g. 50mm cinema prime lens at f/2.0>. Dewy even skin on the face. Fine pores and 35mm film grain stay on the fabric and the background. <Atmospheric blacks and highlight roll-off> — photographed on real film, never CGI, never plastic, never 3D render.

Negative: nasolabial folds, crow's feet, forehead lines, hollow cheeks, slack jaw, mature makeup, coarse grain on the face, sharp mature bone structure.
```

用户写了具体岁数或年长人设时，面部改回：`Real human skin with fine visible pores, soft biological subsurface scattering`，并写上用户给的年龄。颗粒可以留在皮肤上。不要加用户没提过的痣、空手或裸肩。
