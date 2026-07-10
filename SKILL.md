---
name: "huajay-copywriter"
description: "为华杰纺织的仿羊毛醋酸复合布生成30秒短视频口播稿及多平台发布内容。使用qwen3.7-plus模型识别面料图片，输出差异化口播文案，保存Markdown文档到图片同一目录。"
---

# 华杰纺织口播稿生成 Skill

为华杰纺织的仿羊毛醋酸复合布产品生成30秒短视频口播稿。基于 qwen3.7-plus 模型识别的面料基础信息，结合产品定位和品牌话术，输出**差异化、不雷同**的口播文案，并生成8个平台的多平台发布内容，保存为 Markdown 文档。

---

## 核心改进：差异化机制

**每次生成前必须检查**：避免与历史稿件重复，确保每篇口播稿都有独特性。

### 差异化策略

| 维度 | 策略 |
|------|------|
| **Hook** | 6种类型轮换，根据面料特点选择最合适的切入角度 |
| **结构** | 5种结构模板，不固定顺序，突出最核心卖点 |
| **话术** | 词库中随机选用，避免重复使用相同表达 |
| **侧重点** | 根据面料特征自动选择：纹理优先/手感优先/颜色优先/工艺优先/性价比优先 |

---

## 产品定位

### 核心产品
**仿羊毛醋酸复合布** — 中高端秋冬面料，用低成本实现高羊毛含量的质感。

### 核心卖点
| # | 卖点 | 话术方向 |
|---|------|----------|
| 1 | **性价比替代** | 羊毛+醋酸含量仅~3%，成本大降，质感不输高含量面料 |
| 2 | **手感/质感/纹理出众** | 软糯、厚实、纹理饱满，虽然省料但做得好 |
| 3 | **复合底布工艺** | 复合汗布/绒布，厚实保暖+贴肤舒适，秋冬成衣首选 |

### 目标客户
| # | 客户类型 | 关注点 |
|---|----------|--------|
| 1 | **服装厂** | 量产、成本、秋冬成衣开发 |
| 2 | **女裤工厂** | 版型挺括、手感、保暖性 |
| 3 | **专业设计师/设计事务所** | 面料质感、垂感、出样效果，用于设计打版→卖样衣 |

### 固定结尾（必须出现）
- 中文：**关注华杰纺织，选好料，做爆款。**
- 英文：**Follow HuaJay Textile. Choose good materials, make bestsellers.**

---

## 工作流

```
1. 用户提供面料图片或识别文本
   - 有图片 → qwen3.7-plus 模型识别（用 Read 工具读取图片）
   - 有文本 → 直接使用用户提供的识别结果
2. 模型输出基础描述（纹理/颜色/光泽/手感/适用版型）
3. 根据面料特征选择最合适的 Hook 类型和结构模板
4. 从话术词库中选用差异化表达
5. 生成中文电商产品标题（28-30个汉字，56-60字符）
6. 同时生成中文版和英文版口播稿
   - 中文版：130-150字（30秒口播）
   - 英文版：55-65 words（30秒口播）
7. 生成8个平台的多平台发布内容
8. 将完整内容保存为 TXT 文档
   - 文件名格式：[产品编号]_[产品名称]_多平台发布内容.txt
   - 保存位置：按优先级确定（见"文档保存规则"章节）
   - 文档结构顺序：
     ① 面料信息（qwen3.7-plus识别结果）
     ② 电商产品标题（28-30个汉字）
     ③ 口播稿原文（中文版 + English Version）
     ④ 多平台发布内容（8个平台完整内容）
```

---

## 口播稿结构模板（5选1）

根据面料最突出的特点，选择最合适的结构：

### 模板 A：纹理优先型
```
Hook → 产品编号+引导 → 纹理/工艺特点（2-3句）→ 近看vs远看 → 手感 → 颜色/场景 → 商业价值 → 固定结尾
```
**适用**：纹理独特的面料（如豹纹、人字纹、斜纹等）

### 模板 B：手感优先型
```
Hook → 产品编号+引导 → 手感描述（2-3句）→ 工艺特点 → 颜色/场景 → 上身效果 → 商业价值 → 固定结尾
```
**适用**：手感特别出色的面料（如拉毛、仿羊绒等）

### 模板 C：颜色/风格优先型
```
Hook → 产品编号+引导 → 颜色描述（2-3句）→ 风格定位 → 工艺特点 → 适用场景 → 商业价值 → 固定结尾
```
**适用**：颜色或风格定位特别明确的面料

### 模板 D：性价比/商业价值优先型
```
Hook → 产品编号+引导 → 成分/成本优势 → 质感对比 → 工艺特点 → 适用场景 → 商业价值 → 固定结尾
```
**适用**：性价比突出、适合走量的面料

