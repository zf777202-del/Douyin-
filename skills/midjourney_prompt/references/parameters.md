# 参数与参考路由｜2026-09-19 资料快照（2026-12-14 补 V9 更新）

**事实来源与设计偏好分开。**下表是有日期的兼容性资料，查证入口见文末。
`--s 250` 等项目设置来自创作时的沿用选择，不是官方推荐值，也不证明最佳效果。
原1.0中的V8.2仍可用，但若干配套功能说法已不准确。

## V9 更新（2026-12-14 补，依据官方公告的多家报道，下单/提交前以官方文档为准）

- V9 于 2026-12-09 发布，当天成为全用户默认，替代 V8.2；编辑（Edit）模型仍跑 V8.2。
- 4K 放大器替代旧 2K 放大器：SD×4、HD×2 到 4096px；原生 HD 出图仍是 2048px，不是原生直出 4K。
- 提示词长度上限约为旧版 4 倍；新增 Thinking 模式、实时预览、图内长文字。
- 个性化（--p）与 sref 官方称兼容，但已有用户报告风格漂移/sref 变味：V9 是全新基座，兼容≠效果一致，旧风格档案别直接搬，先跑对照。
- 价格档位未变，但单张成本上升：HD 图约 2 分钟 GPU（V8.2 约 1.3 分钟），4K 放大一次约 2.5 分钟。
- 下表 V8.2 兼容性条目保留作历史快照；V9 下各参数兼容性未逐项核实，遇报错或不确定时查官方 Version 页，不猜。

## 配置优先级

用户明确设置 → 当前项目已跑通设置 → 已核实最低配置。
默认新图不随意增加 --exp、--raw、--chaos、--weird、个性化或随机风格码。
用户要省额度时可考虑SD；用户已指定HD则保留。不要静默改变版本来迁就某参数。

当前古风项目（2026-12-14 起按 V9）：
```text
--ar 16:9 --v 9 --hd --s 250
```
新通用项目：从任务/界面沿用尺寸与模型；无必要不加更多参数。
不能联网时使用这份有日期的快照，明确它不是实时核验；遇未知版本不猜兼容性。
请求“最新”、发生报错或缓存明显过期时重新查官方，不必为每条普通创作检索。

## 兼容性快照

| 项目 | 本次核实结果 | 本包处理 |
|---|---|---|
| V9 | 2026-12-09 发布并成为默认，替代 V8.2（见上文 V9 更新） | 当前默认；参数兼容性未逐项核实 |
| V8.2 | 曾为官方默认，已被 V9 替代；Edit 模型仍跑 V8.2 | 历史快照，编辑流程仍相关 |
| `--ar` | 改画幅；V8.1/8.2 HD最大长宽比4:1 [MJ-VERSION] | 比例随任务，保留用户设置 |
| `--hd` / `--sd` | V8系列分辨率选项 [MJ-VERSION] | 不当成审美修复参数；二者不并用 |
| `--s` | 0–1000，默认100 [MJ-STYLIZE] | 250仅为当前项目起点 |
| `--raw` | 当前版本可用 [MJ-VERSION] | 一项控制选择，不强制开或关 |
| `--no` | 支持排除；多词可能被分别解读 [MJ-NO] | 少而相关，允许不加 |
| `--sref` / `--sw` | 风格参考可用；sw 0–1000，默认100 [MJ-SREF] | 只借整体风格时优先考虑 |
| `--edit` | V8.1/8.2可用，最多4张参考；可结合HD [MJ-EDIT] | 角色参考、修改成片与蒙版编辑的入口 |
| `--tile` | 基础V8.1/8.2支持 [MJ-VERSION] | 不是全系失效；Edit模式暂不兼容 [MJ-EDIT] |
| `--exp` | 版本表列为V7与V8支持 [MJ-VERSION] | 已不是“仅第三方确认”；仍不默认添加 |
| `--q` | V8版本栏不支持 [MJ-VERSION] | 不给V8 Prompt追加 |
| `--draft` | 版本表V8栏不支持；参数总表指向V7 [MJ-VERSION/MJ-PARAMS] | 不把SD与Draft混称 |
| `--turbo` | 版本表V8栏不支持 [MJ-VERSION] | 不自动添加 |
| `--oref` / `--cref` | 新V8工作流由Edit取代旧参考方式 [MJ-EDIT/MJ-VERSION] | 不混写旧角色参数，也不承诺静默回退V7 |
| `::` 普通多提示 | V8版本栏不支持 [MJ-VERSION] | 正文不使用；不能由此误判所有参考权重语法 |
| `--iw` | Image Prompt可用；该页数值表明确列8.1、7、Niji7，未单列8.2 [MJ-IMAGE] | 不将1.0的0–2当8.2定论；8.2范围待按账号/新版文档核对 |
| `--sv` | 风格页主要给V6/V7的细分版本 [MJ-SREF] | 不编造V8兼容性；需要时专项查证 |
| `--repeat` / `--stop` | 本次未完成V8专项核验 | 未核实不等于失效；本包不默认用 |

