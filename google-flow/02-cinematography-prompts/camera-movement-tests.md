# 实操 2：同主体同场景“三镜运镜控制测试”

> **练习目的**：保持同一个场景（温馨客厅角落）和核心元素不变，只改变**景别与机位运动**，亲手验证不同运镜词在 Flow 中的实际表现，以及哪种运镜最适合与手机实拍融合。

* **统一测试参数**：画幅 `9:16` | 模型：`Veo 3.1 - Lite`（或当前默认轻量档位）

---

## 镜头 A：固定广角机位 + 局部元素出现（模拟“局部增补”基础功）

* **训练目标**：验证 `Static locked-off wide shot` 能否让房间背景保持稳固不动，只让局部物品发生变化。
* **直接复制以下 Prompt 到 Flow 生成**：
  > `Static locked-off wide shot of a cozy modern living room with a grey fabric sofa, a wooden coffee table, and natural afternoon light coming from a window on the left. In the empty corner on the right, a lush green Christmas tree decorated with warm glowing fairy lights magically appears and gently sparkles, casting soft warm golden reflections onto the wooden floor. Realistic handheld smartphone video quality, natural room lighting, no camera movement.`
* **生成结果验收记录**：
  * **机位稳定性（1~5分）**：`___ / 5`（画面整体有没有乱晃或漂移？）
  * **局部光影融合度（1~5分）**：`___ / 5`（圣诞树的暖光有没有自然照亮旁边的地板？）
  * **问题记录与改进思路**：

---

## 镜头 B：缓慢推进机位（模拟“情绪聚焦/转场前奏”）

* **训练目标**：验证 `Slow smooth push-in` 的推进节奏是否平稳，主体细节在靠近过程中是否保持一致。
* **直接复制以下 Prompt 到 Flow 生成**：
  > `Medium shot transitioning with a slow smooth push-in toward a lush green Christmas tree standing in the corner of a sunlit living room. Warm fairy lights twinkle softly among the pine needles and glass ornaments. Soft afternoon daylight from the left window blends with the warm tree lights. Natural candid camera look, shallow depth of field, 9:16 vertical.`
* **生成结果验收记录**：
  * **推镜流畅度（1~5分）**：`___ / 5`（推进速度是否均匀？有没有突然跳帧？）
  * **细节稳定度（1~5分）**：`___ / 5`（树枝和灯珠在拉近后有没有扭曲变形？）
  * **问题记录与改进思路**：

---

## 镜头 C：手持微晃特写（模拟“手机实拍无缝穿插”）

* **训练目标**：验证 `Close-up` + `subtle handheld camera movement` 能否做出和真人拿手机凑近拍一模一样的质感。
* **直接复制以下 Prompt 到 Flow 生成**：
  > `Close-up shot with subtle handheld camera movement focusing on a hand gently hanging a red glass ornament onto a branch of a Christmas tree indoors. Warm glowing fairy lights softly blurred in the background, natural window daylight on the fingers, authentic smartphone video look, natural skin texture, shallow depth of field.`
* **生成结果验收记录**：
  * **手机实拍相似度（1~5分）**：`___ / 5`（如果把这条剪进你的手机 Vlog 里，违和感强不强？）
  * **手部与物体物理准确度（1~5分）**：`___ / 5`（手指数量、挂饰重力是否正常？）
  * **问题记录与改进思路**：

---

## 阶段二实操小结
1. 三种运镜中，最稳固、最适合做“局部元素增补”的是镜头 `___`，原因是：
2. 最像手机实拍原片质感、最适合直接穿插剪辑的是镜头 `___`，原因是：