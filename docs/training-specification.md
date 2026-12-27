# Training Run Specification

This file translates the complete `training/loraforge_conf.toml` into an auditable description of the Anima character-LoRA run. It records what the configuration says, how groups of options interact, what the dashboard reports, and which parts are not enough to reproduce the run exactly. No training-image content is reproduced here.

## 1. Training objective and produced artifact

The run trains a character adapter named **AzYori** for **Anima Base v1.0**. The configured network module is `networks.lora_anima`, and training targets the UNet only. The output is saved in safetensors format, with the configured checkpoint save precision set to FP16. The resulting inference artifact in the project is `AzYori.safetensors` (91,859,096 bytes, approximately 91.9 MB decimal).

A LoRA is an adapter applied to a compatible base model; it is not a standalone diffusion model. Inference requires the matching Anima Base model, Qwen text encoder, Qwen image VAE, and ComfyUI workflow described in [workflow specification](workflow-specification.md).

## 2. Recorded run summary

| Run property | Value from config/dashboard |
|---|---|
| Base diffusion model | Anima Base v1.0 |
| Text encoder | Qwen 3 0.6B base |
| VAE | Qwen image VAE |
| LoRA module | `networks.lora_anima` |
| Trainable component | UNet only |
| Network dimension/rank | 32 |
| Network alpha | 32 |
| Network dropout | 0 |
| Epochs | 10 of 10 completed |
| Optimizer steps | 3,200 of 3,200 completed |
| Steps per epoch shown by run | 320 |
| Batch size | 1 |
| Gradient accumulation | 1 |
| Optimizer | AdamW8bit |
| Learning rate | 0.0001 with cosine schedule, zero warmup |
| Objective | L2 loss with uniform weighting |
| Training precision | BF16 mixed precision; `full_bf16 = true` |
| Save format/precision | safetensors / FP16 |
| Seed | 1337 |
| Average loss shown | 0.09799 |
| Elapsed time shown | 1:09:36 |
| Average speed shown | 1.29 s/it |
| Compiled graphs shown | 3 |

The dashboard is a record of one finished run, not a recommendation that these values will be best for another dataset, hardware setup, or trainer version.

![Training dashboard with machine-specific path removed](training-dashboard-redacted.png)

![Training metrics](../training/metrics.png)

## 3. Complete key-by-key configuration reference

The table below accounts for all keys in the shipped TOML. Machine-local file locations are described by purpose; no local path is copied into these docs.

