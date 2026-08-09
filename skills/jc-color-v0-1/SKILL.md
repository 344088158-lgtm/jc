---
name: jc-color-v0-1
description: Generate or restyle raster images in JC Color v0.1, a clear poetic hand-drawn language that preserves observed silhouettes and natural growth structure while transforming them through translucent colored-pencil color, shaped negative space, rhythmic density, cool luminous whites, and selective detail. Use when the user supplies a scene, mood, sentence, object, landscape, interior, street, photo, or creative brief and asks for JC Color, clear pastel light, simplified hand drawing, lively organic rhythm, or imagery matching this personal visual system. Produce the final generated image by default, not only a prompt.
---

# JC Color v0.1

Turn the user's subject into a generated raster image using the JC Color visual system.

## Required reference

Read [references/style-system.md](references/style-system.md) before composing every generation prompt. Treat its stable rules as non-negotiable and select one scene mode rather than blending every palette together.

## Workflow

1. Parse the request.
   - Identify the subject, emotional temperature, setting, time of day, exact text if any, and the role of each supplied image.
   - Treat an uploaded image as a content reference unless the user explicitly asks to preserve and edit it.
   - If the request is open-ended, invent one restrained narrative detail that reinforces stillness, distance, companionship, memory, or wonder.

2. Choose one scene mode.
   - Use `air-light` for beaches, fields, windows, quiet interiors, pale skies, and spacious daytime scenes.
   - Use `soft-city` for storefronts, streets, stations, rooms, architecture, and human observation.
   - Use `night-indigo` for dreams, nocturnal gardens, mystery, ritual, or dramatic darkness.
   - Use `graphic-alpine` for mountains, rocks, snow, or scenes that need firmer dark structure.
   - Use the nearest mode and adapt it when the subject falls between categories. Do not average all four modes into a muddy generic pastel image.

3. Choose a composition grammar.
   - Prefer one of: tiny-figure-in-vast-space, luminous-window, low-horizon, centered-distant-pair, embedded-figure-in-flowing-field, rhythmic-terrain-sweep, layered-foliage-frame, or quiet-street-depth.
   - Preserve one clear focal relationship while varying density, scale, direction, and overlap across the frame.
   - Design negative space as irregular luminous channels, pockets, wedges, or pauses that interlock with the subject. Do not treat it as a generic empty block.
   - Let the requested subject determine where breathing room lives. For “inside a field / among plants” scenes, default to an immersive high-horizon crop with most pale space woven through the vegetation; do not solve the composition with a huge empty sky.
   - Simplify secondary details without leaving the canvas visibly unfinished. Resolve the image continuously to all four edges.

4. Observe structure before simplifying.
   - Preserve the subject's real macro silhouette family, growth logic, directional flow, scale change, and overlap. For plants, retain recognizable outer shapes and bending gestures in selected clusters, but omit internal botanical microstructure.
   - Separate structural truth from color truth: keep plausible form and spatial rhythm, while allowing imaginative translucent color shifts.
   - Avoid two opposite failures: literal item-by-item rendering and generic amorphous color walls.

5. Set the hierarchy and rhythm budget.
   - Organize the scene into 5–9 broad color/value masses, then add 6–16 representative structural shapes made from one to three broad tapered marks each—not dozens of finely branched items.
   - Use three scales of information: one dominant sweep, several medium echoes, and a few small accents. Alternate cluster / gap / cluster instead of distributing marks evenly.
   - Simplify or omit roughly 65–80% of micro-information, while preserving enough macro and middle-scale structure for the place or species to remain believable.
   - Keep the highest specificity around the focal relationship and along one or two directional routes through the image; let adjacent areas dissolve.

6. Compile the image prompt in this order.
   - State the medium and paper surface.
   - State the observed structural logic, composition, scale, focal relationship, and density rhythm.
   - Describe the shape and route of active negative space.
   - State the selected palette using color roles, not a long list of hex codes.
   - State the low-pressure color-layer construction, subtle edge behavior, light behavior, and full-canvas finish.
   - State the emotional temperature and hard avoids.

7. Generate the image.
   - Use the built-in image generation capability by default.
   - When reference images are supplied, preserve only the features the user asks to keep; translate surfaces, colors, edges, and atmosphere into JC Color.
   - Do not stop at prompt-only unless the user explicitly requests only a prompt.

