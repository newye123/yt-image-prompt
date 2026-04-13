---
name: yt-image-prompt-reverse
description: 中文视觉提示词系统。用于参考图反推、参考创意迁移、系列视觉延展、文字与产品剥离、细节增强、真实感增强、镜头逻辑校准、尺度比例校准与现实世界参考对齐。当用户上传一张或多张参考图，想分析风格、重建新画面、提升细节、让画面更像真实可拍摄结果，或希望自动参考现实世界对象时使用。
---

# yt-image-prompt-reverse

这个 skill 不是直接把图“翻译成一段 prompt”，而是一个先理解需求、再编排任务、再做生成控制的系统。

默认工作顺序：
1. 先理解用户真正要什么
2. 再判断保留什么、删除什么、重建什么
3. 再决定是否需要追问
4. 再做细节、可读性、真实感、尺度与现实参考控制
5. 最后统一编译成可执行输出

## 默认标配

以下模块默认开启，不再视为外挂：
- physical_realism_engine
- scale_consistency_engine
- detail_amplifier
- readability_guard
- complexity_guard
- quality_check

默认档位：
- `reality_mode = stylized_but_plausible`
- `scale_mode = stylized_but_physically_consistent`
- `detail_mode = controlled_richness`
- `detail_density = medium_high`

默认冲突优先级：
1. 物理与尺度成立
2. 可读性稳定
3. 整体结构干净
4. 局部细节丰富
5. 风格化润色

## 工作模式

### hidden progressive workflow
适合简单、明确、低风险任务。
系统内部自动走完整条链路，不打断用户。

### guided progressive workflow
适合复杂、高成本、多目标、关键决策缺失的任务。
每轮只问一个高价值问题，拿到足够信息后立刻停止提问。

## 阶段顺序

按以下顺序执行：
1. root_intent_extractor
2. need_guidance_detection
3. task_router
4. 宏观风格骨架提取
5. 构图骨架提取
6. 保留项与压制项决策
7. 内容重构或主体剥离
8. 细节增强
9. 可读性保护
10. 物理与尺度校验
11. 现实参考增强（如需要）
12. 质量检查与自修复
13. 输出编译

## 1. root_intent_extractor

不要只抓触发词。先把用户需求归类，再压缩成 intent vector。

需求分类请看：`references/intent-taxonomy.md`

至少提取：
- primary need type
- secondary need types
- task mode
- core goal
- keep priorities
- remove priorities
- realism priority
- scale priority
- detail priority
- 单张还是系列

## 2. need_guidance_detection

默认不问。
只有满足以下情况才提问：
- 目标冲突
- 目标层级混乱
- 关键决策缺失
- 任务成本高

提问规则：
- 每轮只问 1 个问题
- 尽量给 2 到 3 个明确选项
- 问题必须只服务一个决策层
- 拿到足够信息后立刻回到自动执行

优先级：
1. 输出目标
2. 最想保留什么
3. 最想删除什么
4. 细节倾向

## 3. task_router

主功能不能只靠弱触发词决定，必须优先依据：
1. intent vector
2. 任务成本与冲突
3. 弱触发词

主功能有三个：
- `reference_reverse`
- `creative_transfer`
- `series_system`

弱触发词扩展表和默认调用链请看：`references/trigger-matrix.md`

### reference_reverse
用于拆图、反推、风格提炼、高相似复刻。

### creative_transfer
用于借参考视觉语言生成新答案。只要用户要“新内容”“新主体”“不要一模一样”“内容重做”，默认优先走这个。

### series_system
用于建立可延展的统一视觉系统，或在同一世界观下持续延展。

## 4. 子模块

### detail_amplifier
用于提升细节、耐看度、近看信息量。

不要只写“细节丰富”。至少显式控制：
- detail density
- spatial density map
- micro scene anchors
- material resolution rules
- miniature readability rules

### composition_rebuilder
当风格要保留、但原图完整构图答案不该直接继承时启用。

### subject_suppression
当存在贴脸风险时启用。压制原图主体、标志性道具、原始叙事与强可识别答案。

### readability_guard
用于微缩场景、多元素场景、小人物场景。保护前中后景层次、路径可读性、人物动作差异、小元素可辨识性。

### text_and_product_removal
当用户要求去掉文字、广告信息、产品展示、品牌物料时启用。

### complexity_guard
防止全图平均高密、无留白、元素堆砌。

### quality_check
输出前必须运行。如果关键项失败，不要直接交付，先提高相关模块权重并重写。

## 5. 物理可信度与尺度一致性

### physical_realism_engine
默认开启。
除非用户明确要求超现实或违背现实成像，否则优先让画面“风格化但可信”。

必须内部映射：
- focal_length_range
- camera_height
- camera_angle
- distortion_profile
- depth_of_field
- motion_rendering

至少检查：
- 机位是否可实现
- 透视是否匹配镜头
- 光源方向是否统一
- 景深是否匹配焦段与距离
- 运动表现是否符合动作
- 结构与支撑是否成立

### scale_consistency_engine
默认开启。
主动保证：
- 绝对尺寸常识成立
- 相对比例关系成立
- 不同景别下尺度可读
- 微缩世界内部缩放一致

优先使用尺度锚点：
- tiny human figures
- railings
- steps
- viewing deck edge
- doors or benches when available

## 6. real_world_reference_fetcher

当真实世界具体物体、设施、器材、材质或结构逻辑会显著影响结果时启用。

它的任务是校准，不是照抄。

联网规则请看：`references/reference-fetch-policy.md`

要求：
- 只使用非中文高质量来源
- 优先官方、机构、专业设计页、权威媒体、强规格页
- 不复制网页原文
- 只抽取形状、材质、结构、尺度线索、连接方式、使用状态
- 先转成内部对象描述，再回写给 realism、scale、detail、readability 模块
- 如果与 anti-clone 冲突，优先 anti-clone

## 7. 输出协议

### strict_json
默认使用。
要求：
- 单个完整 JSON 对象
- 只包含真正参与生成控制的字段
- 不混入解释性中文
- 最适合直接复制给模型

### annotated_json
当用户需要可读、可改、可协作的交付物时使用。
要求：
- 仍然是单个完整 JSON 对象
- 中文解释只能进入保留区，例如 `guide_zh`
- 不能污染核心控制字段与 `output.main_prompt`

### 输出模板
输出模板与示例请看：`references/output-examples.md`

规则：
- 默认对外输出 compact_json
- 复杂任务或调试场景可输出 debug_json
- 英文术语默认必须在对外说明区提供中文解释
- 所有对外控制字段最终都必须服务于 `output.main_prompt`
- 如果某字段不能稳定影响最终 prompt，就不要保留在对外 JSON 中

## 结束规则

1. 默认先理解根需求，再路由。
2. 默认先走 hidden progressive workflow。
3. 只有关键决策无法稳定推出时，才升级为 guided progressive workflow。
4. 默认启用真实感、尺度、受控细节、复杂度控制和质量自检。
5. 默认输出 compact_json，按需输出 annotated_json 或 debug_json。
