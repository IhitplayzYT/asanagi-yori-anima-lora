# Generation and Usage Guide

This guide is for using the delivered AzYori LoRA in ComfyUI after model files are installed. It focuses on the user-facing inputs, making a first image, varying prompts without confusing causes, and understanding the included output set.

## 1. Before the first queue

Use the base model and components expected by this adapter:

- `anima-base-v1.0.safetensors` as the Anima diffusion model.
- `qwen_3_06b_base.safetensors` as the Qwen text encoder.
- `qwen_image_vae.safetensors` as the VAE.
- `AzYori.safetensors` as the character LoRA.

Install the Anima wrapper and the graph's other required custom node providers. The exact provider revision for custom nodes is not identified in the source metadata, so verify that the node classes exist in the ComfyUI environment where you will run the graph. Full model and graph specifics are in [workflow specification](workflow-specification.md).

Put the adapter in the active ComfyUI instance's LoRA search folder, commonly `models/loras/`. The active instance matters: separate installs can point at different model roots. Refresh model discovery or restart after installing files.

## 2. First generation, step by step

1. Open the workflow or rebuild the wrapper described in the workflow specification.
2. Check that the three model selectors resolve to the Anima base, Qwen encoder, and Qwen VAE files.
3. Confirm the first LoRA loader selects `AzYori.safetensors` at model strength `1.0`.
4. Enter a positive prompt beginning with `AzYori`.
5. Enter or adapt a negative prompt. The common sample negative string is included below.
6. Set a portrait, square, or landscape ratio with the `Resolution Selector`; verify the connected width/height values, not just the subgraph's dormant width/height widget defaults.
7. Set `turbo_mode = false` for the starting baseline: 30 steps, CFG 4.0, one adapter application in the captured graph.
8. Choose a seed and use a fixed seed while comparing prompt edits.
9. Queue one image. Confirm that the output appears under the configured ComfyUI output directory with the `ComfyUI` prefix.
10. Only after confirming a valid image, vary prompt, ratio, adapter strength, or mode one at a time.

### Starter positive prompt

```text
AzYori, 1girl, solo, black hair, blue eyes, short hair with long locks, school uniform, holding guitar, rooftop at dusk, city lights, looking to the side, soft smile, cinematic lighting
```

### Common negative prompt from the samples

```text
lowres, blurry, bad anatomy, bad hands, extra fingers, missing fingers, fused fingers, extra arms, extra legs, malformed limbs, duplicate, multiple views, cropped, out of frame, text, watermark, logo, signature, jpeg artifacts
```

Negative terms condition the model; they are not hard post-processing filters. For close-ups, remove `cropped` if it conflicts with the desired crop. If a particular anatomy exclusion suppresses a pose, simplify the negative prompt and compare.

## 3. Prompt anatomy and controlled variation

A prompt can be organized into distinct concerns:

| Prompt part | Example | User control |
|---|---|---|
| Trigger and count | `AzYori, 1girl, solo` | Which character and how many subjects |
| Stable traits | `black hair, blue eyes` | Identity features you want retained |
| Outfit | `sweater vest, white shirt, pleated skirt` | Clothing for this image, not necessarily every image |
| Pose/action | `holding guitar, playing guitar` | What the character is doing |
| Location | `rooftop, rainy evening, city lights` | Scene and background |
| Framing | `head and shoulders`, `above hip`, `full body` | Camera distance/composition |
| Expression and lighting | `soft smile, cinematic lighting` | Face and visual mood |

The trigger token is `AzYori`, matching the training output name and the supplied sample prompts. Put it near the beginning for clarity. The remaining prompt is ordinary conditioning, not a schema with guaranteed fields. If the LoRA tends to reproduce a familiar training look, state the new outfit/action/environment clearly and test more than one seed.

Avoid asking for incompatible camera distances, multiple outfits, or poses in the same prompt. If a result is wrong, first identify whether the problem concerns identity, scene, framing, or anatomy; then adjust that part alone.

### Examples grounded in the supplied samples

**Rooftop performance**

```text
AzYori, 1girl, solo, black hair, blue eyes, hair intakes, sidelocks, short hair with long locks, school uniform, white shirt, sweater vest, pleated skirt, holding guitar, playing guitar, rooftop, rainy evening, reflections, city lights, windblown petals, looking to the side, soft smile, cinematic lighting
```

**Autumn station and kimono**

```text
AzYori, 1girl, solo, black hair, blue eyes, hair bun, hair ornament, floral kimono, obi, wide sleeves, holding lemon tea, disposable cup, lemon slice, train station platform, paper lanterns, autumn leaves, gentle breeze, head tilt, looking at viewer, warm light
```

**Stage performance**

```text
AzYori, 1girl, solo, black hair, blue eyes, ponytail, earrings, black jacket, collared shirt, purple necktie, holding microphone, headphones around neck, small live house stage, neon lights, floating paper stars, crowd silhouettes, energetic expression, spotlight, three-quarter view
```