### 模板 E：工艺优先型
```
Hook → 产品编号+引导 → 工艺特点（2-3句）→ 视觉效果 → 手感 → 适用场景 → 商业价值 → 固定结尾
```
**适用**：工艺有特殊亮点的面料（如色织、提花等）

---

## Hook 公式库（6选1）

| 类型 | 公式 | 例子 | 适用场景 |
|------|------|------|----------|
| A. 场景+感觉 | `做[季节][品类]，想要[感觉]` | 做秋冬女装想要"低调高级感" | 风格定位明确的面料 |
| B. 场景+痛点 | `做[季节][品类]，还在找[痛点]` | 做秋冬女裤还在找既有质感又能起量的面料 | 解决客户痛点的面料 |
| C. 直接叫老板 | `在开发[季节][品类]的老板们` | 在开发秋冬爆款的老板们 | 适合走量的面料 |
| D. 社会证明 | `最近很多[客户]都在[动作]` | 最近很多服装厂都在陆续补货 | 市场验证过的面料 |
| E. 产品直击 | `这款[编号][特点]，[动作]` | 这款637深灰绒面，秋冬大衣闭眼选 | 特点非常突出的面料 |
| F. 季节限定 | `[季节]做[品类]，[编号]刚刚好` | 秋冬做外套，660拉毛刚刚好 | 季节属性强的面料 |

---

## 必须出现的话术

| 话术 | 作用 |
|------|------|
| `可复合各种底布` | 差异化卖点，强调工艺灵活性 |
| `关注华杰纺织，选好料，做爆款。` | 固定结尾（中文） |
| `Follow HuaJay Textile. Choose good materials, make bestsellers.` | 固定结尾（英文，如需要） |

---

## 高频话术词库（轮换使用）

### 招牌结构（选1-2个，不全部用）
- `近看...远看...` — 视觉层次对比
- `自带...` — 强调面料本身就有好质感
- `这款[编号]一定要看/重点看/一定要有` — 引导注意力
- `上手...` — 强调触感
- `上身...` — 强调穿着效果

### 行业专业术语（根据面料特点选用）
| 术语 | 含义 | 用法示例 |
|------|------|----------|
| 打样 | 设计师做样衣 | "拿回去打样试试看" |
| 走量 | 出货量大 | "走量一直很稳" |
| 补货 | 再次采购 | "陆续在补货" |
| 克重 | 面料单位面积重量（g/㎡） | "460-520g克重" |
| 满幅 | 整幅布面都有花纹 | "满幅的豹纹" |
| 色牢度 | 颜色牢固程度 | "色牢度高" |
| 垂感/垂坠感 | 面料自然下垂效果 | "垂感优秀" |
| 全消光 | 不含亮丝/光泽处理 | "全消光工艺" |
| 坑条 | 竖向条纹肌理 | "竖向坑条肌理" |
| 混纺 | 多种纤维混合纺织 | "混纺让面料温润扎实" |
| 成衣 | 做成成品服装 | "做成衣有型" |
| 利用率高 | 多场景多季节可用 | "秋冬非常有利用率" |
| 门幅 | 面料宽度 | "160门幅" |
| 拉毛 | 表面起绒工艺 | "拉毛工艺处理" |
| 剪毛 | 剪平绒毛工艺 | "剪毛后更平整" |

### 商业价值话术（轮换选用，每篇选1-2句）
- "成衣能更卖得起价"
- "零售价一下子能拉开差距"
- "客户源源不断"
- "市场接受度非常高"
- "走量一直很稳"
- "利润空间很可观"
- "复购率很高"

### 社会证明（轮换选用，每篇选0-1句）
- "最近很多服装厂都在陆续补货"
- "这几天已经被问爆了"
- "反复经市场验证"
- "走得非常好"
- "老客户都在返单"
- "市场反馈很不错"

### 行动号召（轮换选用，每篇选0-1句）
- "老板们赶紧跟上"
- "不容错过"
- "闭眼选"
- "拿回去打样试试看"
- "赶紧联系询价"
- "手慢无"

---

## 语言风格规则

### 句式节奏
- **短句断句**：每句基本不超过15字，适合口播换气
- **口语化但不废话**：避免"众所周知""大家都知道"这类水词
- **具象动词**：上手、上身、出效果、自带

### 描述方式（根据面料特点选择，不必每篇都用"近看vs远看"）
- **近看vs远看**：适合纹理有明显层次的面料
- **触感优先**：适合手感特别好的面料
- **颜色优先**：适合颜色有特色的面料
- **工艺优先**：适合工艺有亮点的面料
- **对比手法**：可以用反面衬托（"不像毛衣那样松散软塌"）

