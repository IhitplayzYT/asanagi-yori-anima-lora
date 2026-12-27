# Troubleshooting and Validation

This guide separates environment, graph, model, prompt, and training problems. Start with the earliest meaningful log error; downstream failures are often symptoms. Keep a known-good baseline and change one cause at a time.

## 1. Startup and model discovery

### The LoRA is missing from the dropdown

1. Confirm `AzYori.safetensors` is under the LoRA directory searched by the ComfyUI instance that is currently running.
2. Check exact spelling and extension. The workflow uses `AzYori.safetensors`.
3. Refresh model discovery or restart ComfyUI.
4. Check the server log for failed scans, permission errors, or safetensors parsing errors.
5. If multiple ComfyUI installations exist, verify which server process and model root the browser UI is connected to.

### A base model loader reports a missing file

Use the workflow specification's model table: diffusion model under `models/diffusion_models/`, Qwen encoder under `models/text_encoders/`, VAE under `models/vae/`, adapters under `models/loras/`. File presence in one install does not imply visibility to another. Re-select the actual filename after refreshing the dropdown.

### A model loads but produces incompatible output or an exception

Confirm that the model, encoder, and VAE are the Anima-compatible files named by the workflow. A generic or similarly named component is not necessarily compatible. Read the first model-load traceback and check the selected architecture before modifying prompt or sampling settings.

## 2. Custom nodes and graph integrity

### Red/missing nodes when loading or rebuilding

The extracted graph uses `ResolutionSelector` and `ComfySwitchNode` in addition to the high-level Anima wrapper. Its package/version extraction did not identify exact providers for these custom node classes. Search the installed node manager or workflow environment for those exact classes, inspect startup import errors, and record the working provider/version. A custom wrapper may be embedded as a subgraph definition rather than installed as a separate node package.

If a provider is unavailable, rebuild using the graph specification:

- One selector creates width and height.
- One model branch uses one character LoRA.
- A second branch uses the first LoRA output plus the selected second LoRA.
- One shared boolean controls model, step, and CFG switches.
- The sampler latent and VAE feed VAE Decode, then Save Image.

### Workflow opens, but dimensions seem wrong

The high-level node's width and height widget defaults can read 1024 × 1024 while selector outputs are connected. A linked port takes its value from the selector. Check the outer ratio/megapixel/multiple and the resolved dimensions in the image or metadata. Do not diagnose from the dormant subgraph widget alone.

### Prompt or model selection appears ignored

The high-level wrapper exposes values into the subgraph; inspect links from wrapper inputs to their internal nodes. The second LoRA input is especially important: the visual template default is the official Turbo adapter, while the analyzed execution resolves it to AzYori. Verify the current dropdown and metadata.

## 3. Sampling and output problems

### Queue succeeds but output is absent or blank

Check this path in order:

1. The chosen mode switch returns a valid model.
2. Positive and negative encoder outputs reach KSampler.
3. `EmptyLatentImage` reaches KSampler's latent input.
4. KSampler produces a latent.
5. VAE Decode receives both the latent and `qwen_image_vae.safetensors`.
6. Decoded image reaches Save Image.
7. Save node prefix and ComfyUI output directory are writable.

### Output dimensions do not match the prompt

Text describes composition, but selector dimensions set the canvas. Use an appropriate aspect ratio and confirm the active dimensions. The sample outputs include portrait, landscape, and square sizes. The selector's megapixel and multiple controls influence final dimensions; the exact rounding algorithm belongs to the selector implementation.

### Character likeness is weak

- Check exact trigger spelling: `AzYori`.
- Confirm Anima Base v1.0 and matching Qwen encoder/VAE are selected.
- Verify first LoRA filename and strength.
- Start with false mode to use one AzYori application, 30 steps, and CFG 4.0.
- Check whether you unintentionally selected another file in the second/Turbo input.
- Use a fixed seed and a simple prompt before adding scene complexity.

### Character stays recognizable but prompt attributes are ignored

Check whether the requested clothing, pose, or location conflicts with prompt terms or has a strong association in training. If the image is too character-heavy, test one adapter application at a time and vary strength gradually. If it is too scene-heavy, simplify the background and foreground details. Compare multiple seeds before deciding that a prompt attribute is unsupported.

