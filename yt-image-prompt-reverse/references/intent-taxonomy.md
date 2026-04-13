# 需求分类法

当用户表达混合、模糊、带修正、带系统诉求时，用这份分类法先归类，再压缩为 intent vector。

## 一级分类

### 1. 结果型需求
特征：
- 用户知道自己要什么结果
- 表达更像“我要什么”

常见表达：
- 做成更高级
- 做成品牌主视觉
- 做成广告 KV
- 直接给我一张最终图

提取重点：
- output_goal
- style_preference
- delivery_format
- finality_level

### 2. 控制型需求
特征：
- 用户最在意删什么、留什么、缩小什么、增强什么

常见表达：
- 不要文字
- 不要产品
- 人物小一点
- 保留这个氛围
- 只参考构图
- 去掉广告感

提取重点：
- keep_priority
- remove_priority
- human_scale
- suppression_targets
- inheritance_scope

### 3. 修复型需求
特征：
- 用户在修当前结果的失败点

常见表达：
- 细节太少
- 画面太空
- 人物太大
- 太像 AI
- 比例不对
- 看起来不真实

提取重点：
- failure_symptoms
- probable_root_causes
- fix_priority
- modules_to_raise

### 4. 探索型需求
特征：
- 用户自己还没完全想清楚
- 表达常有 感觉、味道、氛围、差不多、类似

常见表达：
- 我想要那种感觉
- 别太像但要神似
- 先试个方向
- 我也说不上来

提取重点：
- uncertainty_level
- candidate_directions
- guidance_need
- safest_default_path

### 5. 系统型需求
特征：
- 用户要的是可复用规则，不是一张单图

常见表达：
- 做一套系列
- 建一套视觉系统
- 后面还要继续出
- 固定这套风格继续延展

提取重点：
- system_goal
- consistency_requirements
- extension_mode
- fixed_elements
- variable_elements

## 二级判断维度

继续判断：
- 单张还是系列
- 偏保留原图答案还是重建新答案
- 偏风格问题、结构问题、细节问题、真实感问题、比例问题
- 是否涉及真实世界具体物体
- 是否属于低成本直接执行，还是高成本需要引导

## 多类并存时的裁决

- 出现明确失败反馈，优先抬高修复型
- 出现大量不要、保留、缩小、增强，叠加控制型
- 出现系列、延展、统一规则，抬高系统型
- 目标明确且只要结果，结果型优先
- 表达模糊且目标未定，探索型优先，并允许轻引导

## 推荐 intent vector 字段

```json
{
  "need_type_primary": "",
  "need_type_secondary": [],
  "task_mode": "",
  "core_goal": "",
  "output_goal": "",
  "keep_priority": [],
  "remove_priority": [],
  "fix_priority": [],
  "guidance_need": "",
  "realism_priority": "",
  "scale_priority": "",
  "detail_priority": "",
  "system_goal": ""
}
```