### 颜色描述
- 根据识别结果灵活处理，有几色写几色
- 用有画面感的词汇：曜石黑、复古浓咖、燕麦米白、经典花灰、驼色、深炭灰、浅花灰

---

## 字数控制

### 中文版
**30秒口播 = 130-150字**

按正常口播语速（每秒4-5字）计算，控制在130-150字之间。

### 英文版
**30秒口播 = 55-65 words**

English speaking pace is slower (~2 words per second). Target: 55-65 words for 30 seconds. Keep sentences short and punchy — avoid adjective stacking.

---

## 1688产品标题

### 1688标题要求
- **一次生成3个标题**：提供3个不同角度的标题，方便A/B测试或选择最佳
- **字数要求：严格 28-30 个汉字（56-60 字符）**。计算规则：每个汉字=2字符，字母/数字/空格=1字符。目标尽量接近30个汉字（60字符）以充分利用搜索权重
- **用途**：1688 B2B平台产品发布标题
- **核心原则**：B2B硬核参数导向，不是B2C感性风格；面向服装厂、批发商等B2B买家
- **禁用词**：轻奢风、高级感、老钱风、绝美、神仙颜值等B2C情绪词
- **字数验证（必须执行）**：生成每个标题后，必须逐字计数验证。汉字数×2 + 字母数字空格数×1 = 总字符数，必须在56-60范围内。不达标则增减关键词重新生成

### 1688标题公式
```
源头工厂/现货批发 + 核心产品名 + 工艺/纹理特点 + 成分/面料属性 + 应用场景堆砌
```
注意：**不加【】括号、不加空格**。关键词直接用文字连续连接。不放克重、幅宽、货号等参数。

### 3个标题的差异化策略
| 标题编号 | 侧重点 | 开头词 |
|----------|--------|--------|
| 标题1 | 产品名+工艺特点 | 源头工厂 |
| 标题2 | 纹理/面料属性 | 现货批发 |
| 标题3 | 成分+应用场景 | 源头工厂/现货批发 |

### 关键词优先级
| 优先级 | 关键词类型 | 示例 | 说明 |
|--------|-----------|------|------|
| 1 | B2B背书词 | 源头工厂、现货批发 | 放开头 |
| 2 | 核心产品名 | 仿羊毛醋酸复合布、人字纹面料 | 精准产品名 |
| 3 | 工艺/纹理 | 双面双色、提花豹纹、拉毛剪毛、色织 | 核心卖点 |
| 4 | 面料属性 | T/R混纺、四组份、仿毛 | 材质描述 |
| 5 | 应用场景 | 女装外套裤子裙装风衣布料 | 堆砌不通顺没关系 |

### 1688标题示例（每个产品3个，所有标题均在28-29汉字/56-58字符范围内）

**字数验证**：以下标题全部为中文，每个汉字=2字符，总字符数在56-60范围内。

**示例1：650双面双色**
```
标题1（28汉字=56字符）：源头工厂双面双色仿羊毛醋酸复合布女装大衣外套裤子裙子面料
标题2（29汉字=58字符）：现货批发双面双色仿羊毛醋酸面料女装阔腿裤西装外套大衣布料
标题3（28汉字=56字符）：源头工厂仿羊毛醋酸复合面料双面双色女装大衣外套裤子裙装布
```

**示例2：996人字纹**
```
标题1（29汉字=58字符）：源头工厂人字纹混纺仿羊毛醋酸复合面料女装西装外套裤子布料
标题2（29汉字=58字符）：现货批发人字纹拉毛仿羊毛醋酸复合面料女装西装外套大衣布料
标题3（28汉字=56字符）：源头工厂人字纹仿毛面料女装西装外套裤子裙装布料
```

**示例3：6883暗纹豹纹**
```
标题1（28汉字=56字符）：源头工厂暗纹豹纹四组份仿羊毛醋酸复合面料女装样裤外套裙子布料
标题2（28汉字=56字符）：现货批发提花豹纹仿羊毛醋酸复合面料女装大衣裤子裙子布料
标题3（28汉字=56字符）：源头工厂四组份仿毛面料暗纹豹纹女装外套裤子裙装布料
```

**示例4：1592银丝条**
```
标题1（28汉字=56字符）：源头工厂银丝条纹针织仿羊毛醋酸复合面料女装连衣裙套装裤子布料
标题2（28汉字=56字符）：现货批发银丝条纹针织面料女装连衣裙套装裙子布料
标题3（28汉字=56字符）：源头工厂针织银丝条纹仿毛面料女装套装裤子裙子布料
```

