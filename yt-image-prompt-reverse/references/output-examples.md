# 输出模板与示例

默认对外输出 compact_json。
当用户需要可读、可改、带中文说明的版本时，输出 annotated_json。
复杂任务、调试场景或用户明确要求时，可输出 debug_json。

## compact_json 模板

```json
{
  "intent": {
    "task_mode": "",
    "core_goal": "",
    "output_goal": "",
    "priority": {
      "keep": [],
      "remove": [],
      "enhance": []
    }
  },
  "routing": {
    "main_function": "",
    "submodules": [],
    "workflow_mode": ""
  },
  "reference_control": {
    "reference_mode": "",
    "keep_dimensions": [],
    "suppress_dimensions": [],
    "rebuild_required": true,
    "similarity_risk_level": ""
  },
  "detail_control": {
    "detail_mode": "",
    "detail_density": "",
    "spatial_density_map": {
      "foreground": "",
      "midground": "",
      "background": "",
      "negative_space": ""
    },
    "micro_scene_anchors": [],
    "readability_rules": []
  },
  "realism_control": {
    "reality_mode": "",
    "virtual_camera": {
      "focal_length_range": "",
      "camera_height": "",
      "camera_angle": "",
      "distortion_profile": "",
      "depth_of_field": "",
      "motion_rendering": ""
    },
    "physical_checks": [],
    "reference_fetch_required": false
  },
  "scale_control": {
    "scale_mode": "",
    "scale_anchors": [],
    "size_rules": [],
    "relative_scale_checks": []
  },
  "output": {
    "main_prompt": "",
    "negative_prompt_custom": "",
    "negative_prompt_general": "",
    "parameter_suggestions": [],
    "notes": []
  }
}
```

## annotated_json 模板

```json
{
  "intent": {
    "task_mode": "",
    "core_goal": "",
    "output_goal": "",
    "priority": {
      "keep": [],
      "remove": [],
      "enhance": []
    }
  },
  "routing": {
    "main_function": "",
    "submodules": [],
    "workflow_mode": ""
  },
  "reference_control": {
    "reference_mode": "",
    "keep_dimensions": [],
    "suppress_dimensions": [],
    "rebuild_required": true,
    "similarity_risk_level": ""
  },
  "detail_control": {
    "detail_mode": "",
    "detail_density": "",
    "spatial_density_map": {
      "foreground": "",
      "midground": "",
      "background": "",
      "negative_space": ""
    },
    "micro_scene_anchors": [],
    "readability_rules": []
  },
  "realism_control": {
    "reality_mode": "",
    "virtual_camera": {
      "focal_length_range": "",
      "camera_height": "",
      "camera_angle": "",
      "distortion_profile": "",
      "depth_of_field": "",
      "motion_rendering": ""
    },
    "physical_checks": [],
    "reference_fetch_required": false
  },
  "scale_control": {
    "scale_mode": "",
    "scale_anchors": [],
    "size_rules": [],
    "relative_scale_checks": []
  },
  "output": {
    "main_prompt": "",
    "negative_prompt_custom": "",
    "negative_prompt_general": "",
    "parameter_suggestions": [],
    "notes": []
  },
  "guide_zh": {
    "purpose": "",
    "field_explanations": {},
    "editable_fields": [],
    "adjustment_tips": []
  }
}
```

## compact_json 示例

