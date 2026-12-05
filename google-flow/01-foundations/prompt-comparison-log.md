# 实操 3：模糊提示词 vs 结构化提示词对比记录

> **练习目的**：直观感受补充“主体细节、具体动作、环境光线、镜头语言”后，画面可控度的提升。建议优先测试 `9:16` 竖屏比例，提前适应短视频构图。

---

## 实验组 A：日常场景（贴近手机实拍风格测试）

* **核心画面想法**：一杯放在窗边木桌上的冰美式，阳光照在杯壁上。
* **测试参数**：画幅 `9:16` | 模型档位：`Omni 1.2 Flash`

### 1. 模糊版（V1）
* **输入 Prompt**：
  > A cup of iced coffee on a wooden table near the window in the morning.
* **生成效果评估**：
  * 优点：提示词要求的内容全都实现了，冰咖啡装在玻璃杯里面放在木桌子上，靠近窗口且通过阳光和鸟叫可以判断是早上。
  * 缺陷/失控点：AI自己发挥想象杯子用了玻璃杯，还做了动态往杯子里面倒入牛奶的动画。还有为了用来说明是早上，AI还自己加入了阳光和鸟叫。从结果上来看，这些额外的发挥都挺好，但从另一个方面也说明了，如果提示词说的不清楚或者不限定在一定范围内，AI还是会按照自己的理解加入元素。

### 2. 结构化优化版（V2）
* **输入 Prompt**：
  > Close-up shot of a clear glass cup of iced americano with condensation droplets on a rustic wooden table beside a sunlit window. Warm morning sunlight casts soft window frame shadows across the table, dust motes floating in the air. Subtle slow push-in camera movement, natural realistic photography style, shallow depth of field.
* **生成效果评估**：
  * 改善点：运镜变稳、光影和质感更接近真实拍摄
  * 仍需调整的细节：杯子中的冰块莫名其妙的开始运动，看起来有点假

---

## 实验组 B：自由选题（建议测试一个手机难以实拍的奇观/转场镜头）

* **核心画面想法**：白天户外光线良好，商场外面一棵巨大的圣诞树，上面有很多装饰，有一些人在圣诞树下拍照。一个小女孩走到圣诞树下面，当她的手触碰到圣诞树的时候，圣诞树从顶端开始一层层往下点亮圣诞树上的灯饰，最后整颗树都发光。为了突出圣诞树的灯光，圣诞树开始发光开始，略微调暗环境光。当整颗树都亮起来的那个时间点，圣诞树背后燃放烟花。
* **测试参数**：画幅 `9:16` | 模型档位：`Omni 1.2 Flash`

### 1. 模糊版（V1）
* **输入 Prompt**：
  > 白天商场外有一颗巨大的圣诞树，上面有很多装饰，有一些人在圣诞树下拍照。一个小女孩走到圣诞树下面，当她的手触碰到圣诞树的时候，圣诞树开始从顶上往下逐层亮灯。全亮以后圣诞树背后燃放烟花。

  > There is a huge Christmas tree outside the mall during the day, with many decorations on it. Some people are taking photos under the Christmas tree. A little girl walked under the Christmas tree, and when her hand touched the tree, it began to light up layer by layer from the top down. After full daylight, fireworks will be set off behind the Christmas tree.
* **生成效果评估**：
  * 优点：我提示词里面提到的基本都实现了
  * 缺陷/失控点：小女孩触碰圣诞树的时候给的特写，然后切到全景圣诞树开始点亮的画面时，两个画面衔接有点不自然。

### 2. 结构化优化版（V2）
* **输入 Prompt**：
  > 白天户外光线良好，商场外面一棵巨大的圣诞树，上面有很多装饰，有一些人在圣诞树下拍照。一个小女孩走到圣诞树下面，当她的手触碰到圣诞树的时候，圣诞树从顶端开始一层层往下点亮圣诞树上的灯饰，最后整颗树都发光。为了突出圣诞树的灯光，圣诞树开始发光开始，略微调暗环境光。当整颗树都亮起来的那个时间点，圣诞树背后燃放烟花。固定镜头，广角，保持可以看到完整的圣诞树，不用做画面放大和缩小等变化。画面具有电影感。

  > The outdoor lighting is good during the day, and there is a huge Christmas tree outside the mall with many decorations. Some people are taking photos under the Christmas tree. A little girl walked under the Christmas tree, and when her hand touched it, the tree lit up the lights layer by layer from the top, and finally the whole tree shone. In order to highlight the lighting of the Christmas tree, it starts to emit light and slightly adjusts the ambient lighting. At the moment when the entire tree lights up, fireworks are set off behind the Christmas tree. Fixed lens, wide-angle, allowing for a complete view of the Christmas tree without the need for changes such as zooming in or out of the image. The picture has a cinematic feel.
* **生成效果评估**：
  * 改善点：效果挺好的，严格按照提示词生成了视频
  * 仍需调整的细节：无

---

## 阶段一小结（完成实操后填写）
1. 在本次测试中，对画面稳定度提升最明显的 2 个英文关键词是：`Close-up shot`、`shallow depth of field`。
2. 消耗 Credits 最划算的测试习惯是：先生成低画质视频来测试效果。尽量让提示词完整详细，确认没问题了以后再生成。