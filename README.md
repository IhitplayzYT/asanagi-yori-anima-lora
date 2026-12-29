# Asanagi Yori Anima LoRA

A character LoRA for **Asanagi Yori** from *Whisper Me a Love Song*, trained for the Anima Base v1.0 image model and exercised in ComfyUI. This repository collects the trained adapter, its training configuration and dashboard, a documented ComfyUI generation workflow, and example outputs.

> The adapter is model-specific. Use it with the Anima Base v1.0 model family and the matching text encoder and VAE setup. It is not a standalone checkpoint.

## What is here

- `AzYori.safetensors` — trained LoRA weights
- `training/loraforge_conf.toml` — the recorded training settings. Edit path fields for your own environment before training.
- `training/training dashboard.png` and `training/metrics.png` — run status and loss/learning-rate plots.
- `assets/` — overview and close-up screenshots of the ComfyUI graph. Workflow-analysis findings are restated in the docs; readers do not need a separate analysis report.
- `outputs/` — selected generated images with matching positive/negative prompt sidecars.
- `docs/README.md` — documentation index. The focused specifications are listed there.

## Quick start

1. Install ComfyUI and the model files listed in [Model files](docs/workflow-specification.md#3-model-and-dependency-specification).
2. Put `AzYori.safetensors` in ComfyUI's LoRA model folder, usually `models/loras/`.
3. Load or recreate the graph using the [workflow specification](docs/workflow-specification.md). Set the custom node's `turbo_mode` to `false` for the shown full-step configuration.
4. Enter a scene prompt beginning with the trigger token `AzYori`, queue the graph, and inspect the saved PNG and its metadata.

Example prompt:

```text
AzYori, 1girl, solo, black hair, blue eyes, short hair with long locks, school uniform, holding guitar, rooftop at dusk, looking at viewer, gentle smile
```

The prompt is an example, not a required template. Describe clothing, pose, scene, framing, and lighting explicitly when you want to vary them. A shared negative prompt used by the samples is shown in the guide.

## Workflow at a glance

The top-level graph exposes positive and negative prompt text, width and height, seed, model selectors, and a Turbo-mode toggle. Its central **Text to Image (Anima Base v1.0)** node expands into the detailed graph shown below. Resolution is supplied by a selector, the sampler creates a latent image, and VAE Decode converts the sampled latent to an image for saving.

![ComfyUI full workflow overview](assets/full%20workflow.png)

![Expanded Anima workflow](assets/internal%20full%20anima%20workflow.png)

The LoRA switch has two presets. With `turbo_mode = false` (the state recorded in the analyzed run), the graph selects 30 steps and CFG 4.0. With `turbo_mode = true`, it selects 8 steps and CFG 1.0. Both presets use the same sampler node and the same seed input. The exact wiring and a caveat about the adapter path are covered in the guide.

## Training snapshot

The recorded run completed 10 epochs and 3,200 steps, with an average loss shown as 0.09799 in the dashboard. Training was configured as a rank-32, alpha-32, UNet-only LoRA with batch size 1 and AdamW8bit.

![Training run dashboard with the local data path removed](docs/training-dashboard-redacted.png)

![Training loss by step and epoch](training/metrics.png)

## Example generations

Outputs cover different framing, clothing, settings, and lighting. Each PNG has a same-numbered `.txt` sidecar containing its positive prompt, a separator, and its negative prompt. The sidecars are useful for understanding the examples and can be copied into the workflow prompt fields.

![Rooftop guitar sample](outputs/ComfyUI_00006_.png)

![Kimono station sample](outputs/ComfyUI_00008_.png)

![Portrait sample](outputs/ComfyUI_00036_.png)

![Hoodie sample](outputs/ComfyUI_00054_.png)

## Documentation

Use the [documentation index](docs/README.md) to navigate the [workflow specification](docs/workflow-specification.md), [generation guide](docs/generation-guide.md), [training specification](docs/training-specification.md), and [troubleshooting reference](docs/troubleshooting.md).

## Project layout

```text
.
├── AzYori.safetensors
├── README.md
├── assets/
│   └── ComfyUI workflow screenshots
├── docs/
│   ├── README.md
│   ├── workflow-specification.md
│   ├── generation-guide.md
│   ├── training-specification.md
│   └── troubleshooting.md
├── outputs/
│   ├── generated PNG samples
│   └── matching prompt sidecars
└── training/
    ├── loraforge_conf.toml
    ├── metrics.png
    └── training dashboard.png
```

## Notes
- Generated examples are samples from this specific setup. Output quality and character consistency vary with prompt, seed, resolution, model revision, node versions, and LoRA strength.
- The project does not include the base model, text encoder, VAE, or ComfyUI installation. Obtain those separately and follow their respective licenses and usage terms.

## Installation and setup

### Inference with ComfyUI

1. Set up a ComfyUI installation with support for Anima Base v1.0 and the custom node types used by the workflow wrapper.
2. Install `anima-base-v1.0.safetensors` under `models/diffusion_models/`, `qwen_3_06b_base.safetensors` under `models/text_encoders/`, and `qwen_image_vae.safetensors` under `models/vae/`.
3. Put `AzYori.safetensors` under `models/loras/` and refresh the model list or restart ComfyUI.
4. Rebuild the graph using the screenshots and [workflow specification](docs/workflow-specification.md). The screenshots are not importable workflow JSON.
5. Confirm the loaders resolve the model files and the LoRA node selects `AzYori.safetensors`. Start from LoRA strength `1.0` and `turbo_mode = false`.

The base model, text encoder, VAE, ComfyUI, and the custom-node package are separate prerequisites. Their licenses and compatible versions must be checked independently. The project does not include a full environment lockfile.

### Training setup

`training/loraforge_conf.toml` records the training run, but its model and dataset locations were tied to the original machine. Set each path field to a valid location in your environment before using it. The training stack must provide the Anima-specific `networks.lora_anima` module and support the configured Qwen components. See [Training run and configuration](docs/training-specification.md) for field explanations and run context.

## Core configuration reference

### Generation

| Parameter | Recorded baseline |
|---|---|
| Base / encoder / VAE | Anima Base v1.0 / Qwen 3 0.6B base / Qwen image VAE |
| Character adapter | `AzYori.safetensors`, strength 1.0 |
| Trigger token | `AzYori` |
| Full-step mode | 30 steps, CFG 4.0 |
| Turbo mode | 8 steps, CFG 1.0 |
| Sampler / scheduler | Euler / simple |
| Denoise / latent batch | 1.0 / 1 |
| Dimensions | Set via Resolution Selector; use dimensions compatible with its multiple setting |

The analyzed graph applies the adapter once on the false/full-step path and twice on the true/Turbo path. This is a property of the recorded wiring; inspect the chain if rebuilding or changing it. Full switch and graph details are in the guide.

### Training

| Parameter | Recorded value |
|---|---|
| Network | Anima LoRA, rank 32, alpha 32, dropout 0 |
| Trainable weights | UNet only |
| Duration | 10 epochs, 3,200 steps |
| Optimizer / learning rate | AdamW8bit / `1e-4` |
| Schedule | Cosine, no warmup |
| Batch / accumulation | 1 / 1 |
| Precision | BF16 training; FP16 safetensors output |
| Buckets | Enabled; no upscale; 512–2048 bounds, step 16 |
| Augmentations | Color, flip, and random crop disabled |

These values describe the completed run and are not universal recommendations. The complete configuration inventory, including cache, compile, timestep, loss, caption, and logging settings, is documented in the [training reference](docs/training-specification.md).

## Quick debugging

- **LoRA not listed:** confirm the active ComfyUI model root, exact filename, and refresh/restart the model list.
- **Missing model:** check the filename and model folder against the table in the guide.
- **Missing graph nodes:** install the package that supplies the Anima wrapper, `ResolutionSelector`, and `ComfySwitchNode`; restart and verify the graph connections.
- **Weak character likeness:** check the `AzYori` trigger token, base model compatibility, adapter strength, and whether the Turbo branch applies the adapter twice.
- **Different results between runs:** hold seed, prompt, dimensions, mode, sampler, model revisions, and adapter strength constant.
- **Training config fails:** update local path values and confirm trainer, BF16, and compile support on the target environment.

The [troubleshooting guide](docs/troubleshooting.md) expands each case with checks and likely causes.

## Detailed workflow reference

![Workflow high-level node](assets/anima%20high%20level%20node%20with%20input%20prompts.png)

![Internal workflow part 1](assets/internal%20anima%20workflow%20part%201.png)

![Internal workflow part 2](assets/internal%20anima%20workflow%20part%202.png)

![Internal workflow part 3](assets/internal%20anima%20workflow%20part%203.png)

![Internal workflow part 4](assets/internal%20anima%20workflow%20part%204.png)

![Resolution selector details](assets/image%20dimensions%20node.png)

![Output save node details](assets/output%20image%20save%20node.png)

The full graph is a text-to-image pipeline. The outer resolution selector returns width and height to the Anima wrapper, and the wrapper returns an image to the save node. Internally, the selector dimensions create an empty latent; the Qwen encoder feeds separate positive and negative text-encode nodes; the Anima UNet passes through the LoRA selection path; and model, conditioning, and latent enter KSampler. The sampler's latent passes to VAE Decode with the Qwen image VAE, then the decoded image is saved.

| Stage | Recorded value or connection | Why it matters |
|---|---|---|
| Resolution | 1.0 MP target, multiple 16; analyzed run is 9:16 | Produces width/height and constrains dimensions. Screenshot and run values differ, so select the intended ratio per run. |
| Empty latent | batch size 1 | Sets the output canvas and generation count. |
| Model | Anima Base v1.0, default weight dtype | Provides the base denoising model the LoRA modifies. |
| Text conditioning | Qwen 3 0.6B base; one positive and one negative encoder | Conditions sampling with the two prompt strings. |
| Adapter | AzYori, model strength 1.0 | Adds the learned character behavior to the UNet. |
| Sampler | Euler, simple scheduler, denoise 1.0 | Runs full text-to-image sampling from empty latent. |
| Decode/save | Qwen image VAE → Save Image | Converts final latent to pixels and writes the PNG. |

One boolean controls three switches: model branch, steps, and CFG. False selects node 94's one-LoRA output, 30 steps, and CFG 4.0. True selects node 83, which applies AzYori a second time after node 94, plus 8 steps and CFG 1.0. Thus the observed presets differ in both sampling values and adapter application count. If experimenting with Turbo, keep this distinction in mind. The expanded explanation and a rebuild checklist are in the [workflow walkthrough](docs/workflow-specification.md#5-full-connection-specification).

### Prompt structure and control

Use `AzYori` as the trigger, then distinguish identity traits from attributes that should change per image. A practical sequence is subject/identity, outfit, pose/action, setting, framing, and lighting. The LoRA does not force an exact look for every prompt; it provides a learned association that competes with the base model and text conditioning.

The common negative prompt in the output sidecars is:

```text
lowres, blurry, bad anatomy, bad hands, extra fingers, missing fingers, fused fingers, extra arms, extra legs, malformed limbs, duplicate, multiple views, cropped, out of frame, text, watermark, logo, signature, jpeg artifacts
```

For close-ups, `cropped` can conflict with the requested framing. Edit the negative prompt for the intended composition rather than treating it as mandatory. For comparisons, fix seed, resolution, prompt, sampler, model files, mode, and adapter chain, then alter one variable at a time.

## Full training settings record

The authoritative values are in `training/loraforge_conf.toml`. This table includes every config key; local absolute paths are described by their role rather than copied into the docs.

| Key | Value | Key | Value |
|---|---|---|---|
| `pretrained_model_name_or_path` | local Anima Base v1.0 file | `qwen3` | local Qwen 3 0.6B base file |
| `vae` | local Qwen image VAE file | `train_data_dir` | local training set directory |
| `prior_loss_weight` | 1 | `resolution` | `768,768` |
| `enable_bucket` | true | `bucket_reso_steps` | 16 |
| `bucket_no_upscale` | true | `min_bucket_reso` | 512 |
| `max_bucket_reso` | 2048 | `caption_extension` | `.txt` |
| `shuffle_caption` | false | `keep_tokens` | 0 |
| `qwen3_max_token_length` | 512 | `t5_max_token_length` | 512 |
| `color_aug` | false | `flip_aug` | false |
| `random_crop` | false | `network_module` | `networks.lora_anima` |
| `network_dim` | 32 | `network_alpha` | 32 |
| `network_dropout` | 0 | `network_train_unet_only` | true |
| `network_train_text_encoder_only` | false | `max_train_epochs` | 10 |
| `train_batch_size` | 1 | `gradient_accumulation_steps` | 1 |
| `seed` | 1337 | `optimizer_type` | AdamW8bit |
| `learning_rate` | 0.0001 | `lr_scheduler` | cosine |
| `lr_warmup_steps` | 0 | `max_grad_norm` | 1 |
| `timestep_sampling` | sigmoid | `sigmoid_scale` | 1.0 |
| `discrete_flow_shift` | 1.0 | `weighting_scheme` | uniform |
| `loss_type` | l2 | `output_name` | AzYori |
| `output_dir` | local output directory | `save_model_as` | safetensors |
| `save_precision` | fp16 | `save_every_n_epochs` | 2 |
| `save_state` | false | `log_with` | tensorboard |
| `logging_dir` | `./logs` | `cache_latents` | true |
| `cache_latents_to_disk` | true | `cache_text_encoder_outputs` | true |
| `cache_text_encoder_outputs_to_disk` | true | `qwen_image_vae_2d` | true |
| `vae_disable_cache` | false | `gradient_checkpointing` | true |
| `cpu_offload_checkpointing` | false | `unsloth_offload_checkpointing` | false |
| `split_attn` | false | `persistent_data_loader_workers` | false |
| `cuda_allow_tf32` | false | `cuda_cudnn_benchmark` | false |
| `compile` | true | `compile_mode` | default |
| `compile_backend` | inductor | `compile_fullgraph` | false |
| `compile_cache_size_limit` | 64 | `ddp_gradient_as_bucket_view` | false |
| `mixed_precision` | bf16 | `full_bf16` | true |
| `full_fp16` | false | `compile_dynamic` | auto |
| `max_data_loader_n_workers` | 0 |  |  |

The dashboard records 3,200 steps over 10 epochs (320 steps per epoch in that completed run), batch size 1, 1.29 seconds per iteration, about 1 hour 9 minutes elapsed, three compiled graphs, and average loss 0.09799. The per-epoch average decreases overall from roughly 0.114 to roughly 0.098. Loss has noisy step-level spikes and a small mid-run rise; inspect generated validation samples as well as this scalar metric.

`resolution` is a base target, not a promise that all training tensors are square when bucket mode is enabled. Cache settings can make caption/image edits appear ignored until the relevant cached outputs are invalidated using the trainer's procedure. BF16 compute and FP16 checkpoint serialization serve different purposes. Compilation and hardware support can affect whether these exact options work on another machine. See the [complete config field reference](docs/training-specification.md#3-complete-key-by-key-configuration-reference) for explanations of the less common keys and their interactions.

## Setup, validation, and debugging checklist

### First inference run

1. Install a compatible ComfyUI version and the node provider for the Anima wrapper, resolution selector, and switch node.
2. Place base model, Qwen text encoder, Qwen VAE, and LoRA in the role-specific folders listed in [Model files](docs/workflow-specification.md#3-model-and-dependency-specification).
3. Restart or refresh model discovery and make sure all loader dropdowns resolve.
4. Set the prompt, negative prompt, a fixed seed, and a reasonable ratio. Start with `turbo_mode = false`, 30 steps, CFG 4.0, and adapter strength 1.0.
5. Run one image and confirm sampler → VAE Decode → Save Image behavior before making prompt changes.
6. Change a single prompt detail or sampler option at a time and keep a record of seed and settings.

### First retraining check

1. Make a working copy of the TOML and replace the base model, encoder, VAE, input directory, and output directory paths for your environment.
2. Validate image/caption pairing and that captions use the exact `.txt` suffix and `AzYori` token.
3. Confirm trainer support for `networks.lora_anima`, Qwen VAE handling, BF16, and compile backend settings.
4. Start a short or otherwise low-cost validation run if the trainer permits it; inspect dataset counts and the first error in logs.
5. Only after environment checks pass, run the full 10-epoch setup and compare saved checkpoints with a consistent validation prompt set.

### Symptom triage

| Symptom | Diagnose |
|---|---|
| Missing LoRA or model | Active ComfyUI root, filename exactness, model folder, refresh state |
| Red nodes after loading graph | Provider for each custom node, startup import errors, class names |
| Blank or failed output | Model switch output, latent connection, VAE connection, save input |
| Weak likeness | Trigger spelling, correct Anima base, one vs two loader path, strength |
| Same outfit dominates | Caption/identity entanglement, conflicting prompt, adapter count and strength |
| Different generations | Seed control plus model, dimensions, prompt, mode, scheduler, and runtime versions |
| Training config parser error | Trainer version, unknown key support, Anima module availability |
| OOM or compile failure | GPU/precision support, first compile traceback, trainer-supported memory options |
| Dataset count unexpectedly low | Caption extension, invalid images, pair discovery, bucket filtering/logs |
| Caption edits do not affect training | Cached text outputs and the trainer's cache invalidation procedure |
| Lower loss but poorer image | Overfit/controllability; compare validation images and checkpoints |

For each issue, capture the first useful log error and change one cause at a time. Expanded diagnostic steps are in the guide's [decision table](docs/troubleshooting.md#5-validation-protocol).
## Exact graph behavior and recorded execution details

The graph is not just a generic text-to-image chain. The captured run has one Anima UNet, one Qwen encoder feeding two text encoders, a selector-driven empty latent, two LoRA loader nodes, three mode switches, one sampler, one VAE decoder, and an outer save node.

```text
Selector width/height ──> Empty Latent ───────────────────┐
Qwen encoder ──> positive and negative conditioning ──────┤
Anima UNet ──> AzYori LoRA ──> selected model branch ─────┤
shared boolean ──> model / steps / CFG switches ───────────┤
                                                          v
                                                       KSampler
                                                          │
Qwen image VAE ─────────────────────────────────────────> VAE Decode
                                                          │
                                                          v
                                                     Save Image
```

| Control | `turbo_mode = false` | `turbo_mode = true` |
|---|---|---|
| Model switch | First LoRA output: Anima + AzYori once | Second loader output: first loader plus another LoRA |
| Steps | 30 | 8 |
| CFG | 4.0 | 1.0 |
| Second adapter in captured execution | Not selected | AzYori again, so two AzYori applications total |
| Second adapter in saved visual template | Not selected | `anima-turbo-lora-v0.2.safetensors` is the visual default |

That last two-row difference is essential. The reusable visual workflow has a high-level `turbo_lora` input whose saved default is the official Anima Turbo LoRA. The captured execution used `AzYori.safetensors` for that same input. Therefore, the same graph's true branch can mean **AzYori + official Turbo LoRA** or **AzYori + AzYori again**, depending on the current dropdown/runtime input. Check it before queueing. The sample execution records the latter. This is explained with all node links in the [workflow specification](docs/workflow-specification.md#6-mode-and-lora-behavior).

Other saved-widget values should be read with the same care. The internal width/height widgets show 1024 × 1024, but they are linked to the outer selector; the selector's 9:16, 1.0 MP, multiple-16 values drive the actual dimensions. The sample image analyzed from this execution is 768 × 1360. Likewise, the captured resolved KSampler seed is `825182469527439`, while the saved visual widget can show a separate seed and randomize-after-generate state. Connected/runtime values describe an execution; dormant UI defaults describe editable state.

### Model and node compatibility record

The workflow records Anima Base v1.0, `qwen_3_06b_base.safetensors`, and `qwen_image_vae.safetensors`. It also records a model-source URL for each base component and the official Turbo adapter in the [workflow specification](docs/workflow-specification.md#3-model-and-dependency-specification). The project only includes the AzYori adapter.

Core node metadata in the extracted workflow identifies `CLIPLoader` and `UNETLoader` as `comfy-core` 0.11.0; `CLIPTextEncode` as 0.3.65; and `EmptyLatentImage`, `KSampler`, `VAEDecode`, and `VAELoader` as 0.3.40. The extraction does not identify exact provider/version metadata for the Anima wrapper, `ResolutionSelector`, or `ComfySwitchNode`. The workflow metadata also records frontend version 1.61.17 and format version 0.4. These values describe the inspected workflow and do not constitute an install lockfile.

## Training run in context

The configuration uses a rank-32/alpha-32 `networks.lora_anima` adapter and trains the UNet only. It sets a 768 × 768 base resolution with aspect buckets enabled, 16-pixel bucket steps, no upscaling, and 512–2048 bucket bounds. Captions use `.txt`, remain in order, and have configured max lengths of 512 for Qwen and T5. Color, flip, and random-crop augmentation are off.

Optimization is AdamW8bit at `1e-4`, cosine decay without warmup, gradient clipping at 1, sigmoid timestep sampling with scale 1, discrete flow shift 1, uniform weighting, and L2 loss. Batch and accumulation are both 1. Training uses BF16 options, latent and text-output disk caches, gradient checkpointing, and Inductor compilation. The safetensors save precision is FP16, saves are requested every two epochs, state save is off, and TensorBoard is selected with `./logs` relative to the process working directory.

The dashboard reports completion at 10 epochs and 3,200 steps, 1:09:36 elapsed, 1.29 seconds per iteration, three compiled graphs, and average loss 0.09799. Per-epoch loss trends down overall but has a small rise around epochs 7–8; step loss contains spikes. Those metrics document optimization, not identity quality. The [training specification](docs/training-specification.md) explains every TOML field and the interactions that matter when retraining.

The TOML contains machine-local absolute model/data/output paths. They must be replaced in a working copy; they are not portable values. The exact training code revision, GPU/software stack, and source dataset are not in the project, so these settings alone cannot reproduce weights bit-for-bit.

## Outputs as evidence

Output PNGs are paired by basename with `.txt` files. A sidecar contains the positive prompt, separator, then negative prompt. The output set deliberately spans portrait, landscape, and square images, different clothes, locations, poses, and face crops. Some sidecars repeat prompt text; filenames alone do not establish whether a rerun changed seed or another widget. When reproducibility matters, inspect embedded PNG metadata and record the resolved seed, dimensions, model selections, and second Turbo LoRA.

The images show what this adapter and workflow produced in selected runs. They do not establish a benchmark, a guaranteed prompt response, or a full model package. The original training data and caption utility are excluded; generated outputs are not substitutes for those source inputs.

## Documentation map

- [Documentation index](docs/README.md) — reading paths and file boundaries.
- [Workflow specification](docs/workflow-specification.md) — exact graph interface, node connections, branch behavior, metadata, and rebuild checklist.
- [Generation guide](docs/generation-guide.md) — first run, prompt construction, sample prompts, controlled testing, and output interpretation.
- [Training specification](docs/training-specification.md) — each configuration key, dashboard, caches, precision, buckets, and data-review process.
- [Troubleshooting and validation](docs/troubleshooting.md) — ComfyUI/model issues, training failures, symptom triage, and validation checklist.

## Checkout on
## Check out on Github and Civitai
[Hugging Face](https://huggingface.co/Ihitplayzyt/asanagi-yori-anima-lora)
[Civitai](https://civitai.com/models/3098069/yori-asanagi-or-whisper-me-a-love-song)