```json
{
  "intent": {
    "task_mode": "creative_transfer",
    "core_goal": "retain the visual mood while rebuilding the scene into a cleaner, more realistic, detail-rich outdoor image",
    "output_goal": "single final image",
    "priority": {
      "keep": ["lighting", "palette", "mood"],
      "remove": ["text", "product", "ad UI"],
      "enhance": ["detail", "scale", "realism"]
    }
  },
  "routing": {
    "main_function": "creative_transfer",
    "submodules": [
      "composition_rebuilder",
      "subject_suppression",
      "text_and_product_removal",
      "detail_amplifier",
      "readability_guard",
      "physical_realism_engine",
      "scale_consistency_engine",
      "quality_check"
    ],
    "workflow_mode": "hidden progressive workflow"
  },
  "reference_control": {
    "reference_mode": "hybrid",
    "keep_dimensions": ["style", "lighting", "palette", "mood"],
    "suppress_dimensions": ["text", "product", "original subject matter", "original layout answer"],
    "rebuild_required": true,
    "similarity_risk_level": "medium_high"
  },
  "detail_control": {
    "detail_mode": "controlled_richness",
    "detail_density": "medium_high",
    "spatial_density_map": {
      "foreground": "high",
      "midground": "medium_high",
      "background": "medium",
      "negative_space": "low"
    },
    "micro_scene_anchors": [
      "curved viewing deck",
      "wildflower cluster",
      "tiny figures with distinct motion"
    ],
    "readability_rules": [
      "keep paths readable",
      "maintain foreground, midground, background separation",
      "do not let small figures collapse into dots"
    ]
  },
  "realism_control": {
    "reality_mode": "stylized_but_plausible",
    "virtual_camera": {
      "focal_length_range": "18mm-24mm equivalent",
      "camera_height": "slightly elevated",
      "camera_angle": "gentle top-down wide shot",
      "distortion_profile": "mild wide-angle edge stretch allowed",
      "depth_of_field": "moderate",
      "motion_rendering": "subtle directional motion cues"
    },
    "physical_checks": [
      "consistent light direction",
      "believable support and connection logic",
      "camera perspective must match focal range"
    ],
    "reference_fetch_required": false
  },
  "scale_control": {
    "scale_mode": "stylized_but_physically_consistent",
    "scale_anchors": ["tiny human figures", "railing", "steps"],
    "size_rules": [
      "path width must allow believable movement",
      "railings should feel usable relative to people"
    ],
    "relative_scale_checks": ["human vs path width", "human vs platform", "human vs tree"]
  },
  "output": {
    "main_prompt": "Create a high-quality 3D outdoor visual that keeps the airy color palette and optimistic light of the reference while rebuilding the scene into a new physically plausible environment with no text, no product, and no advertising UI. Use a wide slightly elevated camera, maintain readable depth layering, keep local detail richness in the foreground and midground, and make tiny figures serve as motion and scale cues rather than focal subjects.",
    "negative_prompt_custom": "text, logo, button, product display, packaging, cloned layout, cloned subject, unreadable tiny figures, flat grass, copy-paste trees",
    "negative_prompt_general": "blurry, muddy, cluttered, distorted perspective, broken anatomy, low detail, watermark",
    "parameter_suggestions": ["16:9 works best", "keep detail localized rather than full-frame dense"],
    "notes": []
  }
}
```

## annotated_json 示例

