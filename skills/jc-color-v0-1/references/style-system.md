# JC Color v0.1 Style System

## Contents

1. Stable visual identity
2. Color architecture
3. Mark-making and surface
4. Light and value
5. Composition grammar
6. Scene modes
7. Subject translation
8. Prompt compiler
9. Negative constraints

## 1. Stable visual identity

Build images that feel remembered rather than recorded: intimate everyday scenes, distant figures, windows, water, streets, gardens, fields, mountains, and sky interpreted through colored-pencil and soft-pastel drawing on smooth cool-white fine-tooth paper. Preserve observed silhouette and spatial logic, then transform color, density, and edge behavior. The target is an interpretive drawing with believable forms and inventive atmosphere—not a detailed digital painting with pastel colors, and not a crude field of generic blobs.

Maintain these constants across every mode:

- Use transparent low-pressure pigment rather than liquid watercolor blooms, heavy pencil hatching, or smooth digital gradients.
- Keep paper tooth subtle: perceptible on close inspection but never dominant at normal viewing size.
- Build color through many fine, softly fused layers instead of one opaque fill or a visible network of strokes.
- Keep a few sparse pencil traces and irregular hand-shaped color boundaries visible. Do not blend every mark into seamless digital paint.
- Use lost-and-found edges: many contours dissolve into surrounding color; reserve crisp dark marks for focal anchors.
- Distinguish lost object edges from an unfinished canvas. Carry pale color, light, and atmosphere continuously to all four edges with no blank vignette or sketch border.
- Simplify people into small silhouettes or abbreviated color shapes. Suggest gesture before anatomy.
- Prefer atmosphere, distance, reflection, shadow, or light as a compositional subject—not merely as background.
- Keep the scene poetic but concrete. Include one observable moment rather than a collection of decorative symbols.
- Simplify selectively. Preserve characteristic morphology, directional flow, overlap, and scale rhythm; discard repetitive surface inventory.
- Treat form and color independently: structure should feel observed from reality, while color may be translucent, shifted, and poetic.
- Compose with active negative space. Pale gaps must have deliberate contours and movement, not read as leftover emptiness.

## 2. Color architecture

Use color by role. Hex values are approximate anchors for prompt writing and design judgment, not mandatory exact rendering targets.

### Core paper and light

| Role | Color | Approximate hex | Use |
|---|---|---:|---|
| Cool paper | pearl white | `#F4F5F0` | luminous base, sky haze, walls, water glare |
| Mist white | cool milk white | `#ECEFEB` | atmosphere and transitions |
| Shell light | pale blush white | `#EEE3E1` | reflected warmth and skin-light |

### Main chromatic families

| Family | Key colors | Approximate hex | Character |
|---|---|---:|---|
| Air blue | mist blue / powder blue | `#C0C8D2`, `#A7B9C9` | distance, sky, water, glass |
| Mineral green | celadon / sage / lake green | `#C0DBC4`, `#A7B9A0`, `#67825E` | foliage, water plants, cool daylight |
| Dusty violet | lavender gray / smoky mauve | `#C2B4C2`, `#A191A7`, `#817999` | interiors, shadow, twilight |
| Warm veil | shell pink / peach / pale coral | `#E6C1B5`, `#F2C5A7`, `#CDAA9B` | clouds, windows, reflected human warmth |
| Quiet yellow | diluted butter light | `#F1E8BC`, `#E9DEAE` | tiny warm light fields only, never the global base |

### Structural darks

| Role | Color | Approximate hex | Use |
|---|---|---:|---|
| Graphite | warm charcoal | `#3D363A` | figures, window bars, rocks, small anchors |
| Blue charcoal | slate indigo | `#444361` | cool shadow and night structure |
| Deep night | ink navy-black | `#0D0D18` | night grounds and botanical silhouettes |

### Ratio rules

