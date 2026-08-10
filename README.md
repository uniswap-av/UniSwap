# UniSwap: Streaming Audio-Visual Identity Swapping for Talking Videos

**[Project Page](https://uniswap-av.github.io/)** · Code coming soon.

Yuxuan Zhang<sup>1,2</sup>, Haozhong Xiong<sup>2</sup>, Jiayi Song<sup>2</sup>, Jinpeng Yu<sup>2</sup>, Yang Shi<sup>2</sup>, Jiaming Liu<sup>2</sup>, Ruihua Huang<sup>2</sup>, Liwei Wang<sup>1</sup> (corresponding author)

<sup>1</sup> The Chinese University of Hong Kong · <sup>2</sup> Qwen Applications Business Group of Alibaba

![UniSwap teaser: a source talking video plus a reference identity (image and voice) yields a streaming joint identity swap — in real time, block-wise, and at hour scale](assets/teaser.webp)

## Abstract

Talking-video character replacement requires coordinated transfer of appearance and voice while preserving the source motion, scene, linguistic content, and audio-video timing. Existing methods use separately optimized models for the two modalities, making audio-visual consistency difficult to enforce. **UniSwap** is the first framework for *streaming joint audio-visual identity replacement* in talking videos. Given a source video, a reference image, and a reference voice clip, UniSwap transfers the reference appearance and vocal timbre within a single audio-visual diffusion transformer while preserving the source content and dynamics.

## Motivation

- **One-sided tools.** Video character-replacement methods transfer appearance but do not generate the corresponding voice; voice-conversion systems modify speaker timbre without visual context.
- **Fragile cascades.** Combining the two in a cascade leaves no joint objective to enforce consistency between converted speech and lip motion, and errors in one modality cannot be corrected using evidence from the other.
- **Offline pipelines.** Most diffusion-based video replacement methods require the complete clip before generation, preventing blockwise streaming and low-latency interactive use.

UniSwap formulates character replacement as *joint audio-video generation* in a single streaming model, so cross-modal interactions can coordinate generated speech and lip motion.

## Method

![UniSwap pipeline: Stage 1 in-context pretraining, Stage 2 conditional streaming adaptation, Stage 3 efficient self-forcing DMD, and Feature-RoPE decomposition inference](assets/pipeline.webp)

- **Swap-and-reconstruct supervision.** Aligned cross-identity pairs are impractical to collect, so UniSwap builds them from ordinary talking videos: an identity-reduced motion proxy replaces the person and voice conversion changes the timbre, while the original clip — its appearance and voice — serves as the reconstruction target.
- **Stage 1 · In-context Pretraining.** Source, reference, and noisy target latents are concatenated into a unified sequence with aligned source–target coordinates, letting full-sequence attention learn joint visual and vocal identity replacement.
- **Stage 2 · Conditional Streaming Adaptation.** A Decoupled Streaming Conditioning Mask restricts each token region to its inference-time receptive field, converting the bidirectional model into a block-causal generator with KV-cached autoregressive inference.
- **Stage 3 · Efficient Self-forcing DMD.** The student rolls out its own predictions to see inference-like histories while DMD reduces sampling from 30 to 3 denoising steps per block; Efficient Multi-LoRA Switching lets the teacher, generator, and critic share one frozen backbone.
- **Feature-RoPE Decomposition.** Cached features are separated from rotary coordinates and re-anchored to bounded positions, preserving cross-modal temporal alignment and supporting stable long-form (hour-scale) generation.

The 22B conditioned model streams at **13.6 FPS on a single H100** with 3-step sampling.

## Code

**Coming soon.** We are preparing the inference and training code for release. Watch this repository or check the [project page](https://uniswap-av.github.io/) for updates.