有些官方子页更新不同步，例如风格页仍出现与版本表不一致的Draft提及。
优先采用当前具体版本的兼容表，必要时标记待核验，不伪造一致结论。

## 参考方式别用错

- **风格**：Style Reference。网页端放入Style Reference区；Discord在尾部用真实图像URL。
  官方说明它针对颜色、媒介、纹理等整体气质；不提供身份锁定保证 [MJ-SREF]。
- **内容/布局**：Image Prompt。网页对应图像区或Discord正文前的真实URL。
  它会影响内容、构图与颜色，不是只借风格 [MJ-IMAGE]。
- **改成片/人物参考**：Edit。网页Attach to prompt / Quick Edit / Open Editor；Discord尾部
  `--edit`加真实URL。修改提示可写保留项与改动项，局部改动可用蒙版 [MJ-EDIT]。

没有真实参考地址时，不把下面的教学占位符放进用户的正式Prompt：
```text
# 仅语法示意，不能原样提交
[FINAL SCENE] --sref [REAL IMAGE URL] --sw 100
[EDIT INSTRUCTION] --edit [REAL IMAGE URL] --ar 16:9
```
实际交付以用户渠道为准；不要声称第三方中转站“按官方API一定透传”。

## 调参不要掩盖选题问题

先查任务/参考方式/文字冲突，再考虑参数。
`s`降低可能更贴文字、提高可能让模型更多发挥；哪种更美须看本次结果 [MJ-STYLIZE]。
SD/HD、seed、风格、个性化等应记录为测试条件；同seed也不保证像素相同或身份不变。
不得把未执行的参数检查写成生成质量验证。

## 技术查证入口

- **MJ-VERSION** — Midjourney, Version：当前模型与功能兼容表。
  https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version
- **MJ-PARAMS** — Midjourney, Parameter List：参数位置、列表与功能入口。
  https://docs.midjourney.com/hc/en-us/articles/32859204029709-Parameter-List
- **MJ-PROMPT** — Midjourney, Prompt Basics：简洁、具体、描述想要的画面。
  https://docs.midjourney.com/hc/en-us/articles/32023408776205-Prompt-Basics
- **MJ-SREF** — Midjourney, Style Reference：风格参考、权重与使用方式。
  https://docs.midjourney.com/hc/en-us/articles/32180011136653-Style-Reference
- **MJ-IMAGE** — Midjourney, Image Prompts：内容/构图/颜色参考与图像权重说明。
  https://docs.midjourney.com/hc/en-us/articles/32040250122381-Image-Prompts
- **MJ-EDIT** — Midjourney, Edit Model：V8编辑、参考图、局部编辑与限制。
  https://docs.midjourney.com/hc/en-us/articles/48495453462797-Edit-Model
- **MJ-NO** — Midjourney, No：负向用法及多词的独立解读风险。
  https://docs.midjourney.com/hc/en-us/articles/32173351982093-No
- **MJ-STYLIZE** — Midjourney, Stylize：作用、范围和默认值。
  https://docs.midjourney.com/hc/en-us/articles/32196176868109-Stylize
- **HOST-SKILLS** — Claude Code, Extend Claude with skills：SKILL.md结构、项目和个人目录。
  https://code.claude.com/docs/en/skills

这些URL是查证入口，不是联网工具；没有网络能力时不能声称已实时读取。
