# GPT-image-2 Prompt Framework

## 1. What works best

GPT-image-2 responds best to natural-language creative direction, not model-parameter syntax.

### Strong levers

| Lever | Why it works |
|---|---|
| Clear subject + action | Gives the model a concrete thing to render. |
| Scene / environment | Prevents generic floating-subject outputs. |
| Lighting and mood | Shapes realism, polish, and emotion. |
| Composition / framing | Controls readability and layout. |
| Intended use case | Poster, story, ad, UI mockup, character sheet, etc. changes the design assumptions. |
| Reference-image role labels | Tells the model whether the reference controls identity, pose, style, layout, or object details. |
| Preserve / change instructions | Critical for edits and reference-driven generation. |
| Literal text in quotes | Best way to get readable in-image typography. |
| Constraints | Avoids extra text, watermarks, logos, duplicated elements, or reference drift. |

### Usually weak / avoid

| Avoid | Use instead |
|---|---|
| `--ar`, `--stylize`, `--sref`, `--cref`, `--v`, `--q` | Plain language aspect/format instruction plus API size if available. |
| `CFG`, `steps`, `sampler`, `negative prompt:` | Natural-language constraints. |
| `masterpiece, best quality, 8K, trending on ArtStation` | Specific materials, lighting, camera, composition, and finish. |
| Random artist name stacking | Describe the actual visual traits: brush texture, palette, line weight, lighting, composition. |
| One giant prompt with 20 goals | One image concept with clear hierarchy. |

## 2. Size and quality guidance

Reliable defaults:

| Human format | Recommended size | Notes |
|---|---:|---|
| Square | `1024x1024` | Icons, badges, general concepts, experiments. |
| Portrait / feed | `1024x1536` | Social portraits, posters, feed assets. |
| Vertical story/reel | `1024x1536` | Reliable tall format; mention 9:16 framing if needed. |
| Landscape | `1536x1024` | Banners, thumbnails, cinematic scenes. |
| 2K landscape | `2560x1440` | Use when supported and when extra detail matters. |
| UHD-style | valid dimensions under provider limits | Experimental; use only when explicitly needed. |

Quality:

- **Low**: fast drafts or high-volume exploration.
- **Medium**: good default for normal prompt generation.
- **High**: text-heavy images, dense infographics, close-up identity work, final marketing visuals.

## 3. The S.C.E.N.E. spine

### S ? Subject

Who or what is the image about?

Include:

- character/object/species/product type
- action or pose
- expression or body language
- object interactions
- whether a reference image controls identity

### C ? Context

Where does it happen and what is the image for?

Include:

- environment
- time of day
- social format or intended use
- genre / project / campaign context if relevant

### E ? Execution

How should it visually render?

Include:

- visual medium: cinematic 3D, painterly concept art, comic illustration, vector-like mark, photoreal editorial, product mockup
- camera/framing: close-up, wide, full-body, top-down, low angle, 35mm, 85mm, shallow depth of field
- lighting: golden hour, neon rim light, soft studio lighting, moody atmospheric haze
- composition: centered hero, dynamic diagonal, negative space, poster hierarchy

### N ? Non-negotiables

What must stay correct?

Include:

- preserve identity from reference
- preserve pose/layout/background for edits
- preserve exact text if typography matters
- no extra characters if only one subject is wanted
- no style drift away from the intended visual language

### E ? Exclusions / Edges

What should not appear?

Use natural language:

- no watermark
- no extra text
- no unrelated logos
- no UI clutter
- no duplicate subjects
- clean silhouette separation
- sharp readable focal subject

## 4. Reference image framework

Reference images are the main lever for identity, style, composition, and object fidelity. The prompt must tell GPT-image-2 what each reference is supposed to control.

### Multi-reference template

```md
Image 1: identity reference for the main character. Preserve species, silhouette, markings, outfit cues, and proportions.
Image 2: style reference. Use only palette, lighting mood, brush/edge treatment, and atmosphere.
Image 3: layout reference. Use the rough composition and negative-space placement.

Create [new scene]. Preserve the role-specific details above. Do not blend unrelated details from the references.
```

### Avoid reference bleed

```md
Use the attached reference only for character identity. Do not copy its pose, background, lighting, or camera angle. Place the same character into [new scene] with [new action].
```

## 5. Edit prompt framework

For image edits, separate change and preserve instructions.

```md
Change:
[exactly what should change]

Preserve:
[identity, pose, face, body shape, outfit elements, background, lighting, framing, camera angle, text, layout]

Constraints:
[no extra objects, no watermark, no logo drift, no redesign, no color shift unless requested]
```

## 6. Text-in-image framework

GPT-image-2 can render text better when the copy and layout are explicit.

Rules:

- Put literal copy in quotes.
- Keep text short when possible.
- Specify placement, font style, color, size hierarchy, and contrast.
- Ask for exact text once: no duplicate text, no extra words.
- Use high quality for small text, dense posters, UI, menus, or infographics.

