# 🚀 Openjourney - Cog for Replicate

<div align="center">

### Cog wrapper for Openjourney, the Midjourney-style Stable Diffusion fine-tune I trained at PromptHero

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg?style=for-the-badge)](LICENSE)
[![HuggingFace](https://img.shields.io/badge/🤗_HuggingFace-prompthero%2Fopenjourney-yellow?style=for-the-badge)](https://huggingface.co/prompthero/openjourney)
[![Replicate](https://img.shields.io/badge/Replicate-12M%2B_runs-black?style=for-the-badge)](https://replicate.com/prompthero/openjourney)

</div>

## 📈 The Model

[Openjourney](https://huggingface.co/prompthero/openjourney) is a Stable Diffusion fine-tune trained on Midjourney v4 images, released open source in late 2022. For over two months it was the **#4 most-downloaded text-to-image model on Hugging Face worldwide**, behind only the official Stable Diffusion releases:

![Hugging Face models sorted by most downloads, February 2023: Openjourney at #4 with 459k monthly downloads](assets/hf-most-downloaded-feb-2023.png)

- 🤗 **3.2k+ likes** on Hugging Face, still ~10k downloads/month three years later, used in 100+ Spaces
- ⚡ **12M+ runs** on [Replicate](https://replicate.com/prompthero/openjourney)
- 🧬 Spawned a family of community models and wrappers

Trigger style: include **`mdjrny-v4 style`** in your prompt.

```
retro serie of different cars with different colors and shapes, mdjrny-v4 style
```

## 🚀 Run It

```bash
git clone https://github.com/javierjrueda/cog-openjourney
cd cog-openjourney

# Install cog
curl https://replicate.github.io/codespaces/scripts/install-cog.sh | bash

# Download the weights
sudo chmod +x script/download-weights
sudo cog run script/download-weights

# Predict
sudo cog predict -i prompt="retro futuristic delorean in the desert, mdjrny-v4 style"
```

## 📦 Publish Your Own

```bash
cog login
cog push r8.im/<your-username>/<your-model-name>
```

## 📝 License

Wrapper code: [Apache 2.0](LICENSE). The Openjourney model weights are distributed under the CreativeML Open RAIL-M license.

---

<div align="center">

Trained and released by [javierjrueda](https://github.com/javierjrueda) at [PromptHero](https://prompthero.com)

</div>
