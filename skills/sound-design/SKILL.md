---
name: sound-design
description: 声音设计：漫剧配乐/音效/环境声/静默四层、逐镜配乐表、AI音乐提示词、cue sheet、响度。Use when 配乐、BGM、音效、环境声、声音设计、混音时。⏳未实测，2026-12-22抽增量自建。
---

# 声音设计（sound-design）⏳未实测

来源增量：kanjiang/AI_VIDEO_GENERATOR bgm-scoring 方法论（无许可证只借方法）+ atomcut/soundexpert cue sheet/响度表（MIT）。人声归 voice-prompt-designer/voice-dubbing-ai，剪辑响度尾部与 short-drama-edit 衔接。

1. 铁律：生成阶段提示词禁BGM，配乐后期做。视频模型自带音乐不可控、切镜断裂，后期配才连续。
2. 四层分开设计：BGM（情绪）/SFX（动作点）/环境声（空间）/静默（留白呼吸）。每镜四层各写有无，不全堆满。
3. 流程：情绪弧分析（全集紧张度曲线）→核心动机（一集一个主旋律/音色）→逐镜配乐表（镜号/时长/情绪/BGM/SFX/环境/静默）→AI音乐提示词（Suno/Udio/可灵，写风格/乐器/速度/情绪，不写歌词除非需要）→SFX时间线对齐动作帧→混音。
4. 音效分层：transient（起音）/body（主体）/tail（尾音），打击/法器/开门等关键音效三层齐才不假。
5. 响度：对白为王，BGM压在对白下（ducking），平台响度抖音约-14 LUFS量级，以 short-drama-edit 验收为准；静默段不填满，笑点/揭底前留呼吸。
6. 版权：现成音乐铺底版权自负，商用优先AI生成或免版税库，来源记进资产台账。