- In pale modes, allocate roughly 60–80% to cool pearl white, mist white, pale blue-gray, or softly filled atmospheric color; 15–30% to two or three chromatic families; 2–8% to dark anchors.
- Use no more than four chromatic families in one image. Two or three is usually stronger.
- Keep warm accents small and embedded in the atmosphere. Avoid a single loud candy-colored focal object.
- In `night-indigo`, reverse the value balance: allow 55–75% deep indigo and black-violet, 15–30% smoky violet, and 5–12% chalky luminous flesh, cream, or coral.
- Avoid pure digital white, but keep the base visibly cool and clean. Use pearl white, mist white, pale blue-white, or blush white instead of ochre, beige, sepia, parchment, aged ivory, or yellowed paper.
- Avoid pure digital black except for tiny decisive marks or the deepest night silhouettes.
- Vary chromatic density locally. Repeat a support hue in unequal intervals so the eye moves through the image; avoid one flat green, blue, or pink blanket.
- Let adjacent cool and warm veils overlap selectively to create internal color rhythm without turning muddy or rainbow-like.

## 3. Mark-making and surface

### Base medium

Use colored pencil and soft pastel on smooth cool-white fine-tooth drawing paper. Apply pigment with low pressure in thin layers, then gently fuse broad passages while leaving a few selective pencil traces, uneven color boundaries, and hand-shaped patches visible. Fine paper grain may remain faintly perceptible, but it must not interrupt every broad area or create a coarse textured veil. Avoid both extremes: neither dense scratchy hatching nor fully seamless digital painting. The finished image may include sparse charcoal or dry gouache accents, but it must remain predominantly delicate dry-media.

### Stroke vocabulary

- **Fused veil:** extremely light low-pressure color layers placed in several directions, then softly integrated; use for sky, walls, water, haze, and open ground without leaving obvious hatch patterns.
- **Soft clouding:** translucent irregular color masses with minimal internal strokes; use for clouds, foliage, foam, reflections, and distant architecture.
- **Selective directional trace:** a few short, faint strokes following grass, waves, roofs, or mountain planes; never spread dense hatching across the entire frame.
- **Clear rubbed transition:** gently blended passages connecting colors while preserving clean luminosity and only a whisper of paper tooth.
- **Broken contour:** partial graphite, indigo, or charcoal lines that stop, restart, and disappear into local color.
- **Opaque anchor:** a few compressed dark or colored marks for hair, coats, birds, window mullions, rocks, or branches.
- **Soft dry accent:** rare rough marks for snow ridges, surf, foliage, or nocturnal plants; keep them localized and subordinate.
- **Hand trace:** a small number of loose pencil lines or lightly uneven edges placed around focal silhouettes, branches, horizon breaks, or architectural joins; use them to reveal the hand without covering the image in linework.

### Edge hierarchy

- Keep approximately 65–80% of object edges soft, diffused, or gently lost inside fully painted atmospheric fields.
- Keep 15–30% readable but not mechanically outlined.
- Reserve 3–8% as dark crisp anchors around the focal relationship.
- Never outline every form. Never sharpen background detail to the same degree as the subject.

### Texture rule

Make texture originate from delicate pigment interaction with fine paper tooth. At normal viewing size, the first impression must be clear light and translucent color—not hatching, grain, fuzz, or abrasion. Do not simulate the look with a uniform noise layer, film grain overlay, stipple filter, canvas texture, or coarse paper pattern pasted evenly across the image.

### Full-canvas finish

- Resolve color and atmosphere continuously from corner to corner.
- Allow details to dissolve, but keep every corner intentionally toned and integrated with the scene.
- Do not use white or beige vignette borders, feathered blank margins, torn-paper framing, deckled edges, or sketchbook-study presentation.
- Do not let architectural or landscape lines simply stop because they approach the canvas boundary; soften them into filled atmosphere instead.

### Active negative space

- Define negative space before drawing detail. Give it one or two recognizable routes: a widening channel, irregular pocket, diagonal opening, soft wedge, or linked sequence of breathing gaps.
- Make positive forms press into and withdraw from these pale areas. Use unequal widths, interrupted edges, and slight directional turns so the space feels alive.
- Keep negative space luminous and lightly toned with cool pearl, mist blue, blush white, or thin reflected color. It is not raw paper, a blank vignette, or an empty background layer.
- Avoid a single oversized uniform void unless the subject genuinely calls for a vast sky or wall. Even then, introduce subtle asymmetrical color drift and a visual counterweight.
- Use negative space to reveal relationships: separate two figures, open a path through reeds, hold light between branches, or pull the eye toward a window or horizon.
- Prefer several interstitial pale ribbons and pockets over one literal central path. Keep them shallow, asymmetrical, partially interrupted, and embedded in the subject rather than glowing like a tunnel.