| Key | Recorded value | Meaning and caveats |
|---|---|---|
| `pretrained_model_name_or_path` | Anima Base v1.0 file | Base diffusion weights. Must point to the trainer-compatible Anima checkpoint. |
| `qwen3` | Qwen 3 0.6B base file | Encoder used in the text-conditioning/training path. |
| `vae` | Qwen image VAE file | VAE used for image-to-latent preparation. |
| `train_data_dir` | Local training directory | Root of the training image/caption set. The actual source set is not included. |
| `prior_loss_weight` | `1` | Prior-loss parameter forwarded to the trainer. The trainer's implementation determines its exact effect. |
| `resolution` | `"768,768"` | Base resolution target. Bucket mode changes actual per-image bucket size. |
| `enable_bucket` | `true` | Allows aspect-ratio-aware dimensions rather than forcing every image into one shape. |
| `bucket_reso_steps` | `16` | Bucket resolution granularity. |
| `bucket_no_upscale` | `true` | Avoids upscaling images to fill bucket dimensions. |
| `min_bucket_reso` | `512` | Minimum bucket bound. |
| `max_bucket_reso` | `2048` | Maximum bucket bound. |
| `caption_extension` | `.txt` | Extension used to locate captions paired with training images. |
| `shuffle_caption` | `false` | Caption token order remains as stored. |
| `keep_tokens` | `0` | No leading tokens are reserved from shuffling; shuffle itself is disabled. |
| `qwen3_max_token_length` | `512` | Maximum configured Qwen token length. |
| `t5_max_token_length` | `512` | Maximum configured T5 token length for trainer paths that use T5. |
| `color_aug` | `false` | Color augmentation disabled. |
| `flip_aug` | `false` | Flip augmentation disabled. |
| `random_crop` | `false` | Random crop augmentation disabled. |
| `network_module` | `networks.lora_anima` | Anima-specific adapter implementation; must be present in the trainer checkout. |
| `network_dim` | `32` | LoRA rank/dimension. This is a capacity and parameter-count choice. |
| `network_alpha` | `32` | Adapter scaling parameter. Here it equals dimension. |
| `network_dropout` | `0` | No adapter dropout. |
| `network_train_unet_only` | `true` | Trains UNet adapter weights. |
| `network_train_text_encoder_only` | `false` | Does not select text-encoder-only adapter training. |
| `max_train_epochs` | `10` | Epoch target; dashboard reports completion. |
| `train_batch_size` | `1` | One item per training batch per process/device. |
| `gradient_accumulation_steps` | `1` | One batch per optimizer update; no extra accumulation. |
| `seed` | `1337` | Training RNG seed. Determinism still depends on software, hardware, and kernels. |
| `optimizer_type` | `AdamW8bit` | Optimizer selection, if supported by the trainer build. |
| `learning_rate` | `0.0001` | Configured base learning rate. |
| `lr_scheduler` | `cosine` | Cosine learning-rate schedule. |
| `lr_warmup_steps` | `0` | No warmup phase. |
| `max_grad_norm` | `1` | Gradient norm clipping limit. |
| `timestep_sampling` | `sigmoid` | Timestep sampling strategy for the Anima training implementation. |
| `sigmoid_scale` | `1.0` | Scale used with sigmoid timestep sampling. |
| `discrete_flow_shift` | `1.0` | Shift parameter for the discrete flow schedule. Keep aligned with model/trainer expectations. |
| `weighting_scheme` | `uniform` | Uniform loss weighting. |
| `loss_type` | `l2` | L2 objective. |
| `output_name` | `AzYori` | Output basename. |
| `output_dir` | Local output directory | Must be writable; set it to the intended checkpoint destination. |
| `save_model_as` | `safetensors` | Save container format. |
| `save_precision` | `fp16` | Precision used to serialize saved weights; distinct from training precision. |
| `save_every_n_epochs` | `2` | Request a save every two epochs. Exact file naming/retention is trainer-defined. |
| `save_state` | `false` | Do not save resumable optimizer/trainer state through this option. |
| `log_with` | `tensorboard` | Logging backend. |
| `logging_dir` | `./logs` | Relative to the trainer process working directory. |
| `cache_latents` | `true` | Cache VAE-encoded image latents. |
| `cache_latents_to_disk` | `true` | Persist latent cache to disk. Requires writable capacity. |
| `cache_text_encoder_outputs` | `true` | Cache encoded captions. |
| `cache_text_encoder_outputs_to_disk` | `true` | Persist encoded-caption cache to disk. |
| `qwen_image_vae_2d` | `true` | Enable Qwen image VAE 2D handling required by this training path. |
| `vae_disable_cache` | `false` | VAE cache is not disabled. |
| `gradient_checkpointing` | `true` | Recomputes activations to reduce memory use, increasing compute work. |
| `cpu_offload_checkpointing` | `false` | CPU offload for checkpointing disabled. |
| `unsloth_offload_checkpointing` | `false` | Unsloth-specific checkpoint offload disabled. |
| `split_attn` | `false` | Split attention disabled. |
| `persistent_data_loader_workers` | `false` | Workers are not kept persistent across epochs. |
| `cuda_allow_tf32` | `false` | TF32 CUDA math disabled. |
| `cuda_cudnn_benchmark` | `false` | cuDNN benchmark autotuning disabled. |
| `compile` | `true` | Compilation enabled. First-run compilation contributes setup time. |
| `compile_mode` | `default` | Default compiler mode. |
| `compile_backend` | `inductor` | PyTorch Inductor backend. |
| `compile_fullgraph` | `false` | Full-graph capture is not required. |
| `compile_cache_size_limit` | `64` | Compiler cache size limit setting. |
| `ddp_gradient_as_bucket_view` | `false` | Distributed gradient bucket view optimization disabled. |
| `mixed_precision` | `bf16` | Mixed-precision compute mode. Requires stack and hardware support. |
| `full_bf16` | `true` | Trainer's full-BF16 option enabled. |
| `full_fp16` | `false` | Full-FP16 training mode disabled. |
| `compile_dynamic` | `auto` | Dynamic-shape compilation choice left to automatic behavior. |
| `max_data_loader_n_workers` | `0` | No data-loader worker subprocesses. |

## 4. How the parameter groups fit together

### Model, captions and image preparation

The model path, Qwen encoder path, VAE path, and dataset path must all be valid before training starts. The caption suffix is `.txt`; an image without a discoverable matching caption may be skipped or handled differently depending on trainer behavior. The exact source directory is machine-specific and omitted. The training dataset is not needed for inference.

`resolution = "768,768"` is used with bucket mode. It should not be read as a command to distort every image to a square. Bucket configuration permits aspect-ratio grouping, uses a 16-pixel step, has 512/2048 bounds, and forbids upscaling. The training implementation determines exact bucket assignment and any cropping/rounding. Since `random_crop`, `flip_aug`, and `color_aug` are false, no stochastic transform of those types is requested by this config.

Caption shuffle is false, so token order remains intact. `keep_tokens = 0` therefore has no active preservation role in this run. Both Qwen and T5 max lengths are set to 512; actual truncation depends on each text path in the trainer.

### Adapter capacity and trainable component

`network_module = networks.lora_anima` selects the model-specific LoRA implementation. `network_dim = 32` is the adapter rank/capacity and `network_alpha = 32` sets its scaling. Rank is not an image dimension. A larger rank typically changes parameter count, file size, and capacity, but the quality tradeoff depends on the training data and implementation. `network_dropout = 0` disables adapter dropout.

