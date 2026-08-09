# JC Color v0.1

JC Color v0.1 is a reusable image-generation skill for a clear, poetic hand-drawn visual language. It preserves observed silhouettes and natural growth structures while using translucent colored-pencil color, cool luminous whites, shaped negative space, rhythmic density, and selective detail.

JC Color v0.1 是一套可复用的图像生成 Skill。它保留真实物体的轮廓和自然生长结构，同时使用清透的彩铅色彩、冷调亮白、经过设计的留白、疏密节奏与选择性细节，形成轻盈而富有诗意的手绘画面。

## What is included / 包含内容

- `.codex-plugin/plugin.json` — plugin manifest
- `skills/jc-color-v0-1/SKILL.md` — core generation workflow
- `skills/jc-color-v0-1/references/style-system.md` — detailed color, stroke, composition, and negative-space system
- `skills/jc-color-v0-1/agents/openai.yaml` — skill interface metadata
- `assets/icon.svg` — plugin icon

The original private reference images are not included in this public repository.

公开仓库不包含创作过程中使用的私人参考图片。

## Install / 安装

Download this repository as a ZIP, then install or import it through a ChatGPT/Codex interface that supports custom skills or plugins. If your environment supports folder-based skills, use the `skills/jc-color-v0-1` folder.

下载仓库 ZIP，然后在支持自定义 Skills 或 Plugins 的 ChatGPT/Codex 界面中安装或导入。如果你的环境支持文件夹式 Skill，请使用 `skills/jc-color-v0-1` 文件夹。

## Use / 调用

After installation, request the skill by name:

```text
Use @jc-color-v0-1 to create two people walking through a luminous reed field.
```

安装后，可按名称调用：

```text
用 @jc-color-v0-1 画两个人走在清透、有风感的芦苇地里。
```

The skill produces the final raster image by default rather than only returning a prompt.

此 Skill 默认生成最终位图，而不只输出提示词。

## Notes / 说明

- This repository is the public, manually installable distribution of the skill.
- Publishing here does not automatically list it in the universal ChatGPT Plugin Directory.
- No license has been granted yet; all rights are reserved unless the owner adds a license later.

- 本仓库是该 Skill 的公开、可手动安装版本。
- 发布到 GitHub 不会让它自动出现在 ChatGPT 公共插件目录中。
- 当前尚未授予开源许可证；除非所有者之后添加许可证，否则保留所有权利。
