---
name: puppet-animation-2d
description: 毒老板火柴人分层资产绑定口型动画铁律。Use when 2D动画人偶火柴人。
---

# 2D人偶动画

铁律先行：资产图与成片人物必须一模一样（人物/胳膊/衣服/手势/表情/发型/配色），先出资产图经用户确认再做视频；禁止代码重绘变样、禁止移动/缩放/摇晃/说话抖动整张贴图冒充动画。why-it-sucks-explainer 已装，本 Skill 管分层绑定与引擎选型。

## 知识点

1. 没有开箱即用、一装就完美复刻毒老板（Toxic office）的 Skill；最接近的是三件套：方法论 Skill（calesthio `2d-character-rig-animation`，分件/枢轴/FK/IK/姿势表情库/口型/走路循环/QA，只借规范）+ 骨骼引擎候选（Rigby2D/OpenBone）+ 自建 rig 渲染层（推荐主线）。
2. 自建 rig 做法：头/躯干/上臂/前臂/手/大腿/小腿/脚分件贴图，枢轴 FK 转动、双骨 IK（手够目标）、姿势库、动作表 JSON（时间/姿势/缓动/表情/嘴型）；人物像素仍是资产原图，符合一模一样铁律。工作量约分件资产半天、rig 渲染器 1 天、走路+口型半天，先 3 秒对峙样片验证再量产。
3. 分件资产清单（每角色一套）：头、躯干、左右上臂、左右前臂、左右手（指/摊/握/垂 4 手型）、左右大腿、左右小腿、左右脚、眉眼嘴多套；场景桌椅电脑须同风格配套资产切件（如原号淡紫墙/日历/橙文件柜/紫长桌/灰笔记本/紫椅，员工 Emp 工牌、老板 Mgr 工牌），禁止自建卡片家具。
4. 走路靠迈腿不滑动：步态相位由移动距离/步长推导、支撑脚掌钉地不滑、摆臂与腿反相、重心上下+左右转移；路径绕桌不穿家具。借 antigravity-cartoon-3d 的 walkAlong/膝 IK/脚钉地思路，不装其 3D 世界。
5. 物理轨迹：每动作带预备（小幅反向 anticipation）→动作→落定 settle 三拍，弧线手部轨迹、ease-in-out 加速减速、跟随重叠、落地小回弹；手势表情按文案意思写进动作表（指人/摊手/抱臂/拿文件），布局按剧情对峙站位（员工坐桌内椅+桌遮下半身、老板站桌边、视线朝向一致）。
6. 口型跟配音：词级时间（faster-whisper 对齐脚本词，vo_words 当 beat clock，帧号=round((s-T0)*24)+1）驱动嘴型图切换，响度辅助；嘴型 hysteresis 防抖。字幕均分近似是缺陷，要换真词级对齐。
7. Rigby2D（587 stars，Apache-2.0）：AutoRig 分层 PSD/SVG、IK、物理、Whisper viseme 口型、4K 导出、内置 MCP 35 工具，专为 AI 设计；硬伤是 alpha、网格变形拉扯像素违资产一致、MCP 里不能直接渲染视频要去编辑器出片。只作实验/骨骼参考，不进生产；若试须关网格变形只用刚性骨骼。
8. OpenBone（70 stars，MIT）：Spine 式骨骼网格 IK 物理、状态机混合、口型、MCP+CLI，JS/TS 代码小好 fork；同样新且小，文件格式未冻结、单人维护风险。
9. Moho Pro + Moho Studio MCP 是真 2D 骨骼软件里 AI 操作最完整的一条：82 个 MCP 工具（79 实时 Lua RPC+3 宿主）、Smart Bone 转头/表情拨盘、Papagayo/Rhubarb 口型、Foot IK 走路循环、CLI 无头渲染 `Moho.exe -r`、lua_execute 逃生口；代价 Moho Pro 约 $399.99 一次性（Debut $59.99 受限）、MCP 只支持 Windows（放小米笔记本，Mac mini 不行）、MCP 项目很新星数个位数须自验。用户已选免费路线，勿默认推荐付费。
10. Blender 免费路线：Grease Pencil 矢量无锯齿 + 图片平面 cut-out 保资产一致，bpy 是完整 Python API（MCP 只是封装）、headless 渲染、Mac 硬件加速、2160×3840 现成；二次开发不 fork 源码、只写 bpy 插件层（剧本解析→姿势库 NLA→口型时间轴→渲染队列）。但关节分离/肩枢轴错/头朝向问题换 Blender 不自动消失，rig 须认真搭一次验一次；中文版 bpy 节点名是中文，脚本按节点 type 查找。
11. CTA（Cartoon Animator）无脚本/MCP 通道 AI 指挥不了；Toon Boom Harmony 有 JS/Python 脚本但订阅 $31–143/月、4K 约 $606/年、学习曲线陡、无现成 MCP。Spine Essential $69/Pro $379、编辑器脚本弱、游戏向；DragonBones 编辑器停更只剩运行时；Synfig/OpenToonz/Pencil2D 是 GUI/逐帧向、无 agent 接口，进不了自动管线；Rive 是交互运行时非视频生产，编辑器闭源；Lottie 只适合字幕条/信息卡动效。
12. Born Like This 管线同构参考：选题库→LLM 约 280 词文案+引用→TTS+词级时间戳→代码动画（Remotion/React+SVG 类）拼角色/复用场景/信息卡/逐词卡拉OK字幕→批量渲染，竖屏约 77 秒、日更 2.8 条。复刻要补五件：角色拼装资产库、场景资产库、逐词字幕、TTS 词级对齐、文案模板。现成件 SyedBahjat/claude-stickman-shorts 有「克隆任意视频格式」模式（量剪辑点/节奏/配色/字幕/响度）管线最像，差 Q 版资产；motion-muse 大头拼装最像角色但泰语向；stick-stage JSON 资产+本地 Kokoro 无 key。
13. Remotion 授权坑：个人和 3 人以下公司免费，3 人以上商用付费；团队 17 人量产要么买 license 要么走 HTML+SVG+Chromium 逐帧零授权引擎。Skill 本体 MIT 不覆盖 Remotion 本体。pure-code-animation 引擎思路对口但硬规格 30 秒横屏 900 帧、明确不烧字幕，不能直接套。
14. 量测变规则（WinkLore 教程五步）：先量对标号 35 条（镜头约 3/4 时间在动、平均镜头 <4 秒、几乎不硬切）把品味变数字→整条先变一张表（16 行精确到帧、每个 gag 绑在一个词上不绑时间，换配音只改一文件）→世界在代码里先规格后建造（部件/材质/光/至少 15 个会动的东西，先批准）→表演三拍+没人冻结（静止 ≤12 帧，呼吸/摇晃/眨眼）+世界连锁反应→笔记变编号规则+PASS/FAIL 检查器。
15. 检查器数字门槛（cartoon-shorts-kit zip 量测 31 条/813 机位）：镜头速度中位 0.065 fw/s、p90 ≥0.35、拉远占 16–24%、推镜落在 VO 点名物并 hold 0.5–3.5s、镜头缓动 ≥12 帧、提前词 6–12 帧落地；gag 时序 setup ≥1s/beat 6–12f/payoff 4–10f/reaction 18–36f；脸部切换 snap 在 key 前 2–3 帧不融化；手臂不跨身体 40% 宽；近白像素 >35% 打回；每秒抽一帧并排，连续两帧像则重做；换构图 ≥16 帧、每帧转角 ≤2°；前 25 秒至少每 2.5 秒一个可见新东西、每句一个静音可懂 gag。
16. 声音标准：VO -14 LUFS、音乐床 -31 LUFS 一条到底（或低人声约 30 loudness units）、音效每动作一个 -36..-40 LUFS 且绑事件不铺满、真实录音不用合成音效、不用 whoosh/riser；字幕 1–3 词一组 15–20 CPS（sen 包）或逐词卡拉OK（Born Like This），按格式选。
17. 双引擎/双模型流程：快速预览（半分辨率/无头 Chrome）确认→高质量终渲（2160×3840/CRF16/4 倍超采样）；一个模型建造、另一个新上下文审片发修改清单（最多两轮，不自己审自己）；四个批准停点：选题、脚本+配音、场景静帧、成片。闭环 QA：先静帧查轮廓/脸/手与道具接触，再视频+contact sheet 验镜头字幕，长渲染前单帧验证；确定性场景一切由 t/k 驱动、禁随机和墙钟。
18. 诚实成本：WinkLore 定稿脚本→成片约 20 小时墙钟（agent 通宵）、新增约 7,700 行代码、$200/月 Claude 计划一周 5–6 条、62 秒全高清 RTX 3060 Ti 渲染约 23 分钟；cartoon-shorts-kit zip 的 Blender Cycles 一条约 5 小时、sen 包 Blender 约 1 小时/9 秒，均与量产速度冲突。免费 Skill 不是一键生成器，角色常是上一代，整片生产层（镜头表/转场/节拍/字幕）可能只有 references 没有代码。
19. 已否路线勿再用：代码重绘/整图贴图移动缩放摇晃、自建分件人偶绑定（头朝向不对/身体分离/关节错）、姿势图切换+交叉淡化（透明手/白锯齿/白手套切坏）、说话原型位图拼贴（嘴穿帮/手透明）、扁平卡片人（用户要精致火柴人/真 3D，不要扁平化混搭）。根因：人家资产一开始就分层源文件+枢轴+嘴型齐全再绑骨骼，跳过资产根子用整图切图拼贴必然穿帮。
20. 安全评审法（zip 包）：只读检查不运行脚本；查二进制/混淆、索 key、联网点（Poly Haven CC0/freesound 需同意）、subprocess 用途、无 LICENSE 时只借方法论不搬代码商用。cartoon-shorts-kit 与 sen-yapardin 两包结论均为只借量测规则/词级对齐/检查器/双引擎 QA，不整包搬不换引擎。

## 来源

- ~/workspace/downloads/2d-puppet-animation-skill-research.md
- ~/workspace/downloads/ai-operated-animation-software.md
- ~/workspace/downloads/open-source-animation-software.md
- ~/workspace/downloads/born-like-this-how-to-make.md
- ~/workspace/downloads/cartoon-shorts-kit-zip-review.md
- ~/workspace/downloads/sen-yapardin-zip-review.md
- ~/workspace/downloads/yt-nIvLLNttFuY-tutorial-notes.md
- ~/workspace/downloads/yt-nIvLLNttFuY-comments-skill.md