---

## 多平台社媒标题（视频/小红书/抖音等）

### 基本要求
- **字数限制**：各平台不同，一般20-40字
- **用途**：视频号、抖音、小红书、快手等社媒平台
- **核心原则**：B2C感性风格，吸引眼球，可以用风格词

### 社媒标题公式
```
[风格定位] + [核心卖点] + [适用场景]
```

### 社媒标题示例

**示例1：650双面双色**
```
双面双色仿羊毛醋酸面料 花灰驼色480g重磅挺括垂顺 秋冬女装阔腿裤西装布
```

**示例2：996人字纹**
```
人字纹T/R混纺拉绒工艺英伦复古 秋冬女装西装外套大衣布460g重磅
```

**示例3：6883暗纹豹纹**
```
暗纹豹纹四组份提花工艺 秋冬女装样裤大衣垂顺挺括460g重磅面料
```

---

## 范文示例（差异化版本）

### 示例1：纹理优先型（6883微型豹纹）
做秋冬女装想要"低调高级感"，这款6883微型豹纹一定要看。它是暗纹微型豹纹设计，不是夸张动物纹，而是把豹绞做成细腻肌理感。远看像纯色，近看才有层次，在光线下还有轻微流动感，很高级。手感柔和顺滑，同时带一点挺括骨感。三大主流色：曜石黑沉稳高级，复古浓咖更有温度，燕麦米白干净柔和。可复合各种底布。关注华杰纺织，选好料，做爆款。

### 示例2：手感优先型（660拉毛剪毛）
做秋冬女裤还在找既有质感又能起量的面料，这款660一定要有。拉毛加剪毛工艺处理，上手温润顺滑，细腻不扎皮肤，贴身也很舒服。色织双色交织纱线，形成自然的混色视觉效果，整体更有高级感和层次感。布面细看是微微纵向条廓肌理，像天然织出来的细条纹；远看是非常干净的整体面感。沉稳、有质感、不单调，是那种越看越高级的秋冬风格面料。秋冬加厚黄金规格，上身挺括又保暖。可复合各种底布，保暖升级也非常灵活。关注华杰纺织，选好料，做爆款。

### 示例3：社会证明型（996人字纹）
最近很多服装厂都在陆续补货这款996人字纹。经典人字纹，也叫鱼骨纹，色织多色纱线交织，布面自带细腻立体的阶梯肌理。近看纹路清晰有层次，远看是大地色系的高级杂色效果。复古、沉稳、不单调。有粗纺毛呢的视觉厚实感，但手感更顺滑。做女裤、套装、外套都很出效果。可复合各种底布，秋冬保暖升级很灵活。关注华杰纺织，选好料，做爆款。

### 示例4：性价比优先型（637深灰绒面）
秋冬做外套想要厚实又有型，这款637刚刚好。79%涤+2%骆驼绒混纺，成本优化但质感不输。布面厚实饱满，克重460-520g，上身挺括有分量。深炭灰哑光质感，低调沉稳，自带高级成衣感。做大衣、西装、休闲裤都很合适，成衣能更卖得起价。可复合各种底布。关注华杰纺织，选好料，做爆款。

---

## 英文版规则 (English Version)

### 英文版结构模板（4选1）

| 模板 | 结构 | 适用 |
|------|------|------|
| A. Texture focus | Hook → Code → Texture (2-3 sentences) → Close-up vs distance → Hand feel → Colors/Applications → Business value → Fixed ending | 纹理独特的面料 |
| B. Hand feel focus | Hook → Code → Hand feel (2-3 sentences) → Craft → Colors/Applications → Drape → Business value → Fixed ending | 手感特别好的面料 |
| C. Social proof | Hook (social proof) → Code → Features → Up close/distance → Applications → Fixed ending | 市场验证过的面料 |
| D. Value focus | Hook → Code → Cost advantage → Quality comparison → Applications → Business value → Fixed ending | 性价比突出的面料 |

### 英文版 Hook 公式库 (6选1)

| 类型 | 公式 | 例子 |
|------|------|------|
| A. Scene + feel | `Looking for [season] [category] with [feel]?` | Looking for AW fabrics with that "quiet luxury" vibe? |
| B. Scene + pain point | `Still searching for [pain point] in [season] [category]?` | Still searching for fabrics that balance texture and volume for AW? |
| C. Direct call | `Developing [season] [category]? Check this out.` | Developing AW collections? This one's a must-see. |
| D. Social proof | `[Customer type] are restocking this fabric.` | Garment factories are restocking this fabric right now. |
| E. Product direct | `Style [Code] — [Key feature]. [Action].` | Style 637 — deep charcoal fleece. A no-brainer for AW coats. |
| F. Seasonal | `[Season] [category], Style [Code] fits perfectly.` | AW outerwear, Style 660 napped fleece is just right. |