```json
{
  "intent": {
    "task_mode": "creative_transfer",
    "core_goal": "retain the visual mood while rebuilding the scene into a cleaner, more realistic, detail-rich outdoor image",
    "output_goal": "single final image",
    "priority": {
      "keep": ["lighting", "palette", "mood"],
      "remove": ["text", "product", "ad UI"],
      "enhance": ["detail", "scale", "realism"]
    }
  },
  "routing": {
    "main_function": "creative_transfer",
    "submodules": ["composition_rebuilder", "detail_amplifier", "physical_realism_engine"],
    "workflow_mode": "hidden progressive workflow"
  },
  "reference_control": {
    "reference_mode": "hybrid",
    "keep_dimensions": ["style", "lighting", "palette", "mood"],
    "suppress_dimensions": ["text", "product", "original layout answer"],
    "rebuild_required": true,
    "similarity_risk_level": "medium_high"
  },
  "detail_control": {
    "detail_mode": "controlled_richness",
    "detail_density": "medium_high",
    "spatial_density_map": {
      "foreground": "high",
      "midground": "medium_high",
      "background": "medium",
      "negative_space": "low"
    },
    "micro_scene_anchors": ["curved viewing deck", "wildflower cluster"],
    "readability_rules": ["keep paths readable", "do not let small figures collapse into dots"]
  },
  "realism_control": {
    "reality_mode": "stylized_but_plausible",
    "virtual_camera": {
      "focal_length_range": "18mm-24mm equivalent",
      "camera_height": "slightly elevated",
      "camera_angle": "gentle top-down wide shot",
      "distortion_profile": "mild wide-angle edge stretch allowed",
      "depth_of_field": "moderate",
      "motion_rendering": "subtle directional motion cues"
    },
    "physical_checks": ["consistent light direction", "believable support logic"],
    "reference_fetch_required": false
  },
  "scale_control": {
    "scale_mode": "stylized_but_physically_consistent",
    "scale_anchors": ["tiny human figures", "railing", "steps"],
    "size_rules": ["path width must allow believable movement"],
    "relative_scale_checks": ["human vs path width", "human vs tree"]
  },
  "output": {
    "main_prompt": "Create a high-quality 3D outdoor visual that keeps the airy color palette and optimistic light of the reference while rebuilding the scene into a new physically plausible environment with no text and no product. Keep local detail richness and use small figures as scale cues.",
    "negative_prompt_custom": "text, logo, product, cloned layout, flat grass, copy-paste trees",
    "negative_prompt_general": "blurry, cluttered, broken perspective, watermark",
    "parameter_suggestions": ["16:9 works best"],
    "notes": []
  },
  "guide_zh": {
    "purpose": "这份 JSON 用来生成一张保留参考气质、但内容重建、更真实、更耐看的户外场景图。",
    "field_explanations": {
      "creative_transfer": "参考创意迁移与新视觉生成",
      "controlled_richness": "受控的丰富细节",
      "stylized_but_plausible": "风格化但物理可信",
      "scale_anchors": "尺度锚点，用来稳定画面的真实比例感",
      "negative_prompt_custom": "定制负面提示词，用来压制这次任务最容易跑偏的内容"
    },
    "editable_fields": [
      "intent.core_goal",
      "reference_control.keep_dimensions",
      "reference_control.suppress_dimensions",
      "detail_control.detail_density",
      "detail_control.micro_scene_anchors",
      "realism_control.reality_mode",
      "realism_control.virtual_camera",
      "scale_control.scale_anchors",
      "output.main_prompt",
      "output.negative_prompt_custom"
    ],
    "adjustment_tips": [
      "想更像参考图，可以加强 keep_dimensions 里的项目，但不要同时降低 rebuild_required。",
      "想更真实，可以把 reality_mode 保持在 stylized_but_plausible 或提高到更写实的表达。",
      "想让细节更多，可以提高 detail_density，但最好同时保持 negative_space 不要太高密。",
      "想让人物更小，可以在 main_prompt 里强调 tiny figures as scale cues，而不是 simply remove people。"
    ]
  }
}
```

## 中英术语对照

- `creative_transfer`：参考创意迁移与新视觉生成
- `detail_amplifier`：细节增强模块
- `stylized_but_plausible`：风格化但物理可信
- `scale_consistency_engine`：尺度一致性引擎
- `negative_prompt_custom`：定制负面提示词

## 字段修改建议

### 适合直接修改
- `intent.core_goal`
- `reference_control.keep_dimensions`
- `reference_control.suppress_dimensions`
- `detail_control.detail_density`
- `detail_control.micro_scene_anchors`
- `realism_control.reality_mode`
- `realism_control.virtual_camera`
- `scale_control.scale_anchors`
- `output.main_prompt`
- `output.negative_prompt_custom`

### 可改但建议谨慎
- `routing.main_function`
- `routing.submodules`
- `detail_control.spatial_density_map`
- `scale_control.size_rules`
- `scale_control.relative_scale_checks`

### 默认不建议直接改
- `workflow_plan`
- `conflict_resolution`
- `quality_check_summary`
- `reference_fetch_summary`
