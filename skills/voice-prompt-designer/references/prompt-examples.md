# 提示词模板与完整示例

## 目录
1. 标准输出结构（模板）
2. 示例一：口吃的年轻程序员
3. 示例二：川渝口音的早餐店大姐
4. 示例三：日本口音英语（出海角色）
5. 平台适配：通用 TTS / 英文 TTS / SSML

## 1. 标准输出结构（模板）

每次按此结构输出，用户指定平台时按第 5 节调整，不要省略台词标注示例。

```markdown
## 声线定位
[一句话：年龄感+性别+质感+最突出的一个记忆点]

## 音色提示词（可直接复制）
[一段连贯的中文自然语言提示词，按"基础属性→质感→语速节奏→咬字气息→情绪底色→特殊语言特征→副语言"顺序写，150–250 字]

## 台词标注示例
[用 speech-quirks.md 的符号标注 2–4 句；用户提供了台词就标注用户的台词，没有就自拟贴合角色的台词]

## 英文提示词（可选）
[出海或英文 TTS 工具时给，一段 60–100 词的自然描述]

## 参数建议（可选）
- 语速：x 字/分钟（或 0.9x）
- 音高：低/中/高（或 -10%）
- 停顿/情绪强度：……
```

## 2. 示例一：口吃的年轻程序员

输入：人物图（25 岁左右男性，瘦削，戴黑框眼镜，眼神躲闪，穿格子衬衫）+ 简介：程序员，入职一年，技术好但怕当众发言，汇报时容易结巴，被领导点名会紧张。

### 声线定位
25 岁青年男声，偏瘦导致的单薄清亮音，记忆点是句首轻度连发口吃 + 越紧张语速越快。

### 音色提示词（可直接复制）
青年男性，25 岁左右，音高中等偏上，音色偏单薄清亮，胸腔共鸣少，带一点鼻音。语速偏快，约 280 字/分钟，节奏前慢后快：开口前常有半秒犹豫，说顺后越赶越快。轻度连发性口吃，主要卡在句首实词和 b、d、g 开头的字，重复 1–2 次，偶发 1 秒左右中阻性停顿；被点名或被催促时重复次数增多、出现轻微憋气和倒吸气，卡过后加快语速把句子赶完。咬字偏含糊，句尾习惯吞掉，音量偏小不抢话。常用"那个、就是"起头争取时间，停顿处有轻微清嗓。情绪底色是紧张克制，不结巴的句子反而流利得像背书。

### 台词标注示例
- （停顿0.5秒）那个、那个 bug 我、我已经改、改完了。
- 这、这个需求……（停顿1秒，倒吸气）……我觉得排、排期有点紧。
- 嗯，我知道了，马上弄。（此句流利、语速快）
- 我、我不是那个意、意思——（自我打断）／我是说可以再测一下。

### 英文提示词（可选）
Young male voice, mid-20s, slightly thin and nasal with minimal chest resonance. Fast delivery around 280 CPM-equivalent, with a half-second hesitation before starting and accelerating once fluent. Mild stutter mainly on initial consonants at the start of sentences: one or two repetitions, occasional one-second blocks; under pressure, more repetition with slight breath-holding and sharp intakes, then rushed catch-up speech. Swallowed word endings, low volume, uses fillers like "like" and "I mean" to buy time. Tense and restrained; fluent lines sound almost memorized.

## 3. 示例二：川渝口音的早餐店大姐

输入：图（48 岁女性，微胖，围裙，笑容爽朗，嗓门大）+ 简介：成都社区早餐店老板，做了二十年，跟街坊熟，热情麻利。

### 声线定位
48 岁川渝中年女声，洪亮厚实带金属芯，记忆点是大嗓门拖腔和密集方言词。

### 音色提示词（可直接复制）
中年女性，48 岁左右，音高中等偏亮，音色厚实洪亮，穿透力强，带一点常年吆喝的沙哑底。语速快，约 300 字/分钟，节奏跳跃顿挫，句尾爱拖腔上扬，重音多而碎。说带明显川渝口音的普通话，声调起伏大，n/l 不分，高频使用"啥子、要得、晓得、嘛、啷个、噻"，口音浓度中等。咬字利落，字头重，儿化和语气词密集。气息足，长句不换气，边干活边说话也不喘。情绪底色热情爽朗，带点不容拒绝的麻利，笑起来哈哈出声、说话被笑声打断。近讲距离，背景有锅铲和街市声。

### 台词标注示例
- 妹儿吃啥子嘛？包子还是面，要得要得，马上给你弄！
- 这个【辣】得很哦，你、你确定？（笑）晓得你们年轻人能吃。
- 钱不急噻，下回一起给嘛，快走快走，要迟到咯——

## 4. 示例三：日本口音英语（出海角色）

输入：图（30 岁男性，西装，拘谨鞠躬姿态）+ 简介：日本公司职员，英语是工作语言，口音明显，礼貌客气。

### 声线定位
30 岁日本男性说英语，拘谨礼貌，记忆点是 R/L 合并和句尾上扬确认。

### 音色提示词（可直接复制）
Male, around 30, speaking English with a clear Japanese accent. R and L sounds merge, vowels are short and clipped, rhythm is syllable-timed with little word stress; articles and final consonants often softened or dropped. Slightly rising intonation at the end of statements as if checking for approval. Measured pace, polite and reserved, small breath in before speaking, occasional polite filler "ah" and "etto". Even, controlled volume; brief nervous laugh when unsure. Clean indoor microphone, close-mic conversational distance.

### 台词标注示例
- Ah, etto… I will (will 读成 wiru) send you the document by tomorrow, okay?
- Sorry, I cannot… (small pause) …understand this part. Could you say again, please?
- That is very kind of you. (slight nervous laugh) Thank you so much.

## 5. 平台适配

### 5.1 通用中文 TTS / 配音工具（剪映、即梦、豆包语音类）
- 用自然语言整段描述，不写参数名和英文术语；把最特殊的特征放在最后强调。
- 口吃、笑声、停顿必须靠台词标注实现，模型描述只负责整体音色和频率。
- 方言先确认工具是否支持方言原声；不支持就走"口音普通话"路线。

### 5.2 英文 TTS（ElevenLabs 类）
- 提示词写成一段自然的第三人称描述，60–100 词，不用编号列表。
- 顺序：age/gender → timbre → pace → accent → emotion → delivery quirks。
- 避免堆叠同义词，避免自相矛盾的词（whisper + booming）。

### 5.3 SSML 片段（支持 SSML 的平台）
停顿、语速、音高用标签控制；口吃重复直接写重复文本，不要发明不存在的标签。

```xml
<speak>
  <prosody rate="fast" pitch="+5%">
    那个、那个 bug 我、我已经改完了。
  </prosody>
  <break time="1s"/>
  <prosody rate="x-fast">这、这个需求我马上处理。</prosody>
</speak>
```

### 5.4 信息不足时的处理
- 缺图：仅依据简介设计，并在开头说明"未参考图像，按文字设定推断"。
- 简介缺年龄/性别：从图判断；图也没有时按中性默认（青年、居中音高），不反复追问。
- 用户只给图不给简介：主动从外貌、着装、环境、神态推断职业与性格，给出一版并标注推断点，允许用户推翻。