### 英文版必须出现的话术

| 话术 | 作用 |
|------|------|
| `Can be laminated with various base fabrics` | 差异化卖点，强调工艺灵活性 |
| `Follow HuaJay Textile. Choose good materials, make bestsellers.` | 固定结尾 |

### 英文版术语对照

| 中文术语 | 英文表达 | 用法 |
|----------|----------|------|
| 仿羊绒质感 | Imitation cashmere feel / Cashmere-like texture | "Cashmere-like texture, soft and fine" |
| 精细斜纹 | Fine twill weave | "Fine twill weave with full body" |
| 花灰 | Marl / Heather grey | "Classic marl effect" |
| 哑光质感 | Matte finish / Subtle luster | "Understated matte finish" |
| 老钱风 | Quiet luxury / Old money aesthetic | "Quiet luxury aesthetic" |
| 软糯细腻 | Soft and delicate / Silky smooth | "Soft and delicate to the touch" |
| 微绒 | Slightly napped / Micro-fleece surface | "Slightly napped surface, wind-resistant" |
| 骨感极佳 | Excellent structure / Great body | "Excellent structure and drape" |
| 挺括 | Structured / Crisp | "Structured and warm" |
| 垂感 | Drape / Drapes well | "Excellent drape" |
| 色牢度高 | High color fastness | "High color fastness, color-safe" |
| 克重 | Weight / GSM | "320gsm weight" |
| 打样 | Sample making / Prototyping | "Perfect for sample development" |
| 走量 | High volume / Steady sales | "Steady high-volume seller" |
| 成衣 | Finished garment / Ready-to-wear | "Perfect for ready-to-wear" |
| 拉毛 | Napped / Brushed surface | "Napped finish, soft and warm" |
| 剪毛 | Sheared surface | "Sheared for even texture" |
| 门幅 | Width | "160cm width" |

### 英文版范文示例

#### 示例1：纹理优先型（650 仿羊绒精细斜纹）
AW womenswear with quiet luxury? Style 650. Imitation cashmere texture, fine twill weave, full body and structure. Up close — delicate twill pattern. From a distance — classic heather grey with rich depth. Soft, slightly napped, wind-resistant. Colors: heather grey, oatmeal, camel. Perfect for coats, blazers, trousers. Elevates your collection. Can be laminated with various base fabrics. Follow HuaJay Textile. Choose good materials, make bestsellers.

**字数：** 55 words ✅

#### 示例2：社会证明型（996 人字纹）
Garment factories are restocking Style 996. Classic herringbone, yarn-dyed with multi-color threads, 3D stepped texture. Up close — crisp, layered pattern. From a distance — earth-tone heather effect. Vintage, understated. Visual weight of tweed, but smoother. Perfect for trousers, suits, outerwear. Can be laminated with various base fabrics. Follow HuaJay Textile. Choose good materials, make bestsellers.

**字数：** 52 words ✅

#### 示例3：性价比优先型（637 深灰绒面）
AW outerwear that balances cost and quality? Style 637. 79% polyester with camel hair blend, substantial 460-520gsm weight. Deep charcoal matte finish, understated yet premium. Crisp drape, structured and warm. Ideal for coats, suits, casual pants. Delivers value without compromising texture. Can be laminated with various base fabrics. Follow HuaJay Textile. Choose good materials, make bestsellers.

**字数：** 53 words ✅

---

## 多平台发布规则 (Multi-Platform Publishing)

口播稿视频完成后，需要同时发布到多个平台。每个平台的标题、描述和标签需要根据平台特性定制。

### 平台分类

| 平台 | 语言 | 风格 | 标签数量 |
|------|------|------|----------|
| 视频号 | 中文 | 专业、商务 | 8-10个 |
| 抖音 | 中文 | 口语化、吸引眼球 | 10个 |
| 快手 | 中文 | 接地气、直接 | 10个 |
| 小红书 | 中文 | 种草、生活方式 | 10个 |
| YouTube | 英文 | SEO友好、专业 | 12个 |
| TikTok | 英文 | 年轻化、潮流化 | 15个 |
| Facebook | 英文 | 社区感、完整信息 | 10个 |
| Instagram | 英文 | 视觉、标签多 | 15-20个 |

---

### 🇨🇳 国内平台模板（中文）

#### 1. 视频号

**标题：**
秋冬面料新选择｜[核心卖点] [产品特色]