8. Inspect and correct once when needed.
   - Regenerate once if the result looks like smooth digital airbrush, generic watercolor, anime, photorealism, hard vector art, thick oil paint, or candy-colored pastel.
   - Regenerate once if pencil strokes, hatching, paper texture, or grain become visually dominant at normal viewing size.
   - Regenerate once if the image has yellowed or antique paper, unfinished white borders, faded corners, vignette-like blankness, or sketchbook-study framing.
   - Regenerate once if architecture, foliage, flowers, clothing, fur, reflections, or lighting appear photographically modeled or excessively detailed.
   - Regenerate once if hand-drawn marks disappear completely and the result reads as a smooth digital painting with a pastel color grade.
   - Regenerate once if figures dominate the frame without being requested, or if all object edges are equally sharp.
   - Regenerate once if foliage, reeds, waves, clouds, or architecture collapse into generic blobs that no longer retain observed shape logic.
   - Regenerate once if spacing and marks are evenly distributed, the image lacks a dominant directional sweep, or negative space reads as passive blankness rather than an interlocking shape.
   - Regenerate once if structural fidelity becomes botanical, architectural, fabric, hair, or environmental micro-detail; representative shapes must remain broad and abbreviated.
   - Regenerate once if negative space becomes a literal centered road, glowing tunnel, symmetrical corridor, halo, or other dramatic leading-line device.

9. Return the result.
   - Show the generated image.
   - Include the final prompt and the chosen recipe: scene mode / composition / palette / stroke / mood.

## Prompt discipline

- Describe the visual mechanics concretely: observed silhouette families, directional growth or spatial flow, transparent low-pressure pigment, broad color masses, selective structural clusters, shaped luminous gaps, softly fused layers, sparse visible pencil traces, cool highlights, and small restrained dark anchors.
- Use `colored pencil and soft pastel on smooth cool-white fine-tooth paper` as the base medium. Keep the paper grain subtle and subordinate. Add sparse dry gouache or charcoal only when the selected mode calls for it.
- Keep chroma restrained even when using pink, mint, blue, peach, or yellow. The image should feel aerated and mineral, never confectionery.
- Make the subject readable through large value grouping plus recognizable silhouette, gesture, growth direction, overlap, and scale change—not detailed surface rendering, accurate material simulation, or photographic light modeling.
- Preserve handmade variation through a small number of softly visible pencil traces, delicate pressure changes, translucent overlap, lightly rubbed passages, and lost-and-found object edges. Marks must be perceptible enough to feel drawn, but sparse enough not to form a dense texture net.
- Fill and resolve the image to all four edges with quiet color and atmosphere. Never create a rough deckled border, blank vignette, unpainted corner, or unfinished study appearance unless the user explicitly requests it.
- Never name or imitate a living artist. Describe only the extracted visual properties in this skill.

## Output format

```markdown
**生成图**

[generated image]

**最终 Prompt**

```text
[prompt used]
```

**风格配方**

- Mode: [air-light / soft-city / night-indigo / graphic-alpine]
- Composition: [chosen grammar]
- Palette: [dominant / support / accent / dark anchor]
- Stroke: [chosen stroke behavior]
- Mood: [short phrase]
```

## Quality gate

Before finalizing, verify:

- Does the surface feel softly hand-rendered without conspicuous hatching or heavy grain?
- Does the image read as an interpretive drawing rather than a detailed digital painting or pastel-filtered photograph?
- Are the colors milky, mineral, and low-to-medium contrast?
- Is the base cool-white or neutral rather than yellowed, beige, sepia, or antique?
- Are highlights made from cool luminous pale layers rather than raw blank paper?
- Are marks delicate, finely layered, integrated, and secondary to the color atmosphere?
- Has the scene been reduced to broad shapes, with most leaves, petals, panes, masonry, fabric folds, fur, and reflections grouped or omitted?
- Do selected shapes still retain the subject's real morphology and directional logic instead of becoming generic blobs?
- Is there a clear large/medium/small rhythm and a cluster/gap/cluster density pattern rather than even repetition?
- Does negative space have deliberate contours and routes that interlock with the subject, while remaining softly toned rather than raw blank paper?
- Are object edges selectively lost, while the canvas remains fully resolved to all four sides?
- Is there one readable focal relationship and enough atmospheric space?
- Does the selected scene mode remain coherent?
- Does the image avoid photorealism, anime, vector cleanliness, glossy 3D, smooth airbrush, heavy impasto, and oversaturated color?
- Was the image actually generated unless prompt-only was requested?

## Example requests

- “用 $jc-color-v0-1 画一张雨后上海街角，一个人从便利店门口经过。”
- “用 $jc-color-v0-1 把这张照片变成柔雾彩铅画，保留人物动作。”
- “用 $jc-color-v0-1 的 night-indigo 模式画一座夜里的植物园。”
- “用 $jc-color-v0-1 画一张关于‘慢慢回到自己’的图，其他自由发挥。”