### Turbo differs dramatically from Full

This may be expected from the graph. False means one loader, 30 steps, CFG 4.0. True means 8 steps, CFG 1.0 and uses the output of a second loader. The visual workflow default second file is official Anima Turbo LoRA; the captured execution selected AzYori again. Record that selection. For sampler-only comparison, make both branches use the same adapter chain.

### Same prompt creates different images

Check whether seed is randomized after generation, whether the selector dimensions changed, and whether mode, model files, adapter selection, prompt, scheduler, CFG, and steps stayed constant. The execution record may show a resolved seed different from a saved UI widget value. Even fixed-seed runs can vary across hardware/software revisions.

### Anatomy or composition errors

Reduce prompt conflicts and test one pose/action. Verify framing and aspect ratio. Negative prompts are not free: `cropped` can oppose a close-up, while broad anatomy terms may suppress intended poses. Remove only the conflicting negative term and compare with other settings fixed.

### Save names or PNG metadata differ

The outer save node uses `filename_prefix = ComfyUI`; numbered sample filenames are expected. Metadata retention is enabled in the inspected workflow, but other export/save steps can strip PNG metadata. The `.txt` sidecars record positive/negative prompts only, so inspect PNG metadata for seed and other settings when available.

## 4. Training startup and execution

### Config fails to parse or has unknown settings

The TOML depends on the trainer's supported schema. Confirm trainer revision and the Anima-specific `networks.lora_anima` module. Some arguments, including Qwen VAE, cache, compile, and flow-sampling settings, are implementation-specific. Resolve the earliest unknown-key or import error rather than deleting options speculatively.

### Model or dataset path fails

Replace machine-specific paths in a working copy. Check file permissions, readable model files, writable output/log directories, and that the intended dataset directory is used. Do not treat the supplied absolute paths as portable.

### Dataset count is unexpectedly low

Check trainer scan output, image readability, `.txt` caption extension, exact image/caption basenames, and bucket constraints. Verify that the dataset root contains only intended files. When `bucket_no_upscale` is true, smaller images are not enlarged; trainer filtering/assignment behavior should be inspected in logs.

### Caption edits do not affect a run

Both latents and text encoder outputs are cached to disk. Stale caches can cause changed captions or images to appear unused. Follow the trainer's supported cache invalidation steps after changing source data or the relevant model/preprocessing configuration.

### Out of memory

Check which phase failed: base model load, VAE/text cache, compilation, or training step. Gradient checkpointing is enabled, but CPU offload options are false and BF16/full BF16 is enabled. Hardware and trainer support determine usable options. Preserve the original config, change one trainer-supported memory option, and run a short validation before a long run.

### BF16 or compile error

Confirm the target GPU, PyTorch/CUDA stack, and trainer support the selected BF16 path. Compilation uses Inductor and can fail on graph capture or unsupported operations. Determine whether failure is compile-specific from the first traceback; if the trainer supports a non-compiled diagnostic run, use it only as an isolated check and record that it is a changed configuration.

### Loss spikes or loss decreases without good images

Step-level loss is noisy in the supplied dashboard. One spike is not enough to diagnose a failure. Compare smoothed/per-epoch trend and generated validation images. Falling loss is not a guarantee of identity or prompt controllability. Look for overfit signs: repeated outfit/pose, reduced variation, or identity weakening when changing scene attributes. Compare intermediate checkpoints if available.

## 5. Validation protocol

For inference, use a fixed prompt and seed, then vary one factor at a time. Record the model files and revisions, aspect ratio/dimensions, prompt and negative prompt, seed, mode, second LoRA choice, strength, sampler, scheduler, steps, CFG, and output filename.

For training, record trainer revision, hardware/software, dataset scan counts, caption/cache state, full config copy, logs, and selected checkpoint. Use several fixed prompts that test identity, clothing variation, pose, framing, and background. Review several seeds because one image can be atypical.

The included dashboard and output images are qualitative evidence from one completed run. This repository does not contain a held-out evaluation set or numeric identity benchmark.
