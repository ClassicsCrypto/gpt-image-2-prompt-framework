# GPT-image-2 Prompt Framework

Most image prompts are still written like Midjourney keyword soup.

GPT-image-2 works better when you brief it like a creative director: clear subject, scene, composition, reference-image intent, constraints, and final use case.

This framework turns a rough image idea into three usable prompt routes:

1. **Recommended** ? safest high-quality result
2. **Cinematic** ? more atmospheric and story-driven
3. **Social-readable** ? cleaner, bolder, easier to use in posts

It includes:

- text-to-image prompt structure
- reference image role labels
- edit / remix instructions
- poster, social, character, product, UI, and typography prompt patterns
- size and quality guidance
- common mistakes to avoid

Built for GPT-image-2, but useful for any image model that responds well to natural-language creative direction.

## The core rule

> Describe the image like a creative director briefing a skilled visual artist. Do not write parameter soup.

## Quick start

Use the `S.C.E.N.E.` spine:

| Step | Meaning | Ask yourself |
|---|---|---|
| **S ? Subject** | Who or what is the image about? | Character, object, pose, action, expression, interaction. |
| **C ? Context** | Where does it happen and what is it for? | Environment, use case, format, audience, moment. |
| **E ? Execution** | How should it visually render? | Medium, camera, lighting, framing, composition, texture. |
| **N ? Non-negotiables** | What must stay correct? | Reference identity, exact text, layout, product shape, pose, brand details. |
| **E ? Exclusions / Edges** | What should not appear? | No watermark, no extra text, no duplicate subjects, no unrelated logos. |

## Default prompt template

```md
[Subject + action] in [environment/context].
[Format/use case]: [poster/social banner/story/character sheet/editorial image/etc.], framed for [aspect ratio or size].
[Visual execution]: [medium/style], [camera/framing], [lighting], [composition].
[Important details]: [materials, textures, props, mood, brand or project cues].
[Constraints]: no watermark, no extra text unless specified, no unrelated logos, clean readable subject.
```

## Three-option output contract

When building a prompt generator, return three materially different options ? not three adjective swaps.

```md
## GPT-image-2 Prompt Set
References detected: Image 1, Image 2

### Option 1 ? Recommended
[Safest, clearest first attempt.]

### Option 2 ? Cinematic
[More atmosphere, scale, lighting, and story.]

### Option 3 ? Social-readable
[Bolder silhouette, simpler composition, faster read.]
```

## Reference images

Reference images need role labels. Tell GPT-image-2 what each reference controls.

| Role | Prompt language |
|---|---|
| Identity anchor | ?Use the attached reference image as the identity anchor. Preserve the character?s core design, proportions, markings, outfit cues, and species read.? |
| Style anchor | ?Use the reference for visual style only: palette, lighting mood, line quality, texture, and rendering language. Do not copy the subject or composition.? |
| Layout anchor | ?Preserve the layout/composition from the reference, but replace the subject/details as described.? |
| Object/product anchor | ?Preserve the object shape, label, materials, and proportions from the reference.? |
| Pose anchor | ?Use the reference pose/body language, but adapt the character and environment to the prompt.? |
| Edit base | ?Change only [X]. Keep [identity/background/lighting/camera/framing/layout] the same.? |

## Use-case playbooks

See [`docs/framework.md`](docs/framework.md) for the full framework and [`examples/prompt-sets.md`](examples/prompt-sets.md) for copy-pasteable examples.

## License

MIT.
