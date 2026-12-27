# ComfyUI Workflow Specification

This document is the self-contained technical specification for the supplied Anima Base v1.0 workflow. It translates the extracted workflow report into named inputs, node roles, values, connections, branch behavior, and known differences between the saved visual workflow state and the captured generation execution. The report used for this documentation is a local working artifact and is not required to understand this file.

## 1. Scope and evidence model

The workflow is a ComfyUI graph with a reusable high-level subgraph named **Text to Image (Anima Base v1.0)**. At the outer level, a `Resolution Selector` supplies dimensions to that subgraph, and the subgraph image output enters `Save Image`. The subgraph contains the model loaders, prompts, latent creation, LoRA paths, mode switches, sampler, decoder, and output.

There are two useful but different representations in the supplied workflow extraction:

1. **Captured execution/API values**: resolved inputs from an individual generated image. These include a concrete seed, the prompts, selected files, and resolved model-branch values. Treat these as the closest record of one execution.
2. **Saved visual workflow state**: widget defaults and exposed subgraph controls stored with the workflow. These show how the graph is intended to be edited and include default UI values that can be overridden by connected inputs or runtime subgraph values.

A graph screenshot cannot by itself show those distinctions. In particular, a connected input can supersede a widget value, and a captured output can override a subgraph's default widget. This document calls out each relevant difference instead of treating the two representations as identical.

## 2. Outer workflow interface

The high-level subgraph exposes the following inputs:

| Input label | Type | Meaning | Captured/saved state |
|---|---|---|---|
| `positive_prompt` | String | Positive text passed to the positive text encoder | Contains `AzYori` plus the described subject, clothing, action, scene, and lighting |
| `negative_prompt` | String | Negative text passed to the negative text encoder | Common anatomy/quality exclusions in the sample |
| `width` | Integer | Width passed to latent creation | Connected from selector; saved node widget also shows 1024 as a default |
| `height` | Integer | Height passed to latent creation | Connected from selector; saved node widget also shows 1024 as a default |
| `seed` | Integer | Initial-noise seed for KSampler | Captured execution value: `825182469527439` |
| `unet_name` | Combo | Diffusion model file | `anima-base-v1.0.safetensors` |
| `clip_name` | Combo | Text encoder file | `qwen_3_06b_base.safetensors` |
| `vae_name` | Combo | VAE file | `qwen_image_vae.safetensors` |
| `turbo_mode` | Boolean | Shared switch for model path, steps, and CFG | `false` in the captured execution and visual state |
| `turbo_lora` | Combo | LoRA filename exposed to the second LoRA loader | Captured execution: `AzYori.safetensors`; saved visual workflow default: `anima-turbo-lora-v0.2.safetensors` |

The outer `Save Image` node has `filename_prefix = "ComfyUI"`. Its input is the image output of the high-level subgraph. ComfyUI normally appends an incrementing sequence to this prefix, as reflected by the supplied sample naming (`ComfyUI_00006_.png`, etc.).

### Linked dimensions take precedence

The saved visual subgraph's width and height widget values are 1024 × 1024, but the outer `Resolution Selector` is connected to both of those inputs. When a port is linked, the linked selector values are the effective dimensions; the dormant widget value is not the final authority. The extracted selector configuration is 9:16 portrait, 1.0 megapixel, multiple 16. The sample image used in the detailed execution report is 768 × 1360. These facts can coexist: the graph's selector computes width and height, and the screenshot or saved unlinked widget values may display different defaults.

Do not infer that every sample uses 768 × 1360. The supplied outputs include portrait 768 × 1360, landscape 1360 × 768, and square 1024 × 1024 images. Size is a per-run selector/input decision.

## 3. Model and dependency specification