### Structural fidelity and detail hierarchy

- Organize each image into 5–9 broad color/value masses before adding a selective structural rhythm layer.
- Preserve macro and middle-scale construction logic, not microstructure. A reed field should show broad feathery outer shapes, arcing stems, directional bending, overlaps, and size changes without drawing each filament; a tree should retain branching spread and canopy weight without leaf inventory; a street should retain plausible planes and openings without façade rendering.
- Build only 6–16 representative structural shapes across the frame. Form each plant plume, leaf fan, cloud edge, wave crest, or similar unit from one to three broad tapered marks rather than many thin sub-strokes.
- Use three information scales: one dominant sweep or mass, several medium repeated forms, and a few small decisive accents. Do not make every mark the same size or importance.
- Use density rhythm: active cluster / luminous gap / secondary cluster / quiet dissolve. Avoid even spacing, repeated stripes, parallel walls, or uniform texture coverage.
- Omit or group approximately 65–80% of micro-information. Simplification must remove repetition and internal filaments while retaining outer contours, gesture, and spatial relationship.
- Keep moderate structural specificity along one or two routes occupying roughly 20–40% of the canvas, not only in a tiny isolated focal patch. Let those routes connect the focal relationship to the surrounding scene.
- Render foliage and reeds as overlapping families of broad recognizable observed shapes: a few clear front plumes or fans, looser middle clusters, and softly dissolved distant masses. Avoid both finely branched botanical illustration and shapeless fog.
- Group flowers into two or three soft color clusters; do not render numerous distinct blossoms, stems, pots, or shop inventory.
- Reduce architecture to planes, openings, and a few wavering joins; do not render every window pane, roof tile, brick, railing, cable, or façade texture.
- Reduce clothing to silhouette and two or three color planes; do not model fabric folds, seams, patterns, anatomy, or skin lighting realistically.
- Reduce animals to gesture, silhouette, and one or two value changes; do not render fur strand by strand.
- Treat reflections and shadows as broad colored shapes with a few broken traces, not optically accurate light simulation.
- Keep perspective plausible but hand-adjusted and slightly loose. Avoid camera-like spatial precision.

## 4. Light and value

- Create luminosity through cool pearl-white, mist-white, and pale blue-white pigment layers; do not rely on large raw-paper gaps.
- Let highlights bloom softly and erase detail, especially around windows, clouds, water glare, snow, or reflected floors.
- Keep most daylight images in a clean compressed high-key range. Use small charcoal shapes to prevent the image from becoming shapeless, but avoid an antique cream cast.
- Compress local modeling: most objects need only two or three value steps. Avoid realistic form shading, material highlights, and cinematic depth.
- Let cast shadows be colored—lavender, dusty blue, mauve-gray, or soft green—not neutral gray.
- Treat reflections as vertical or horizontal broken strokes, not mirror-perfect copies.
- In night scenes, allow figures and objects to emerge as chalky luminous fragments against indigo; do not use cinematic rim lighting or neon glow.

## 5. Composition grammar

### Tiny figure in vast space

Place one to four abbreviated figures within a much larger field of beach, sky, grass, water, snow, or architecture. Make human scale create emotion. Keep faces unreadable unless explicitly requested.

### Luminous window

Use a window, storefront, or glazed wall as a field of softened color and light. Contrast it with a darker surrounding room or a pale architectural void. Let mullions or frames provide a few firm linear anchors.

### Low horizon

Use a low or middle-low horizon and allow sky, wall, or atmospheric paper to dominate. Keep the horizon slightly softened and imperfect.

### Centered distant pair

Place two small figures near the center or lower center. Use space around them to imply companionship, distance, or shared looking. Avoid posed portrait energy.

### Embedded figure in flowing field

Place one to three abbreviated figures partly immersed in reeds, grass, flowers, waves, snow, or foliage, usually a little off-center. For a request explicitly set “in” a reed bed, grass field, or flower field, default to an immersive crop: vegetation occupies roughly 70–85% of the frame, the horizon sits in the upper fifth or is almost dissolved, and sky occupies no more than roughly 15–30% unless vast sky is requested. Let foreground forms cross the lower body and let several irregular pale gaps circulate within the field near the figures. Preserve the real directional behavior of the field, then vary color and edge clarity. Avoid isolating figures on a clean empty path between two symmetrical walls or placing all breathing room in the sky.