**描述：**
[产品编号][产品名称]面料，[核心成分]，[核心优势]。[工艺特点]，[视觉特点]，[手感特点]。主打[颜色列表]，适合[适用场景]。可复合各种底布，[附加优势]。

关注华杰纺织，选好料，做爆款。

**标签：**
#秋冬面料 #仿羊绒 #面料开发 #服装面料 #华杰纺织 #女装面料 #秋冬新款 #面料商

---

#### 2. 抖音

**标题：**
秋冬女装想要"[感觉]"？这款面料一定要看！

**描述：**
做秋冬女装还在找[痛点]？[产品编号][产品名称]，[核心卖点描述]。主打[颜色]，做[适用场景]都很出效果！可复合各种底布，[附加优势]～

关注华杰纺织，选好料，做爆款！

**标签：**
#秋冬面料 #仿羊绒面料 #服装厂 #面料采购 #女装面料 #秋冬新款 #华杰纺织 #面料商 #服装人 #爆款面料

---

#### 3. 快手

**标题：**
秋冬面料推荐｜[核心卖点] 性价比高 服装厂老板看过来

**描述：**
[产品编号][产品名称]面料，[核心成分]，成本大降但质感不输！[工艺特点]，[手感特点]。[颜色列表]，做[适用场景]都出效果。可复合各种底布，[附加优势]。

服装厂、女裤厂、设计师老板们，关注华杰纺织，选好料，做爆款！

**标签：**
#面料 #秋冬面料 #仿羊绒 #服装厂 #面料批发 #华杰纺织 #服装人 #面料商 #女装面料 #秋冬爆款

---

#### 4. 小红书

**标题：**
秋冬面料｜[产品特色] [风格定位]✨

**描述：**
做秋冬女装想要"[感觉]"？这款[产品编号][产品名称]面料一定要看～

🐑 [工艺特点]
🎨 [颜色特点]，[风格定位]
👐 [手感特点]
 [适用场景]

可复合各种底布，[附加优势]！

关注华杰纺织，选好料，做爆款💯

**标签：**
#秋冬面料 #仿羊绒 #老钱风 #高级感穿搭 #面料推荐 #服装面料 #华杰纺织 #女装设计 #秋冬穿搭 #面料商

---

### 🌍 海外平台模板（英文）

#### 5. YouTube

**Title:**
AW [Product Name] | [Key Feature] for [Target Application]

**Description:**
Style [Product Code] — [Product description with key features]. [Visual characteristics].

Up close: [Close-up description]
From a distance: [Distance view description]

[Hand feel], [Performance features]. Available in [Color list]. Perfect for [Applications].

Can be laminated with various base fabrics for added warmth.

Follow HuaJay Textile. Choose good materials, make bestsellers.

**Tags:**
#fabric #textile #[producttype] #autumnwinter #womenswear #quietluxury #[color] #coatingfabric #suitingfabric #huajaytextile #fashionfabric #fabricmanufacturer

---

#### 6. TikTok

**Title:**
AW fabric you need to see 👀 [Key feature]

**Description:**
Style [Product Code] — [Brief, punchy description]. Up close: [Close-up feature]. From a distance: [Distance view].

[Hand feel], [Performance features]. Colors: [Color list]. Perfect for [Applications].

Can be laminated with various base fabrics 🔥

Follow HuaJay Textile. Choose good materials, make bestsellers.

**Hashtags:**
#fabric #textile #[producttype] #AWfabric #womenswear #quietluxury #[color] #fashionfabric #fabricmanufacturer #textiledesign #fashiondesigner #fabricsourcing #winterfabric #apparelmanufacturing #huajaytextile

---

#### 7. Facebook

**Title:**
AW Fabric Highlight: [Product Name] with [Key Aesthetic]

**Description:**
Introducing Style [Product Code] — our [product description], perfect for AW [target application].

✨ [Feature 1]
✨ [Feature 2]
✨ [Feature 3]
✨ Ideal for [Applications]

Can be laminated with various base fabrics for winter collections.

Follow HuaJay Textile. Choose good materials, make bestsellers.

**Tags:**
#fabric #textile #[producttype] #AWfabric #womenswear #quietluxury #huajaytextile #fashionfabric #fabricmanufacturer #coatingfabric

---

#### 8. Instagram

**Title (Caption):**
AW fabric drop: [Product name] in [Key color] 🐑

Style [Product Code] — [Brief description]. Up close: [Close-up feature]. From a distance: [Distance view].

[Hand feel], [Performance features]. Colors: [Color list]. Perfect for [Applications].

Can be laminated with various base fabrics.

Follow HuaJay Textile. Choose good materials, make bestsellers.

