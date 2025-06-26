### Termini presenti nei workflow


***

**Modelli**

| Modello  | Descrizione |
| ------------- | ------------- |
| [**ACE-Step**](https://huggingface.co/ACE-Step/ACE-Step-v1-3.5B)  | modello per generare immagini  |
| [**AuraFlow**](https://huggingface.co/fal/AuraFlow-v0.3)  | modello per generare immagini  |
| [**CogVideoX**](https://huggingface.co/THUDM/CogVideoX-5b)  | modello per generare video  |
| [**Cosmos**](https://huggingface.co/nvidia/Cosmos-1.0-Diffusion-7B-Text2World) | modello per generare video |
| [FLUX.1](https://huggingface.co/black-forest-labs/FLUX.1-dev) | modello per generare immagini |
| [HiDream-I1](https://github.com/HiDream-ai/HiDream-I1) | modello per generare immagini |
| [Hunyuan-DiT](https://huggingface.co/Tencent-Hunyuan/HunyuanDiT) | modello per generare immagini |
| [Hunyuan3D-2](https://github.com/Tencent/Hunyuan3D-2) | modello per generare mesh 3D |
| [**HunyuanVideo**](https://huggingface.co/tencent/HunyuanVideo) | modello per generare video |
| [**LTXVideo**](https://huggingface.co/Lightricks/LTX-Video) | modello per generare video |
| [**LivePortrait**](https://huggingface.co/KwaiVGI/LivePortrait) | modello per modificare l'espressione del volto alle immagini e ai video |
| [**MMAudio**](https://huggingface.co/hkchengrex/MMAudio) | modello per generare l'audio dei video |
| [**PixArt-Sigma**](https://huggingface.co/PixArt-alpha/PixArt-Sigma-XL-2-1024-MS) | modello per generare immagini |
| [**SC - Stable Cascade**](https://huggingface.co/stabilityai/stable-cascade) | modello per generare immagini |
| [**SD1.5 - Stable Diffusion 1.5**](https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5) | modello per generare immagini |
| [**SD3 - Stable Diffusion 3**](https://huggingface.co/stabilityai/stable-diffusion-3-medium) | modello per generare immagini |
| [**SDXL - Stable Diffusion XL**](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0) | modello per generare immagini |
| [**SVD - Stable Video Diffusion**](https://huggingface.co/stabilityai/stable-video-diffusion-img2vid-xt-1-1) | modello per generare video |
| [**Wan2.1**](https://huggingface.co/Wan-AI/Wan2.1-T2V-14B) | modello per generare video |
| [**Wan2.1  VACE**](https://huggingface.co/Wan-AI/Wan2.1-VACE-14B) | modello per generare video |

***

**Termini**

| Termine  | Descrizione |
| ------------- | ------------- |
| **T2I, txt2img, text2image, text to image** | Generazione che partendo dal prompt (testo) arriva a generare un'immagine |
| **I2I, img2img, image2image, image to image** | Generazione che partendo da un'immagine, guidato da un prompt (testo), arriva a generare una variazione dell'immagine iniziale |
| **T2V, txt2vid, text2video, text to video** | Generazione che partendo dal prompt (testo) arriva a generare un video |
|  **I2V, img2vid, image2video, image to image** | Generazione che partendo da un'immagine, guidato da un prompt (testo), arriva a generare un video |
| **V2V, vid2vid, video2video, video to video** | Generazione che partendo da un video, guidato da un prompt (testo), arriva a generare una variazione del video iniziale |
| **CLIP** | Solitamente composti dai text encoders, si occupano di interpretare il prompt |
| **ControlNet** | Nodi dedicati all'elaborazione utilizzando delle mappe, come il Depth, il Canny, ecc., per poter guidare la generazione oltre al semplice prompt |
| **Inpainting** | Utilizzando per generare in un punto preciso, andando a selezionare una zona specifica |
| **Outpainting** | Utilizzato per espandere l'immagine, andando a generare oltre i bordi esistenti |
| **GGUF** | Versione quantizzata dei modelli, divisi in Q con un numero associato, l'8 è la versione più elevata confrontabile con l'FP16, sono consigliabili perché meno pesanti lato VRAM |
| **FP16** | Solitamente la versione con la qualità più alta dei modelli, ma anche la più pesante |
| **BF16** | Versione che si avvicina all'FP16, ma meno pesante (compatibile dalle RTX 30 in su) |
| **FP8** | Versione più avvicinabile con meno GB di VRAM rispetto alla FP16, solitamente in versione e4m3fn, consigliabile la versione scaled se disponibile |
| **LoRa** | Micro modelli dedicati a soggetti, oggetti, stili, ecc. da associare al modello principale compatibile. Un LoRa di un modello non è compatibile con un altro (es. un LoRa di FLUX non funziona con Stable Diffusion) |
| **Prompt** | Testo in input che descrive come dovrà essere la generazione |
| **Refiner** | Solitamente usato per identificare il passaggio secondario per rifinire una generazione |