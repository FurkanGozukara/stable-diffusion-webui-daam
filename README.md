<!-- SECOURSES:START -->
<div align="center">

# DAAM Extension for Automatic1111: Prompt Attention Heatmaps

**See which words of a prompt shaped which part of an image. This Automatic1111 extension draws a heatmap for every word you choose, and a short SECourses video shows how to use it.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=XiKyEKJrTLQ"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This repository is made to be only used by SECourses Patreon members.** Get the SECourses 1-click installers, files and updates from Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Not a member, or want to use this repository in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [kousw/stable-diffusion-webui-daam](https://github.com/kousw/stable-diffusion-webui-daam)

DAAM shows how strongly each prompt word influenced each area of a Stable Diffusion image. The extension by kousw brings it to the Automatic1111 Web UI. You pick the Daam script, enter the words, and get the normal image plus one heatmap per word.

SECourses made a video tutorial for it in February 2023 and added the link to this copy. According to the author it works well with Stable Diffusion 1.5 and less well with 2.0.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=XiKyEKJrTLQ"><img src="https://img.youtube.com/vi/XiKyEKJrTLQ/maxresdefault.jpg" width="100%" alt="See Which Words Your AI Image Actually Listens To: DAAM Heatmaps for Stable Diffusion (2023)"></a><br><a href="https://www.youtube.com/watch?v=XiKyEKJrTLQ"><b>See Which Words Your AI Image Actually Listens To: DAAM Heatmaps for Stable Diffusion (2023)</b></a><br><a href="https://furkangozukara.com/videos/become-a-stable-diffusion-prompt-master-by-using-daam-attention/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [Stable Diffusion Tutorials, Automatic1111 Web UI & Google Colab Guides, DreamBooth, Textual Inversion / Embedding, LoRA, AI Upscaling, Video to Anime](https://furkangozukara.com/playlists/stable-diffusion-tutorials-automatic1111-web-ui-google-colab-guides/): Stable Diffusion Tutorials - Automatic1111 and Google Colab Guides - DreamBooth Training - Textual Inversion - Text Embedding - LoRA Training - AI Upscaling -.
- [AI Image Generation and Editing Apps](https://furkangozukara.com/topics/ai-image/): Text-to-image and image editing apps and guides: Qwen Image, FLUX, HiDream, SANA, Forge, Automatic1111, InstantID, IC-Light, background removal and more.

## 🧩 Related SECourses apps and posts

- **[Automatic1111 SD Web UI 1-Click Installer: SDXL, ControlNet, xFormers](https://www.patreon.com/posts/86307255)**: Automatic1111 SD Web UI 1-click installer V13 for Windows, RunPod and Massed Compute with ADetailer, ControlNet, Deforum and xFormers, tested on an RTX 5090. ([guide](https://furkangozukara.com/apps/automatic1111-sd-web-ui-1-click-installer-sdxl-controlnet-xformers/))
- **[Stable Diffusion & SDXL: 75 Expert-Level Generative AI Tutorials](https://www.patreon.com/posts/105503590)**: Stable Diffusion and SDXL video list: 75 expert-level tutorials on Automatic1111, DreamBooth, LoRA, Textual Inversion and Google Colab, with fixed subtitles. ([guide](https://furkangozukara.com/apps/stable-diffusion-sdxl-75-expert-level-generative-ai-tutorials/))

## ❓ Questions and answers

**How do I use DAAM in Automatic1111?**

Clone the extension into the extensions folder, choose Daam script in the script list, type words that are in your prompt, and generate.

**What does a DAAM heatmap show?**

It marks the parts of the image that a prompt word had the most influence on.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# DAAM Extension for Stable Diffusion Web UI

This is a port of [DAAM](https://github.com/castorini/daam) for Stable Diffusion Web UI.

# Setup and Running

Clone this repository to extension folder.

# How to use

Select "Daam script" from the script drop-down. Enter the 'attention text' (must be a string contained in the prompt ) and run.
An overlapping image with a heatmap for each attention will be generated along with the original image.
Images will now be created in the default output directory.

Attention text is divided by commas, but multiple words without commas are recognized as a single sequence.
If you type "cat" for attention text, then all the tokens matching "cat" will be retrieved and combined into attention.
If you type "cute cat", only tokens with "cute" and "cat" in sequence will be retrieved and only their attention will be output.

# Sample

prompt : "A photo of a cute cat wearing sunglasses relaxing on a beach"

attention text: "cat, sunglasses, beach"

output images: orginal, cat, sunglasses, beach

<img src="images/00006-2623256163.png" width="150">
<img src="images/00006-2623256163_cat.png" width="150">
<img src="images/00006-2623256163_sunglasses.png" width="150">
<img src="images/00006-2623256163_beach.png" width="150">

# Tutorial

- [Easiest way to use DAAM script tutorial](https://www.youtube.com/watch?v=XiKyEKJrTLQ)

[![image.png](https://s3.amazonaws.com/moonup/production/uploads/1675628788246-6345bd89fe134dfd7a0dba40.png)](https://www.youtube.com/watch?v=XiKyEKJrTLQ)

# Notice
At the moment, this works well with the Stable Diffusion 1.5 model.
However, in the Stable Diffusion 2.0 model this seems to be working a little less well.