**Face-focused portrait**

```text
AzYori, 1girl, solo, close-up, head and shoulders, face focus, black hair, blue eyes, hair intakes, sidelocks, white shirt, black ribbon choker, small silver earrings, tiny blue flower hairpin, soft smile, slight head tilt, looking at viewer, blurred lavender background, delicate rim light
```

These are prompt records from the output set. The associated images may have been generated with different seeds and dimensions. They show the kinds of scene variation attempted; they are not a guaranteed prompt-to-output contract.

## 4. Understanding the mode toggle before using Turbo

The false/full-step branch uses one AzYori LoRA application, 30 steps, CFG 4.0. The saved visual workflow's second LoRA default is the official Anima Turbo LoRA. The captured generation execution instead resolves the high-level Turbo LoRA input to `AzYori.safetensors`, so that captured true branch applies AzYori twice. Check the actual `turbo_lora` dropdown in the loaded workflow before running. The model and mode behavior is described in detail in [the workflow specification](workflow-specification.md#6-mode-and-lora-behavior).

The Turbo toggle therefore may change both sampling values and the model path. A valid experiment should record which second LoRA was selected. If the question is “does 8 steps/CFG 1 work differently from 30/CFG 4?”, first make the same model/adapter chain feed both branches. Otherwise you are changing multiple variables at once.

## 5. Seeds, size and comparability

The execution record for the analyzed sample shows seed `825182469527439`. The saved visual KSampler widget has a separate UI seed value and randomize-after-generate behavior. Use a sample's resolved metadata seed when reproducing that sample; a screenshot's saved widget number may be stale or simply a default.

For a controlled comparison, keep these fixed:

- Base model, text encoder, VAE, LoRA file(s), and their versions.
- LoRA strength and number/order of loader applications.
- Positive and negative prompts.
- Aspect ratio, megapixel target, and multiple constraint.
- Seed, mode, step count, CFG, sampler, scheduler, and denoise.
- ComfyUI/custom node versions as far as they are known.

Change one factor per comparison. A fixed seed makes image composition more comparable, but does not ensure pixel-identical output across different devices, software, kernels, or node implementations.

## 6. Output layout and what each file says

`outputs/` contains PNG generations and same-stem text sidecars. For instance, `ComfyUI_00006_.png` pairs with `ComfyUI_00006_.txt`. Each sidecar has the positive prompt, a `---` separator, and the negative prompt. The PNG can also carry ComfyUI workflow/prompt metadata because the inspected workflow has metadata image retention enabled. The sidecar is a convenient prompt record, but does not necessarily include every widget value such as resolved dimensions, seed, custom LoRA selection, or software version.

The samples include:

- Portrait guitar performance and rooftop scenes.
- A kimono scene at an autumn train platform.
- Live-house stage and microphone prompt.
- Cafe, studio, and formal ballroom settings.
- Close-up portraits with varied jewelry, backgrounds, and clothing.

Some outputs repeat the same prompt with distinct file numbers. That may represent a rerun, seed variation, or another workflow change; do not interpret numbering alone as a controlled experiment. Inspect PNG metadata if you need to compare parameters.

![Rooftop guitar sample](../outputs/ComfyUI_00006_.png)

![Autumn station sample](../outputs/ComfyUI_00008_.png)

![Stage sample](../outputs/ComfyUI_00009_.png)

![Formal ballroom sample](../outputs/ComfyUI_00034_.png)

![Lavender portrait sample](../outputs/ComfyUI_00036_.png)

![Moonlit portrait sample](../outputs/ComfyUI_00049_.png)

![Hoodie portrait sample](../outputs/ComfyUI_00054_.png)

## 7. A practical test sequence

### Baseline identity check

Use a portrait ratio, false mode, one AzYori adapter, strength 1.0, and a fixed seed. Keep the prompt simple: trigger, subject count, hair/eye description, neutral outfit, and face framing. This establishes whether components load and whether the trigger works.

### Attribute separation check

Keep seed and generation settings fixed. Produce one prompt with the familiar school outfit, another with a clearly different outfit, and a third with a different setting or action. If identity changes while outfit changes, identity and clothing may be entangled in the learned behavior or prompt text.

### Framing check

With settings fixed, compare close-up, head-and-shoulders, above-hip, and full-body wording. Use an aspect ratio appropriate for the intended composition. Remove negative terms that directly oppose the framing.

### Mode check

Record the second LoRA selected by `turbo_lora`. To isolate step/CFG behavior, use the same model chain in both branches. To compare against captured behavior, use AzYori twice for true and once for false. Do not use a Turbo result as a sampler-only comparison if the adapter chain changes.

### Robustness check

Repeat a prompt over a few seeds to see if identity features remain stable. A single seed may hide failures or produce an unusually good example. Preserve prompts and relevant settings with any results you plan to compare later.