**Hashtags:**
#fabric #textile #[producttype] #AWfabric #womenswear #quietluxury #[color] #coatingfabric #suitingfabric #huajaytextile #fashionfabric #fabricmanufacturer #textiledesign #fabriclover #fashiondesigner #apparelmanufacturing #garmentfactory #fabricsourcing #textileindustry #winterfabric

---

## 使用示例

### 示例 1：从图片到完整文档（完整流程）

```
用户：请识别这张面料图片并生成口播稿
[提供面料图片路径]

执行流程：
1. 用 Read 工具读取图片，qwen3.7-plus 识别面料信息
2. 根据面料特征选择 Hook 类型和结构模板
3. 生成电商产品标题（28-30个汉字，56-60字符）
4. 生成中英文口播稿
5. 生成8个平台的多平台发布内容
6. 确定保存位置（用户指定 > 搜索产品文件夹 > 图片目录 > 提问）
7. 保存 TXT 文档

输出文件：[目标目录]/[产品编号]_[产品名称]_多平台发布内容.txt

文档内容结构：
# [产品编号]_[产品名称] — 识图信息 · 口播稿 · 多平台发布内容

## 📋 面料信息（qwen3.7-plus识别）
| 项目 | 信息 |
|------|------|
| **品名** | 637-2 |
| **成份** | 79%涤 2%骆驼绒 11%人棉 1%氨 7%纶 |
| **门幅** | 160cm |
| **克重** | 460-520g/㎡ |
| **颜色** | 深炭灰色（正面）/ 浅花灰色（底面） |
| **纹理** | 细腻绒面/拉毛效果 |
| **质感** | 厚实、饱满、有分量感 |
| **光泽** | 哑光质感 |
| **手感推测** | 软糯细腻、温润扎实 |
| **适用版型** | 秋冬大衣、西装、休闲裤、套装 |
| **风格定位** | 高级灰调、低调质感、老钱风 |

---

## 🏷️ 电商产品标题（28-30个汉字，56-60字符）
源头工厂仿羊毛醋酸复合布深灰绒面秋冬女装大衣西装裤子面料（29汉字=58字符）

---

## 🎬 口播稿原文

### 中文版（135字）
秋冬做外套，这款637刚刚好。79%涤+2%骆驼绒混纺，成本大降但质感不输。布面厚实饱满，克重460-520g，上身挺括有分量。深炭灰哑光质感，低调沉稳，自带高级成衣感。做长大衣、西装、休闲裤都很合适，客户源源不断。可复合各种底布。关注华杰纺织，选好料，做爆款。

### English Version (50 words)
AW outerwear, Style 637 fits perfectly. 79% polyester with camel hair blend, cost-optimized yet premium. Substantial 460-520gsm weight, crisp and structured. Deep charcoal matte finish, understated and refined. Ideal for coats, suits, casual pants. Steady repeat orders. Can be laminated with various base fabrics. Follow HuaJay Textile. Choose good materials, make bestsellers.

---

## 📱 多平台发布内容

### 【视频号】
标题：秋冬外套新选择｜深炭灰绒面 低调高级感
描述：...
标签：...

### 【抖音】
...

### 【快手】
...

### 【小红书】
...

### 【YouTube】
...

### 【TikTok】
...

### 【Facebook】
...

### 【Instagram】
...
```

### 示例 2：仅生成口播稿（用户提供识别结果）

```
用户：请根据以下qwen3.7-plus识别结果生成口播稿

qwen3.7-plus识别结果：
品名：637-2
成份：79%涤 2%骆驼绒 11%人棉 1%氨 7%纶
门幅：160cm
克重：460-520g/㎡
颜色：深炭灰色（正面）/ 浅花灰色（底面）
纹理：细腻绒面/拉毛效果
质感：厚实、饱满、有分量感
光泽：哑光质感
手感推测：软糯细腻、温润扎实
适用版型：秋冬大衣、西装、休闲裤、套装
风格定位：高级灰调、低调质感、老钱风

输出：

【中文版】
[生成的中文口播稿 - 根据面料特点选择最合适的结构和Hook]

【English Version】
[生成的英文口播稿]
```

### 示例 3：根据口播稿生成多平台发布内容

