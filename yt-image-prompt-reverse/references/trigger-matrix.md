# 弱触发词与调用矩阵

## 总规则

触发词只作为弱信号，真正判定优先级是：
1. intent vector
2. 任务成本与冲突
3. 弱触发词

## 主功能弱触发词

### reference_reverse
- 反推
- 拆图
- 复刻
- 还原
- 高复刻
- 高相似
- 接近原图
- 原样出
- 这张图怎么做出来的
- 给我这张图的 prompt
- 提炼这张图风格
- 我想复现这张图
- 帮我做个同款感觉

### creative_transfer
- 参考这个风格做一张新的
- 借这个感觉做
- 按这个调性生成
- 换成我的内容
- 不要一模一样
- 重做内容
- 做新主视觉
- 做海报
- 做 KV
- 做 banner
- 用这个风格包装我的内容
- 保留这个味道换内容
- 借鉴这个但别太像
- 只借风格
- 用图一风格做图二
- 用这个页面语言做新页面

### series_system
- 做一套系列
- 统一风格继续出
- 延展下一张
- 建一套视觉系统
- 同一个世界观
- 系列海报
- 持续生成不同主题
- 出几张统一风格的
- 后面还要继续出
- 做城市系列
- 做节日系列

## 子模块弱触发词

### detail_amplifier
- 细节丰富
- 耐看
- 放大也有东西
- 别空
- 别糊
- 细节太少
- 内容太单薄
- 画面太空
- 再丰富一点
- 更有信息量
- 近看要有内容
- 经得起放大
- 再精致一点

### composition_rebuilder
- 不要原来的构图
- 构图重做
- 换个排布
- 重新布局
- 重组画面
- 别照搬版式
- 不要原图答案
- 改一下动线
- 画面结构重做

### subject_suppression
- 不要原图主体
- 别带出原来的东西
- 不要原图内容
- 换主体
- 改主角
- 去掉标志性元素
- 不要一眼看出来
- 别太像原图
- 不要洗稿感
- 只借视觉语言

### readability_guard
- 更清楚一点
- 更可读一点
- 别乱
- 别糊成一团
- 动线要清楚
- 层次清晰
- 前中后景分开
- 小元素也要看得明白
- 不要挤
- 远看近看都能读

### text_and_product_removal
- 不要文字
- 去掉文案
- 不要产品
- 不要品牌物料
- 不要广告信息
- 去掉标题
- 去掉按钮
- 去掉 UI
- 不要 promo 感
- 不要 logo
- 纯场景就行
- 只留环境

### complexity_guard
- 别太满
- 别太挤
- 保持留白
- 干净一点
- 克制一点
- 不要堆太多
- 简洁但别空
- 要呼吸感
- 别满屏都是东西

### quality_check
- 帮我检查下
- 看看有没有问题
- 别翻车
- 先校验一下
- 稳一点
- 确认一下逻辑
- 看看成不成立
- 先过一遍质量

### physical_realism_engine
- 真实
- 写实
- 摄影感
- 别假
- 别像 AI
- 能拍出来
- 物理成立
- 镜头真实
- 像真实拍摄
- 像真的照片
- 光影要真实
- 空间要真实
- 要可信
- 摄影逻辑要对

### scale_consistency_engine
- 比例对
- 尺度真实
- 大小关系
- 人物太大
- 空间可信
- 物体尺寸要真实
- 比例别乱
- 尺寸要对
- 大小要合理
- 路径宽度要对
- 平台尺寸要对
- 人和树的关系要对

### real_world_reference_fetcher
- 找参考
- 联网查一下
- 看看真实物品长什么样
- 找类似的真实参考
- 按真实世界里的来
- 查一下这类东西
- 参考真实产品
- 参考真实设施
- 参考真实建筑构件
- 参考真实材质
- 用真实案例校准

## 默认调用链

### reference_reverse
默认：
- readability_guard
- quality_check

追加条件：
- 更真实 → physical_realism_engine
- 强调尺度比例 → scale_consistency_engine
- 细节不足 → detail_amplifier
- 去文字或去产品 → text_and_product_removal

### creative_transfer
默认：
- composition_rebuilder
- subject_suppression
- readability_guard
- quality_check

追加条件：
- 不要文字或不要产品 → text_and_product_removal
- 细节更丰富 → detail_amplifier
- 真实、摄影感、能拍出来 → physical_realism_engine
- 比例、人物大小、真实尺度 → scale_consistency_engine
- 真实物体、设施、材质把握不稳 → real_world_reference_fetcher

### series_system
默认：
- composition_rebuilder
- readability_guard
- complexity_guard
- quality_check

追加条件：
- 强调统一细节语言 → detail_amplifier
- 系列也要真实摄影感 → physical_realism_engine
- 不同主题下尺度一致 → scale_consistency_engine
- 系列内反复出现真实设施或物品 → real_world_reference_fetcher

## 固定冲突裁决

- 风格继承不应压过结构重建
- 细节丰富不应压过可读性
- 微缩感不应压过真实尺度关系
- 画面高级感不应压过成像逻辑
- 自修复只能修正失败项，不能推翻用户明确指定的输出目标、保留项、删除项和格式要求
