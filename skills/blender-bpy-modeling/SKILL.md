---
name: blender-bpy-modeling
description: Blender Agent建模：bpy脚本、BlenderMCP、Scenario插件、Patch云端Blender、Fable/Codex写代码建模、blender-skills、豆包工作、毛发Groom、AnyHair。Use when Blender建模、bpy脚本、代码搭场景、灰盒锁场、云端并行渲染、头发网格转毛发。
---

# Blender Agent建模（blender-agent）

## 基础（原Skill保留）
- 适用场景/道具/建筑群/程序化数量（85栋房屋99只飞鸟雪谷）、灰盒锁场；远景+雾讨巧，近景细节弱。不适用写实人物脸/头发/布料垂感，纯几何拼人只到人台，人物走图生3D或基模。
- 流程：写.py物体命名、材质diffuse_color、灯光相机齐全；无头跑`blender -b -P script.py -o out_ -f 1`验证MODEL_OK和渲染图；Mac中文版节点名中文，`nodes['Principled BSDF']`会KeyError，按type查找或用diffuse_color；Cycles无降噪关use_denoising。
- 案例高开叉露腿长裙：裙自定义网格留开叉缺口、腿往前露、大腿膝盖分段、丝巾波浪面、手包短靴，脚本~/workspace/downloads/blender-woman-model.py。EL4CTEO/blender-skills 28技能45工具支持5.2/5.3。