The flags select UNet-only training. This is consistent with the inference graph, which applies the LoRA to the UNet/model path and uses the Qwen encoder for conditioning. It does not imply the text encoder file can be omitted from inference.

### Optimization and schedule

The run uses AdamW8bit at `1e-4`, cosine schedule, no warmup, and gradient clipping at 1. `timestep_sampling = sigmoid`, scale 1, flow shift 1, uniform weighting, and L2 loss are model/trainer-specific choices. Preserve them together when trying to reproduce this run; changing one can change the training objective or timestep distribution.

With batch 1 and accumulation 1, the config requests one sample per optimizer step in the single-process interpretation. The dashboard shows 320 steps per epoch and 3,200 overall. It is not appropriate to infer the contents or identities in the omitted dataset from those counts.

### Precision, memory, cache, and compiler options

`mixed_precision = bf16` and `full_bf16 = true` configure compute behavior. `save_precision = fp16` configures saved adapter precision; it is not contradictory to BF16 training. The target GPU and software stack must support the trainer's BF16 path.

Latent and text-encoder-output caches are enabled and disk-backed. They reduce repeated preprocessing but occupy disk space and can become stale after changes to images, captions, VAE/encoder, or preprocessing. Follow the training framework's cache invalidation procedure after changing inputs. Do not assume edited captions were consumed until logs or a fresh cache confirm it.

Gradient checkpointing is enabled, while the specific CPU and Unsloth offloads are disabled. Compilation is enabled with Inductor, default mode, fullgraph false, dynamic auto, and cache limit 64. Compilation can add substantial first-run cost and can fail on an unsupported operation even when the model files themselves load. The config sets TF32, cuDNN benchmark, split attention, and DDP gradient bucket view options false; data loader worker count is zero and persistent workers false.

### Saving and logging

The output name is `AzYori`; safetensors is selected, with FP16 save precision and a save interval every two epochs. Trainer state saving is false, so the TOML does not request optimizer-state resume checkpoints. TensorBoard is the requested logger and `./logs` is relative to the current process working directory. Set path values explicitly in a new environment to avoid writing to an unexpected working directory.

## 5. Dashboard interpretation

The dashboard shows the run at 100%, epoch 10/10, step 3,200/3,200, elapsed 1:09:36, speed 1.29 seconds per iteration, three compiled graphs, and average loss 0.09799. The per-epoch line starts near 0.114, generally declines to about 0.098, and has a modest rise around epochs 7–8. Step-level raw loss has spikes, while the smoothed/current traces remain around the broad trend. The displayed learning rate starts near `1e-4` and decays in a cosine shape toward zero.

This is a healthy-looking completion record in the narrow sense that the configured run finished and average loss decreased overall. It does not prove character likeness, identity consistency, outfit controllability, or generalization. A training objective can improve while prompt-following gets worse. Use generated validation images and compare checkpoints in addition to looking at the loss plot.

## 6. Training data and caption review without publishing inputs

The image set and the one-off captioning script are local working inputs and are not part of this documentation. To train a new or revised adapter, use a dataset you have rights to use and inspect it before caching:

1. Validate image readability and exact image/caption pairing for `.txt` files.
2. Check that the intended trigger token is used consistently and spelled exactly `AzYori` where character identity is intended.
3. Caption variable features (outfit, pose, framing, scene, props) accurately enough that the network is not forced to associate every variation with identity.
4. Review duplicates, near-duplicates, image crops, contradictory captions, and irrelevant images.
5. Check image dimensions against the bucket bounds and no-upscale behavior; inspect trainer dataset logs for skipped or unexpectedly assigned images.
6. Check long captions against the 512-token limits and the actual trainer's tokenization behavior.
7. Keep cached outputs separate from raw inputs and invalidate them when the corresponding source or encoder changes.

Post-run, generate a validation grid with fixed prompts, several seeds, and explicit attribute variations. Look for stable identity together with controllable clothing, pose, and setting. If the character keeps the same outfit or framing despite clear counter-prompts, investigate dataset imbalance, captions, rank/steps, and multiple LoRA application in inference before deciding the training loss is the problem.

## 7. Reproduction limits and safe adaptation

This TOML is a useful recorded configuration, not a complete reproducibility package. It does not identify the exact trainer commit, dependency versions, GPU, CUDA/PyTorch versions, data-loader internals, dataset content, or all environment variables. Some keys are implementation-specific and can be rejected or interpreted differently by another trainer version.

For a new environment:

- Copy the config and replace all path fields with valid model, dataset, and output locations.
- Confirm the trainer supports `networks.lora_anima`, Qwen VAE handling, and each key before launching the full run.
- Confirm BF16 and compilation support on the target system.
- Keep the original values in an untouched reference copy and record changes separately.
- Validate data discovery/caching with a short run or trainer-provided dry-run mode if available.
- Preserve logs and checkpoint names if you want to compare a new run with the supplied dashboard.

Do not publish local machine paths as if they were portable settings. The supplied raw TOML still contains paths specific to its original environment; use an edited copy or documented placeholders when preparing a distributable training config.