Template:

```md
Create [asset type].
Exact text: "[COPY]"
Typography: [bold sans serif / condensed display / clean rounded / pixel font], [color], [placement], [size hierarchy].
Layout: [where subject goes, where text goes, negative space].
Constraints: render the text verbatim, no duplicate text, no extra words, no watermark, no unrelated logos.
```

For hard spellings:

```md
Render the word exactly as "NYX'THERA" ? letters N Y X apostrophe T H E R A, all caps.
```

## 7. Use-case playbooks

### Cinematic social visual

```md
[Character/subject] [action] in [specific environment].
Cinematic social hero image, framed in [ratio/size].
Use [camera/framing], [lighting], [composition], and [style].
Emphasize strong silhouette, readable focal subject, layered depth, and premium polish.
No extra text, no watermark, no UI clutter.
```

### Character sheet

```md
Create a clean full-body character reference sheet for [character/species].
Orthographic front view, full body visible, feet included, neutral pose, clean studio background.
Show clear silhouette, outfit details, markings, proportions, and color palette.
Flat studio lighting, minimal shadows, no dynamic pose, no props unless specified, no text, no watermark.
```

### Poster / announcement

```md
Create a polished [event/announcement] poster for [subject].
Main visual: [subject/action/environment].
Layout: strong hero subject, clear negative space for optional captioning, poster-style hierarchy.
Style: [visual language], [lighting], [palette], [texture].
No embedded text unless exact copy is provided, no watermark, no unrelated logos.
```

### Banner / thumbnail

```md
Create a wide cinematic banner for [topic].
Subject placed [center/left/right], with negative space on [side] for future copy.
Use [environment], [lighting], [camera], and high-contrast silhouette separation.
Readable at small size, no tiny details required to understand the image, no text, no watermark.
```

### Logo / badge / icon

```md
Create a clean original [badge/icon/logo-style mark] for [subject].
Use simple vector-like shapes, strong silhouette, balanced negative space, and limited palette.
Readable at small size, centered with generous padding.
No gradients unless requested, no tiny details, no watermark, no unrelated logos.
```

### Photoreal editorial

```md
Create a photorealistic [photo type] of [subject/action] in [real environment].
Use believable everyday details: [materials, texture, weather, props].
Shot like [35mm/50mm/85mm/iPhone/documentary], [framing], [lighting], [depth of field].
Natural imperfections, real surfaces, no plastic skin, no heavy retouching, no watermark.
```

### UI / screenshot

```md
Create a realistic [desktop/mobile/game] UI screenshot for [product/context].
Describe layout hierarchy, visible sections, spacing, copy, state, and style.
Use clean typography, practical interface spacing, and believable UI details.
No unrelated branding, no watermark, no nonsense text.
```

### Comic / multi-panel

```md
Create a [vertical/horizontal] comic with [number] panels.
Panel 1: [clear visual beat].
Panel 2: [clear visual beat].
Panel 3: [clear visual beat].
Panel 4: [clear visual beat].
Keep the same character design across panels, consistent style, readable action, and clean panel separation.
No tiny illegible text, no extra panels, no watermark.
```

## 8. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Looks generic | Subject/context underspecified | Add species, action, environment, use case. |
| Character identity drifts | No reference role or weak preserve language | Say ?use reference as identity anchor? and list what to preserve. |
| Output copies wrong parts of reference | Reference role unclear | Say what the reference controls and what it should not control. |
| Too much random text | Constraints missing | Add ?no text unless specified, no watermark, no UI clutter.? |
| Text is misspelled | Copy too vague or long | Quote exact text, specify placement/type, spell hard words letter-by-letter. |
| Composition is muddy | Too many subjects/goals | Pick one focal subject and specify framing/negative space. |
| Looks plastic / AI-ish | No real-world texture or lighting | Add materials, imperfections, camera/framing, believable light. |
| Prompt options feel samey | Variants only swap adjectives | Change composition/use case: cinematic vs painterly vs graphic/social. |
| Edit changes too much | Preserve list too short | Use ?Change only X; keep everything else same? plus a detailed preserve list. |

## 9. Sources and further reading

- OpenAI GPT Image generation prompting guide: https://developers.openai.com/cookbook/examples/multimodal/image-gen-models-prompting-guide
- OpenAI Image generation API guide: https://developers.openai.com/api/docs/guides/image-generation
- OpenAI GPT Image 2 model docs: https://developers.openai.com/api/docs/models/gpt-image-2
- fal.ai GPT Image 2 prompting guide: https://fal.ai/learn/tools/prompting-gpt-image-2
- Community prompt repositories and examples:
  - https://github.com/Anil-matcha/Awesome-GPT-Image-2-API-Prompts
  - https://github.com/ZeroLu/awesome-gpt-image/
  - https://github.com/YouMind-OpenLab/awesome-gpt-image-2