## 知识点
1. Scenario for Blender是官方扩展（scenario-labs/blender-plugin，GPL-3.0，Blender5.0+，自建仓库分发未上extensions.blender.org因外部账号付费条款），装后在N面板侧边栏非内置；官方标Experimental先读known limitations。
2. Scenario 9通道：Image/Video/3D（生成网格+Remesh/Retexture/UV/Rigging/Animate/拆部件）/Materials（PATINA无缝PBR贴材质槽）/Audio进序列/Render Image/Render Video（时间轴捕获+相机路径）/Blockout文字灰盒/Environment 360全景HDRI进World，另Studio工作流与Film JSON配方。
3. 自然语言改网格例：“Make the tower 30% shorter and 20% wider, rebuild it in weathered granite blocks, add an iron spiral staircase...copper-green dome”；388,852三角面船Remesh成low-poly。机制是视口截图/相机/灰模捕获/选中网格/时间轴帧作条件，不是理解场景语义。
4. Scenario成本：免费版每天50 credits无API权限用不了插件；Starter $15/月（年付$10）1500 credits/月、Pro $45（年付$30）5000、Max $75（年付$50）10000，月重置不结转；演示10秒Render Video标1462 CU≈Starter整月，只够一条视频，图片/灰盒锁场才划算。
5. Scenario本地MCP `scenario-blender`默认http://127.0.0.1:9876/mcp，一键接Claude Code/Codex/Cursor，任意Python执行单独opt-in默认关；本地MCP无凭据本机任何程序能连，勿暴露公网。3D生成定位道具硬表面不擅人物。
6. Patch Cloud Blender方向相反：真Blender5.2跑云端，本地装CLI`pch`（或npm i -g @patchgg/cli）/`pch login`，或MCP https://patch.gg/api/mcp；Agent跑bpy、看截图、检查点、fork、GPU渲染，人在patch.gg/blender暂停停止回滚下载。
7. Patch并行上限每org同时16会话其中最多1个带GPU，超限session_limit_reached；视频“64会话”与文档冲突。`pch blender session fork --count N`复制场景试16机位；规格small2核4GB/medium4核16GB/large8核32GB可加L40S，空闲5分钟暂停不收费，文件保留30天，批量脚本最多1000文件/参数组合。
8. Patch价格1 credit=$0.01按秒：small50 credits/小时($0.50)、medium100、large200、加L40S+200、L40S渲染250/小时($2.50)、合成视频50/小时；送500 starter credits($5)一次，之后500($5)–10000($100)买包，启动需够10分钟余额，渲染设--max-cost。45秒飞船约1美分只算算力不算Agent模型费；4台GPU是渲染分片非4个GPU会话。无窗口截图受限，会话网络只通GitHub/PyPI/extensions.blender.org/Patch，org文件50GiB。
9. Fable5.2路线：Claude Code选Fable5.2写bpy驱动本机Blender（无头或MCP），配参考图+子Agent分部件+critic对照参考图检查；布加迪一句提示+蓝图尺寸图/内外饰照片约2.5小时全车含内饰、车门可开合内饰灯可开关。没好参考图效果打折。
10. Fable成本：API $8/$40每百万token不在免费档；对比帧单场景$4.54/12分35秒16步（Opus5.5 $3.57/13分52秒37步），冰教堂$81.10 vs $45.97常贵一倍；布加迪级推断几十美元。演示短片单场景弱交互，“吞掉引擎/建模”是标题党，Blender仍执行端。
11. arjun988/blender-skills：MIT，95项v1.3.0（新增meshy-3d），610文件549个.md，.claude/skills下95目录+.cursor镜像，无技能脚本，执行靠BlenderMCP(ahujasid)+uv，.mcp.json配uvx blender-mcp localhost:9876；只有meshy-3d需MESHY_API_KEY付费，其余94不索key。BlenderMCP本地无鉴权任意Python勿暴露公网。
12. 95项别整包装：风格/游戏类型包占一半以上（恐怖8世界氛围10游戏类型13），整包稀释触发增上下文；按需挑animation（走路Contact/Down/Pass/Up四姿势24–32帧@30fps、Timing/Arcs/Overlap/Anticipation）、rigging（IK腿/FK脊柱）、cartoon/vector/hd-2d、camera/rendering/qa-review。无2D cut-out/口型库/Grease Pencil专项。
13. yuyu双模型实作：GPT经Codex写bpy后台建白模、Gemini4 Neon管渲染侧，不用MCP因太费额度、全程不开Blender界面，缺点慢；标题1.5小时不实，真实约一天动手几小时+渲染1小时以上。成本Codex Plus约$20/月+Google AI Pro $19.99/月或API（Neon $3/$15每百万token无免费档）；GPT-6.3 Astra后作者称单模型选6.3+参考图复刻即可。
14. 人物边界共识：代码搓人物垃圾/马赛克，只适合场景；人物用Tripo/混元3D生成再导入，场景代码搓。秋叶原白模与材质版几何对应招牌可读证明真3D，行人仍黑剪影低模。
15. 豆包工作路线三步宣称：电脑豆包切豆包工作→指令“帮我装Github上arjun988/blender-skills整合成一个总技能包”→选技能+建模要求发送连接Blender。坑：技能包只是Markdown不会建模，执行需本机Blender+BlenderMCP+uv+MCP配置（装uv/装插件/侧边栏Connect/重启Agent）或bpy无头；豆包不在官方支持列表，Blender非官方连接器；复杂裙装翅膀角色疑Meshy/Tripo生成导入，视频无豆包界面/提示词未证明一句话直出。装前备份.blend、查技能内容。
16. 朝忆Strand Solver无此产品：Tripo生成头模（脸兽耳耳饰）→GPT-6.2 Astra（Codex/API，$8/$40每百万token）现写发丝求解bpy脚本（guide+插值子发+clump+curl+垂坠）一次直出；发丝分束成立但偏轻绒毛缺重量垂坠、无甩头物理/背面/发根特写不可复现。发型须与定妆一致优先确定性转换。
17. AnyHair（baitouwuya/any-hair，Apache2.0免费，在线https://baitouwuya.github.io/any-hair/）：头发网格.glb/.fbx/.obj一键转Blender Hair Curves可雕刻物理，导出UE Groom/Maya XGen；最高500万三角面生成4层体积毛发自动UV代理头皮非破坏修改器，绑头模支持中分侧分发旋刘海鬓角辫子双马尾呆毛，N面板调Children/Density/Radius Scale/Clump/Flyaways。
18. AnyHair安装：网页版WebGPU零安装27案例XPBD甩头预览；Blender插件需5.3+预编译只有Windows x64，macOS/Linux检出v1.0.1跑`python3 build.py --with-cli`（Python3.11+）自编译；独立CLI anyhair批量转UE .abc/XGen/头皮.obj带--json；Hair Cards开发中隐藏，物理GPU XPBD World即将开源不在本仓。Tripo生成网格费用另算。

## 来源
- ~/workspace/downloads/aboli-blender-agent-analysis.md
- ~/workspace/downloads/aboli-cloud-blender-agents-analysis.md
- ~/workspace/downloads/aboli-fable52-analysis.md
- ~/workspace/downloads/arjun988-blender-skills-review.md
- ~/workspace/downloads/yuyu-blender-codex-neon-analysis.md
- ~/workspace/downloads/zhenbailu-doubao-tutorial-analysis.md
- ~/workspace/downloads/chaoyi-strand-solver-analysis.md
- ~/workspace/downloads/baitou-hair-project-record.md