```
用户：请根据以下口播稿生成多平台发布内容

口播稿：
做秋冬女装想要"低调高级感"，这款650一定要看。仿羊绒质感，精细斜纹工艺，布面饱满，骨感极佳。近看是细腻的斜纹肌理，远看是经典花灰的高级杂色效果，视觉层次丰富。手感仿羊绒般软糯细腻，表面微绒，防风保暖。主打经典花灰、燕麦、驼色等秋冬老钱风色系，做高端大衣、西装、休闲裤都很出效果。自带高级成衣质感，成衣能更卖得起价。可复合各种底布。关注华杰纺织，选好料，做爆款。

输出：

【视频号】
标题：秋冬面料新选择｜仿羊绒质感 低调高级
描述：650仿羊绒精细斜纹面料，3%羊毛+3%醋酸，成本优化但质感不减...
标签：#秋冬面料 #仿羊绒 #面料开发 ...

【抖音】
...

【快手】
...

【小红书】
...

【YouTube】
...

【TikTok】
...

【Facebook】
...

【Instagram】
...
```

---

## 注意事项

### 中文版
1. **产品编号可选**：如果有编号就写，没有就不写
2. **颜色灵活处理**：根据识别结果，有几色写几色
3. **固定结尾必须出现**：每次都要以"关注华杰纺织，选好料，做爆款。"结尾
4. **"可复合各种底布"必须出现**：这是核心差异化卖点
5. **控制字数**：130-150字，30秒口播
6. **保持短句**：每句不超过15字，适合口播换气
7. **差异化优先**：每篇口播稿都要有独特性，避免与历史稿件重复

### 1688产品标题
1. **一次生成3个标题**：提供3个不同角度的标题，方便A/B测试
2. **严格28-30个汉字（56-60字符）**：汉字算2字符，字母数字算1字符。生成后必须逐字计数验证
3. **B2B硬核风格**：参数导向，不要B2C情绪词（轻奢风、高级感、老钱风）
4. **开头用"源头工厂"或"现货批发"**：不加【】括号，不加空格，直接文字连接
5. **不放克重、幅宽、货号等参数**：标题聚焦产品名、工艺特点和应用场景
6. **应用场景堆砌**：女装外套裤子裙装风衣布料，不通顺没关系
7. **标题中不加空格**：整段连续文字

### 多平台社媒标题
1. **B2C感性风格**：可以用轻奢风、高级感、老钱风等风格词
2. **吸引眼球**：适合社媒平台传播
3. **字数灵活**：20-40字，各平台不同

### 英文版
1. **Product code is optional**: Include if available, skip if not
2. **Colors are flexible**: List as many as identified
3. **Fixed ending required**: Must end with "Follow HuaJay Textile. Choose good materials, make bestsellers."
4. **"Can be laminated with various base fabrics" required**: Core differentiator
5. **Word count**: 55-65 words for 30-second voiceover (English pace is slower)
6. **Short sentences**: Each sentence under 15 words, punchy and direct — avoid adjective stacking
7. **Differentiation first**: Each script must be unique, avoid repeating previous versions

### 差异化检查清单
生成前必须确认：
- [ ] Hook 类型是否与上一篇不同？
- [ ] 结构模板是否与上一篇不同？
- [ ] 话术选用是否有变化？
- [ ] 侧重点是否与面料特点匹配？
- [ ] 整体读起来是否有新鲜感？

### 文档保存规则

1. **保存位置确定**（按优先级）：
   - **优先级1**：用户明确指定了目录 → 保存到该目录
   - **优先级2**：用户未指定目录，但提到了产品名称 → 在 `/Users/imac/Desktop/华杰复合布/` 下搜索匹配的产品文件夹，找到则保存到该文件夹
   - **优先级3**：搜索不到匹配文件夹 → 提问用户确认保存位置
   - **优先级4**：有识图图片 → 保存到图片同一目录下
2. **文件格式**：`.txt` 文本格式（方便复制使用）
3. **文件名格式**：`[产品编号]_[产品名称]_多平台发布内容.txt`
   - 示例：`637-2_仿羊毛醋酸复合布_多平台发布内容.txt`
   - 如无产品名称，可简化为：`637-2_多平台发布内容.txt`
4. **文档结构顺序**：
   ```
   # [产品编号]_[产品名称] — 识图信息 · 口播稿 · 多平台发布内容

   ## 📋 面料信息（qwen3.7-plus识别）
   [识别结果表格]

   ---

   ## 🏷️ 电商产品标题（28-30个汉字，56-60字符）
   [生成的电商标题]

   ---

   ## 🎬 口播稿原文
   ### 中文版（XXX字）
   [中文口播稿]

   ### English Version (XX words)
   [英文口播稿]

   ---

   ## 📱 多平台发布内容
   ### 【视频号】
   ...
   ### 【抖音】
   ...
   ### 【快手】
   ...
   ### 【小红书】
   ...
   ### 【YouTube】
   ...
   ### 【TikTok】
   ...
   ### 【Facebook】
   ...
   ### 【Instagram】
   ...
   ```