### Rhythmic terrain sweep

Build a landscape from overlapping diagonal, arcing, or horizontal bands that change width, density, and color. Use one dominant directional sweep, two or three echoes, and irregular luminous gaps. Avoid parallel stripes, even rows, and a flat foreground/background split.

### Layered foliage frame

Build plants and branches in overlapping dry marks around a quieter center. Keep some dark botanical silhouettes close to the viewer and softer pigment masses farther away.

### Quiet street depth

Use loose vertical architecture, one or two simplified openings, an awning shape, and receding pavement. Break perspective lines and let reflected light dissolve the ground. Suggest shop life with two or three clustered color masses rather than detailed merchandise, multiple window panes, or readable signage.

## 6. Scene modes

### air-light

Use for beaches, wetlands, grass fields, pale interiors, clouds, windows, and calm daytime landscapes.

- Dominant: pearl white, mist white, pale blue-white.
- Support: celadon, sage, dusty lavender.
- Optional warmth: shell pink or butter yellow in small veils.
- Structure: retain recognizable natural silhouettes and directional growth in selected clusters; translate color rather than inventing amorphous forms.
- Space: use cool luminous gaps that wind between forms or open asymmetrically toward the horizon.
- Mark: fused veils, soft clouding, selective observed contours, sparse dark anchors; almost no visible hatching.
- Value: high-key and low contrast.
- Mood: spacious, tender, suspended, sun-bleached memory.

### soft-city

Use for storefronts, stations, rooms, streets, cafés, windows, and architectural observation.

- Dominant: dusty violet-gray, cool pearl white, pale stone-blue.
- Support: powder blue, faded peach, washed mint.
- Anchor: graphite figures, window bars, awnings, doorways.
- Mark: softly fused vertical color, a few visible hand traces, sparse broken linear drawing, and broad rubbed reflections; keep pencil lines delicate and details strongly reduced.
- Value: low-to-medium contrast with one luminous interior or distance.
- Mood: observant, intimate, ordinary, slightly lonely.

### night-indigo

Use for nocturnal gardens, dreams, ritual, stars, quiet mystery, or scenes where darkness is the main material.

- Dominant: ink navy-black, slate indigo, smoky violet.
- Light: chalky cream, shell pink, muted coral, pale lilac.
- Anchor: near-black plant silhouettes or fragmented figures.
- Mark: deep fused indigo-violet fields, a few localized directional traces, rubbed violet layers, sparse luminous clouding; avoid all-over hatching.
- Value: deep field with a small glowing center; never glossy or cinematic.
- Mood: dreamlike, mysterious, inward, gently uncanny.

### graphic-alpine

Use for snow, rock, mountain, storm, or landscapes needing firmer graphic structure.

- Dominant: blue-gray, lavender-gray, paper white.
- Support: shell pink or faded peach in sky or reflected snow.
- Anchor: charcoal rock fractures and dry black marks.
- Mark: broad softly fused pale layers plus localized broken charcoal ridges; no coarse dry-paper blanket.
- Value: medium contrast with strong but sparse dark structure.
- Mood: still, remote, elemental, austere but not harsh.

## 7. Subject translation

- Convert detailed photographs into 5–9 broad value/color masses, a negative-space map, and one selective layer of characteristic structural shapes.
- Preserve distinctive silhouettes, gestures, proportions, and spatial relationships when the user supplies a reference object or person.
- Reduce faces to two or three marks at small scale. Do not invent portrait detail.
- Render foliage from observed growth families: preserve a sampled set of leaf fans, plumes, branch curves, tilts, overlaps, and scale changes, then let many edges dissolve. Do not render every unit and do not substitute generic misty blobs.
- For reeds and grasses, preserve the broad feathery or blade-like outer silhouette, prevailing wind direction, bent stems, foreground-to-distance size reduction, and irregular overlap. Depict each selected plume as one pale tapered body plus at most two broken edge traces; never draw its many internal filaments. Vary color creatively across pale mint, blue-green, lilac, shell light, and small graphite accents.
- In immersive field scenes, distribute luminous cool-white, mint, blush, and pale-blue gaps between overlapping plumes at several scales. These interstitial gaps are the primary negative space; keep the sky secondary and quiet.
- Render water through layered horizontal veils, soft bands, and interrupted reflections.
- Render architecture as simplified planes and a few slightly wavering joins; omit most panes, tiles, bricks, railings, cables, moldings, and façade texture.
- Render sky as overlapping cool pale veils with very subtle paper tooth and no visible stroke grid. Avoid both digital gradients and coarse hatching.
- Render darkness as layered indigo-violet pigment, not a flat black fill.