| Graph role | File | Typical ComfyUI directory | Source URL recorded in workflow metadata |
|---|---|---|---|
| Anima diffusion model / UNet | `anima-base-v1.0.safetensors` | `models/diffusion_models/` | [Anima Base UNet](https://huggingface.co/circlestone-labs/Anima/resolve/main/split_files/diffusion_models/anima-base-v1.0.safetensors) |
| Qwen text encoder | `qwen_3_06b_base.safetensors` | `models/text_encoders/` | [Qwen encoder](https://huggingface.co/circlestone-labs/Anima/resolve/main/split_files/text_encoders/qwen_3_06b_base.safetensors) |
| Qwen image VAE | `qwen_image_vae.safetensors` | `models/vae/` | [Qwen VAE](https://huggingface.co/circlestone-labs/Anima/resolve/main/split_files/vae/qwen_image_vae.safetensors) |
| Character adapter | `AzYori.safetensors` | `models/loras/` | Project artifact; no source URL recorded |
| Workflow-template Turbo adapter | `anima-turbo-lora-v0.2.safetensors` | `models/loras/` | [Anima official Turbo LoRA v0.2](https://huggingface.co/circlestone-labs/Anima-Official-LoRAs/resolve/main/anima-turbo-lora-v0.2.safetensors) |

These URLs are the model URLs embedded in the extracted workflow, not a guarantee that a file has not changed or moved. Check the source repository's current terms and compatibility before obtaining model assets. The project contains only the character adapter, not the base model, encoder, VAE, or official Turbo adapter.

The text encoder node is ComfyUI's `CLIPLoader` configured with the Qwen filename, `type = stable_diffusion`, and `device = default`. The node class name does not mean the workflow is using a generic CLIP checkpoint; the selected Qwen file and Anima-compatible loader behavior are what matter.

## 4. Internal node inventory and responsibilities

The analyzed internal graph reports these node classes and counts:

| Node class | Count | Responsibility |
|---|---:|---|
| `UNETLoader` | 1 | Loads Anima Base v1.0 with `weight_dtype = default` |
| `CLIPLoader` | 1 | Loads the Qwen 3 0.6B text encoder |
| `VAELoader` | 1 | Loads the Qwen image VAE |
| `LoraLoaderModelOnly` | 2 | Loads the first adapter and the second branch adapter |
| `CLIPTextEncode` | 2 | Encodes positive and negative prompt strings |
| `ResolutionSelector` | 1 | Calculates width and height from ratio, megapixels, and multiple |
| `EmptyLatentImage` | 1 | Makes batch-1 empty latent at selected dimensions |
| `KSampler` | 1 | Performs text-to-image sampling |
| `VAEDecode` | 1 | Converts sampler latent into an image |
| `SaveImage` | 1 | Writes image output under `ComfyUI` prefix |
| `ComfySwitchNode` | 3 | Selects the model, steps, and CFG values using the same boolean |
| `PrimitiveBoolean` | 1 | Supplies `turbo_mode`, saved as false |
| `PrimitiveInt` | 2 | Stores 30 and 8 step values |
| `PrimitiveFloat` | 2 | Stores CFG 4.0 and 1.0 values |

### Package/version evidence

The extraction identifies the following core node metadata:

| Node class | Package | Version recorded |
|---|---|---|
| `CLIPLoader` | `comfy-core` | 0.11.0 |
| `UNETLoader` | `comfy-core` | 0.11.0 |
| `CLIPTextEncode` | `comfy-core` | 0.3.65 |
| `EmptyLatentImage` | `comfy-core` | 0.3.40 |
| `KSampler` | `comfy-core` | 0.3.40 |
| `VAEDecode` | `comfy-core` | 0.3.40 |
| `VAELoader` | `comfy-core` | 0.3.40 |

The extraction did not identify package/version values for `ComfySwitchNode`, `LoraLoaderModelOnly`, primitive nodes, `ResolutionSelector`, or `SaveImage`. Do not invent an exact extension name or pin a version from this evidence. If recreating the graph, find providers by the required node class/title in the target ComfyUI installation and record the versions that actually work there.

Workflow metadata reports frontend version `1.61.17`, renderer marker `Vue-corrected`, workflow format version `0.4`, and metadata-image/intermediate retention flags enabled. These are historical metadata from the inspected workflow, not an environment lockfile.

## 5. Full connection specification

The graph can be reconstructed by following these logical connections:

```text
Outer ResolutionSelector.width  ──> subgraph.width  ──> EmptyLatentImage.width
Outer ResolutionSelector.height ──> subgraph.height ──> EmptyLatentImage.height
EmptyLatentImage.latent ──────────────────────────────> KSampler.latent_image

UNETLoader ──> first LoRA loader (node 94) ───────────> model switch false input
                             │
                             └──> second LoRA loader (node 83) ──> model switch true input
model switch output ──────────────────────────────────> KSampler.model

CLIPLoader ──> positive CLIPTextEncode ───────────────> KSampler.positive
           └─> negative CLIPTextEncode ───────────────> KSampler.negative

PrimitiveBoolean ──> model switch
                 ├──> step switch (30 false / 8 true) ─> KSampler.steps
                 └──> CFG switch (4.0 false / 1.0 true) > KSampler.cfg

KSampler.latent ──> VAEDecode.samples
VAELoader ────────> VAEDecode.vae
VAEDecode.image ──> subgraph IMAGE output ──> outer SaveImage.images
```

The exact extracted internal node references are:

- Node 78 `UNETLoader` → node 94 `LoraLoaderModelOnly`.
- Node 94 output → node 83 `LoraLoaderModelOnly` and model switch 84's `on_false` input.
- Node 83 output → switch 84's `on_true` input.
- Boolean node 89 → switch nodes 84 (model), 85 (steps), and 87 (CFG).
- Switch 84 → KSampler 76 model; switch 85 → KSampler 76 steps; switch 87 → KSampler 76 CFG.
- CLIP loader 71 → text encoders 75 (negative) and 77 (positive), then to sampler 76.
- Resolution selector 91 → EmptyLatentImage 74 → sampler 76.
- Sampler 76 and VAE loader 72 → decode node 73 → SaveImage 96.

This spells out the execution flow without requiring the raw analysis report or node IDs.

## 6. Mode and LoRA behavior

The boolean is false in the captured execution. The switches are consistent across the model, step, and CFG controls:

| `turbo_mode` | Model switch | LoRA chain | Steps | CFG |
|---|---|---|---:|---:|
| `false` | `on_false` from node 94 | Base Anima → one adapter application | 30 | 4.0 |
| `true` | `on_true` from node 83 | Base Anima → node 94 adapter → node 83 adapter | 8 | 1.0 |

The surprising detail is that the adapter filename in the second loader differs between workflow representations:

- The **saved visual workflow's internal node default** for node 83 is `anima-turbo-lora-v0.2.safetensors` at strength 1.0. Its high-level input is labeled `turbo_lora`, and the embedded metadata points to the official Anima Turbo LoRA file.
- The **captured execution/API values** for the analyzed output resolve the high-level `turbo_lora` input to `AzYori.safetensors`. In that execution, node 83 therefore applies the character LoRA again, making the true branch a two-application AzYori chain.
- The first loader (node 94) is `AzYori.safetensors` at strength 1.0 in both representations.

This is not a minor documentation discrepancy. It changes what Turbo mode actually does. A user loading the visual template with its default dropdown may get official Turbo LoRA + character LoRA, whereas an output generated with the captured subgraph input gets character LoRA twice. Check the high-level `turbo_lora` dropdown before running. The screenshots may show template defaults; the saved output metadata shows the selected runtime value for that output.

The model switch is a selection between model objects, not a strength dial. Two sequential LoRA loader nodes should not be assumed equivalent to one LoRA at twice the strength. If you want a clean comparison of 30/4.0 versus 8/1.0, make the model/LoRA chain identical on both branches. If you want the template's intended Turbo composition, select the official Turbo LoRA explicitly for the second loader and keep AzYori in the first. If you want the exact captured output behavior, select AzYori in both.

## 7. Sampler configuration and seed interpretation

The analyzed sampler has:

| Input | Captured value / source |
|---|---|
| `seed` | `825182469527439` in the resolved execution |
| `steps` | Mode switch; 30 when false, 8 when true |
| `cfg` | Mode switch; 4.0 when false, 1.0 when true |
| `sampler_name` | `euler` |
| `scheduler` | `simple` |
| `denoise` | `1.0` |
| `model` | Model switch 84 |
| `positive` | Positive CLIP encode node 77 |
| `negative` | Negative CLIP encode node 75 |
| `latent_image` | Empty latent node 74 |

The extracted visual node widget separately shows a stored seed value and `control_after_generate = randomize`. These describe the editable UI state, while `825182469527439` is the resolved seed recorded for the selected execution. A randomize-after-generation setting means the widget can advance its visible value after a run. To reproduce a single sample, use the resolved seed embedded in that sample when available, not an unrelated dormant seed value shown in a screenshot.

The graph's denoise value of 1.0 is full text-to-image sampling from the empty latent. This graph does not include an input image or an img2img denoise path.

## 8. Prompt-conditioning details

The positive and negative prompts are separate strings encoded by the same Qwen CLIP loader. The positive prompt in the analyzed output is:

```text
AzYori, 1girl, solo, black hair, blue eyes, hair intakes, sidelocks, short hair with long locks, school uniform, white shirt, sweater vest, pleated skirt, holding guitar, playing guitar, rooftop, rainy evening, reflections, city lights, windblown petals, looking to the side, soft smile, cinematic lighting
```

The negative prompt is:

```text
lowres, blurry, bad anatomy, bad hands, extra fingers, missing fingers, fused fingers, extra arms, extra legs, malformed limbs, duplicate, multiple views, cropped, out of frame, text, watermark, logo, signature, jpeg artifacts
```

These are one example's conditioning, not immutable graph settings. The high-level wrapper exposes both strings as inputs. Prompt words such as `cropped` may conflict with intentionally close framing; remove conflicting terms when making close-up outputs. `hair intakes` is the exact wording in this prompt record; it is prompt text, not a graph control.

## 9. Resolution, latent and image-save details

`ResolutionSelector` is outside the high-level subgraph and sends integer width and height into its inputs. The extracted selector values are:

- aspect ratio: `9:16 (Portrait Widescreen)`
- megapixels: `1.0`
- multiple: `16`

`EmptyLatentImage` consumes those dimensions and has `batch_size = 1`. Its API-extracted literal widget values also show 1024 × 1024, but its width/height inputs are connected from selector 91; the linked selector result is what is active. Treat unconnected widget literals as defaults, not active dimensions.

The sampler latent enters `VAEDecode.samples`; the Qwen image VAE output enters `VAEDecode.vae`. The decoder output becomes the high-level subgraph's single `IMAGE` output. The outer `SaveImage` node receives it with prefix `ComfyUI`. In the workflow metadata, image metadata retention is enabled and intermediate retention is marked true. ComfyUI PNG metadata can therefore provide prompt/workflow values beyond what the simple text sidecars show, though availability can vary by export path.

## 10. Graph screenshots and reading order

![Outer graph](../assets/full%20workflow.png)

![High-level Anima node and inputs](../assets/anima%20high%20level%20node%20with%20input%20prompts.png)

![Expanded internal graph](../assets/internal%20full%20anima%20workflow.png)

![Internal graph, section 1](../assets/internal%20anima%20workflow%20part%201.png)

![Internal graph, section 2](../assets/internal%20anima%20workflow%20part%202.png)

![Internal graph, section 3](../assets/internal%20anima%20workflow%20part%203.png)

![Internal graph, section 4](../assets/internal%20anima%20workflow%20part%204.png)

![Resolution selector](../assets/image%20dimensions%20node.png)

![Save Image node](../assets/output%20image%20save%20node.png)

Read the outer graph first to understand dimensions and file output. Then inspect the wrapper inputs. The expanded graph parts show loaders, prompt encoders, mode switches, sampler, and decoding. The images are visual references; this project does not include an importable workflow JSON.

## 11. Rebuilding the workflow faithfully

1. Install ComfyUI and the providers for the Anima wrapper, `ResolutionSelector`, and `ComfySwitchNode`.
2. Install the three Anima model files and the character LoRA. If you plan to use the visual template's intended Turbo composition, also install the official Turbo LoRA.
3. Create the outer resolution selector with desired aspect ratio, megapixels, and multiple. Link its outputs to the high-level node's width and height ports.
4. Add the `Text to Image (Anima Base v1.0)` wrapper and connect its image output to `Save Image`.
5. Fill positive/negative text, choose model/encoder/VAE filenames, and set seed behavior.
6. Set the first LoRA to `AzYori.safetensors`, strength 1.0.
7. Inspect the second LoRA dropdown. Choose the official Turbo adapter to mirror the visual workflow default, or AzYori to mirror the captured execution. Do not assume the saved default and captured sample agree.
8. Confirm the false preset is 30 steps / CFG 4.0 and true preset is 8 steps / CFG 1.0.
9. Decide whether model-chain changes between branches are intentional. For a pure sampling comparison, keep the model chain identical.
10. Run one fixed-seed sample, check actual dimensions and PNG metadata, then vary prompt or settings.

## 12. Known limits in the specification

The extracted report identifies core versions and many values but does not provide a full ComfyUI environment lock, exact custom-node provider revisions, GPU/software versions, or the importable workflow JSON. The screenshots and extracted graph can therefore explain and guide reconstruction but cannot guarantee binary-identical reproduction. The custom wrapper may be a local subgraph definition available in a user's workflow state rather than a separately installable extension; if absent, recreate it using the internal nodes and exposed inputs described above.
