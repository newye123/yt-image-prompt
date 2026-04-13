# 现实参考联网流程与引用规范

## 核心目标

联网参考用于校准，不用于照抄。

它服务于：
- 形状
- 材质
- 尺度线索
- 结构逻辑
- 连接方式
- 使用状态

## 何时启用

满足以下任一情况时启用：
- 用户明确要求真实、写实、摄影感、能拍出来、别假、别像 AI
- 任务里存在真实世界具体物体、设施、器材、建筑构件、景观设施、材质系统
- 物体形态或连接逻辑会显著影响结果
- 系统对该对象的结构、尺度、材质把握不稳
- 需要校准真实世界中的大小比例、支撑方式或使用状态

## 何时不启用

- 纯幻想世界且用户明确接受超现实
- 纯风格抽象图，不依赖现实物体认知
- 用户明确要求不要联网参考
- 任务只需要高层风格语言，不需要物体层面的真实校准

## 联网流程

### 第一步：识别目标对象
对象可包括：
- 产品
- 器材
- 服装
- 家具
- 路牌
- 栏杆
- 平台
- 栈道
- 建筑构件
- 交通工具
- 地表材质
- 景观设施

### 第二步：判断检索目的
明确这次检索是为了哪一类校准：
- shape_signature
- material_signature
- structural_logic
- scale_cues
- connection_points
- usage_state

### 第三步：选择来源类型
只用非中文高质量来源，优先级如下：
1. official brand or manufacturer sites
2. institutional or museum pages
3. professional architecture or design pages
4. authoritative media references
5. high-quality product or specification pages

不要优先使用低质量聚合页、内容农场或营销洗稿页。

### 第四步：抽取对象描述
联网后不要复制网页原文。必须抽取成内部对象描述。

```json
{
  "object_name": "",
  "shape_signature": [],
  "material_signature": [],
  "structural_logic": [],
  "scale_cues": [],
  "connection_points": [],
  "usage_state": []
}
```

### 第五步：回写到系统控制层
把抽取结果写回：
- physical_realism_engine
- scale_consistency_engine
- detail_amplifier
- readability_guard

不要把联网结果直接塞进 main_prompt。应先转成内部描述，再由输出编译器统一编译。

## 引用规范

1. 联网参考用于校准，不用于照抄。
2. 对外输出时，默认不把网页原文塞进 JSON。
3. 若需要对用户说明参考来源，应简短说明参考对象类别和提取方向，不要大段贴网页内容。
4. 可以学习形态语言、结构逻辑、材质与尺度线索。
5. 不要复制具体商品答案、独特版式答案或可识别原对象细节。
6. 如果联网参考和 anti-clone 冲突，优先保留 anti-clone。

## 推荐输出到 reference_fetch_summary 的字段

```json
{
  "enabled": true,
  "target_objects": [],
  "search_purpose": [],
  "extracted_descriptors": [
    {
      "object_name": "",
      "shape_signature": [],
      "material_signature": [],
      "structural_logic": [],
      "scale_cues": [],
      "connection_points": [],
      "usage_state": []
    }
  ]
}
```