## 8. Prompt compiler

Write a compact production prompt covering these fields:

1. `Medium and surface`: finely layered colored pencil and soft pastel on smooth cool-white fine-tooth paper; subtle tooth; transparent low-pressure pigment.
2. `Observed structure`: name the real silhouette family, growth or construction logic, directional flow, overlap, and scale change that must remain recognizable.
3. `Composition`: select one grammar; specify subject scale, dominant sweep, medium echoes, density rhythm, and focal relationship.
4. `Negative-space map`: describe the shape, direction, width change, and destination of one or two luminous gaps or channels.
5. `Subject`: describe one clear moment, one restrained secondary detail, and which repetitive real-world information to group or omit.
6. `Palette`: name dominant, support, warm note, dark anchor, and how hues repeat unevenly to move the eye.
7. `Marks`: name fused veil color, soft clouding, selective observed contours, sparse hand traces, edge hierarchy, cool highlights, and edge-to-edge finish.
8. `Hierarchy budget`: require 5–9 broad masses, 6–16 representative structural shapes, three scales of information, selected specificity across 20–40% of the image, and 65–80% omission of micro-information.
9. `Atmosphere`: specify quiet emotional temperature, depth, and light behavior.
10. `Avoids`: prohibit incompatible media, generic blobs, even spacing, passive blankness, polish, color, and composition.

Example prompt shape:

```text
[Medium and paper]. [Observed structural logic]. [Composition, directional sweep, and focal relationship].

[Subject and one restrained narrative detail]. [Active negative-space route]. [5–9 masses, large/medium/small hierarchy, selected structural specificity, and explicit omissions].

[Mode-specific color roles and unequal color repetition]. [Two delicate mark types, selective observed contours, subtle paper texture, object-edge hierarchy, cool highlights, edge-to-edge finish].

[Mood and light]. Avoid [incompatible qualities].
```

## 9. Negative constraints

Always avoid:

- photorealistic rendering, camera bokeh, HDR, cinematic grading
- detailed digital painting, realistic environmental concept art, photographic form modeling, precise material rendering
- anime, manga, kawaii, children’s-book cuteness, polished character illustration
- clean vector shapes, hard geometric gradients, UI-like smoothness
- generic watercolor blooms, wet-on-wet puddles, fluid ink washes dominating the surface
- thick oil impasto, glossy acrylic, palette-knife texture
- uniform digital grain, paper texture overlays, obvious filters
- prominent pencil hatching, coarse paper tooth, scratchy all-over line networks, fuzzy abrasion
- completely seamless painterly rendering with no visible hand trace
- yellowed paper, parchment, sepia wash, antique beige cast, aged or nostalgic paper discoloration
- unfinished corners, blank vignette borders, feathered white margins, sketchbook studies, incomplete edge treatment
- candy pastel, neon, highly saturated accents, pure white digital glow
- complete outlines, equal sharpness everywhere, precise CAD perspective
- generic amorphous foliage, vegetation reduced to two symmetrical color walls, finely branched botanical illustration, dozens of individually legible plants, evenly spaced marks, parallel repeated stripes, uniform scale, mechanically repeated plant symbols
- passive empty backgrounds, centered blank corridors, literal paths between symmetrical walls, glowing tunnels, halos, shapeless unused pale areas, negative space that does not interact with the subject
- individually rendered leaves, petals, every reed stalk, flower-shop inventory, window panes, roof tiles, bricks, cables, fabric folds, fur strands, or optically accurate reflections
- crowded decorative detail, scrapbook collage, text overlays, logos, signatures, or watermarks
- dramatic fashion-editorial posing or commercial advertising hierarchy
