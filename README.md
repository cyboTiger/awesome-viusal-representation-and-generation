## Awesome blogs

[Sander Dieleman's blog](https://sander.ai/)
[苏剑林的博客](https://kexue.fm/archives/5253)
[lilian’s log](lilianweng.github.io/posts/2021-07-11-diffusion-models/)

# Reference papers

AR for (continuous) latent token decoding. Diffusion for latent-to-pixel transformation.

[MAR](https://www.notion.so/MAR-29d2aa5d88b18016864bdf1cde50eaf6?pvs=21)

combine next-scale and masked-AR decoding

[HMAR](https://www.notion.so/HMAR-29d2aa5d88b1803eb6b8d2d233af33b0?pvs=21)

(https://www.notion.so/JiT-2b92aa5d88b18063a7fcd0a8e676df12?pvs=21)

## Papers
### AutoRegressive method

#### Discrete AR
- [x] Neural discrete representation learning (VQ-VAE)
- [ ] Generating diverse high-fidelity images with VQ-VAE-2
- [ ] Zero-shot text-to-image generation **(OpenAI)**
- [x] [vq-gan]() **Taming Transformers for High-Resolution Image Synthesis (VQ-GAN)**
- [ ] [Image-gpt]() **Generative Pretraining From Pixels (OpenAI)**

#### Next-scale AR
- [ ] [VAR]() Visual Autoregressive Modeling: Scalable Image Generation via Next-Scale Prediction
- [ ] [HMAR]()

### Continuous AR
- [MAR]() 
- [ ] continuous-valued tokenizer on image
- [ ] FLUID: SCALING AUTOREGRESSIVE TEXT-TO-IMAGE GENERATIVE MODELS WITH CONTINUOUS TOKENS

---

## Masked AR modeling
- [x] [MaskGIT]() MaskGIT
- [x] [**MAE**]() (Masked Autoencoders, Kaiming He)
- [x]  [**MAGE**]() (Masked Generative Encoder)

## diffusion models

- [ ]  High-resolution image synthesis with latent diffusion models (LDM)
- [ ]  Hierarchical text-conditional image generation with clip latents (DALL-E)
- [ ]  Denoising diffusion probabilistic models (DDPM)
- [ ]  Improved denoising diffusion probabilistic models
- [ ]  Diffusion models beat GANs on image synthesis
- [ ]  **DiT** (Diffusion Transformers)
- [ ]  RAE (DiT with Representation encoders like dinov2/MAE)
- [x]  What are Diffusion Models?

## Representation learning

- [x]  SimCLR
    
    [SimCLR](https://www.notion.so/SimCLR-2bf2aa5d88b180a28543dd8f28e75b89?pvs=21)
    
- [ ]  Denoising Autoregressive Representation Learning
    
    [DARL](https://www.notion.so/DARL-2cf2aa5d88b180789b4df0d76535584d?pvs=21)
    
- [ ]  Dinov2
    
    [Dinov2](https://www.notion.so/Dinov2-2d82aa5d88b1806c9df4fe1424cc186f?pvs=21)
    
- [ ]  MiniMax VTP
    
    [VTP](https://www.notion.so/VTP-2d82aa5d88b18088add2e4a5ad962909?pvs=21)
    

## Frequency space

- [x]  The Devil is in the Frequency: Geminated Gestalt Autoencoder for Self-Supervised Visual Pre-Training (Ge2-AE)
    
    [Ge2-AE](https://www.notion.so/Ge2-AE-2c02aa5d88b18047ab72c46c7b5eb730?pvs=21)
    
- [ ]  Generating images with sparse representations
    
    [Generating images with sparse representations](https://www.notion.so/Generating-images-with-sparse-representations-2c02aa5d88b18007aa5bff1ebb84b827?pvs=21)
    
- [ ]  **Learning in the Frequency Domain**
    
    [**Learning in the Frequency Domain**](https://www.notion.so/Learning-in-the-Frequency-Domain-2c02aa5d88b180d7b571ea92237f6f4d?pvs=21)
    
- [ ]  A Fourier-based Framework for Domain Generalization
    
    [A Fourier-based Framework for Domain Generalization](https://www.notion.so/A-Fourier-based-Framework-for-Domain-Generalization-2c02aa5d88b180e584a0dffce1d0bd7f?pvs=21)
    
- [x]  NFIG: Multi-Scale Autoregressive Image Generation via Frequency Ordering
    
    [NFIG](https://www.notion.so/NFIG-2e12aa5d88b18013aff0dc9d761640f6?pvs=21)
    
- [ ]  Deep Generative Image Models using a Laplacian Pyramid of Adversarial Networks
    
    [LAPGAN](https://www.notion.so/LAPGAN-2ef2aa5d88b180db959ef556ed0d33b5?pvs=21)
    

## Flow model

- [ ]  Scaling rectified flow transformers for high-resolution image synthesis
    
    [scaling flow](https://www.notion.so/scaling-flow-2df2aa5d88b1805d9602e779252867d6?pvs=21)
    
- [ ]  Flow matching for generative modeling
- [ ]  stepfun AR + flow
    
    [NextStep-1](https://www.notion.so/NextStep-1-2ef2aa5d88b180c9b044cf8d9f124645?pvs=21)
    


- [JiT]() replace vae with linear embed. dit architecture

# Others

## DCT

[Discrete Cosine Transform](https://www.notion.so/Discrete-Cosine-Transform-2c22aa5d88b180208d1dd905cab5483a?pvs=21)

## codebase

[MAR codebase](https://www.notion.so/MAR-codebase-2a52aa5d88b18008b89dc22c675dd34a?pvs=21)

## spectral bias

+ ()[https://arxiv.org/pdf/1806.08734] Yoshua Bengio
    low-frequency components are learned first

## Benchmark and metrics

- [ ]  GANs Trained by a Two Time-Scale Update Rule Converge to a Local Nash Equilibrium (fid)
    
    [FID](https://www.notion.so/FID-2d22aa5d88b180479336d333e3f28cc8?pvs=21)
    
- [ ]  Improved Precision and Recall Metric for Assessing Generative Models (used by OpenAI improved diffusion)
    
    [improved-precision-and-recall-metric](https://www.notion.so/improved-precision-and-recall-metric-2d22aa5d88b1805b8c7ef4ea1fd035ee?pvs=21)