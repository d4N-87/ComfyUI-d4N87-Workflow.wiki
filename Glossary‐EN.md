[[Versione Italiana|Legenda-dei-Termini-Tecnici]]

---

# Glossary: The Dictionary for My Workflows

On this page, I've collected all the technical terms you might encounter while using my workflows. The goal is simple: to bring clarity.

Don't be intimidated if you see strange acronyms. Once you understand them, they will become your best allies in creating amazing images and videos.

---

### Generation Types

These acronyms describe the process: what we start with and what we end up with.

| Acronym | Full Meaning | In Plain English... |
| :--- | :--- | :--- |
| **T2I** | Text-to-Image | You write text, you get an image. |
| **I2I** | Image-to-Image | You modify an existing image using text. |
| **T2V** | Text-to-Video | You write text, you get a video. |
| **I2V** | Image-to-Video | You animate a static image to create a video. |
| **V2V** | Video-to-Video | You apply a style to or modify an existing video. |

---

### Key Components of a Workflow

These are the fundamental "building blocks" that make up almost all workflows.

| Term | Simple Description | Dan's Advice |
| :--- | :--- | :--- |
| **Prompt** | The text that describes what you want to generate. It's the main command you give to the AI. | Be specific! "A red cat" is different from "A photorealistic ginger tabby cat, sitting on a fence at sunset." |
| **CLIP / Text Encoder** | The "translator" that converts the words in your prompt into a language the AI model can understand. | You almost never need to touch it, but it's crucial that it's there. It's the brain that interprets your wishes. |
| **LoRA** | A small, additional model that "teaches" the main model a specific style, character, or object. | **Warning:** A LoRA created for Stable Diffusion 1.5 will not work with SDXL or SD3. Always check for compatibility! |
| **ControlNet** | A powerful technique to guide the generation with precision, using maps like poses, outlines (Canny), or depth. | Want a character to have a specific pose? Use an OpenPose map with ControlNet. It's the best way to have total control. |
| **Refiner** | A second model that steps in at the end of the process to improve the details and sharpness of the generated image. | Mostly used with SDXL. It's like adding a second coat of paint to make the details pop. |
| **Inpainting / Outpainting** | Techniques to modify or expand an image. **Inpainting** fixes a small area, **Outpainting** extends the frame. | Perfect for fixing hands with six fingers (inpainting) or turning a portrait into a landscape (outpainting). |

---

### Model Formats (FP16, GGUF, etc.)

These acronyms indicate the "precision" and format of a model. The choice impacts quality and, most importantly, the required VRAM.

| Format | Description | When to Use It |
| :--- | :--- | :--- |
| **FP16** (Half Precision) | **Maximum Quality.** It's the standard for the best performance, but it requires more VRAM. | If you have a powerful GPU (e.g., RTX 3090/4090 or better) and want the best possible result. |
| **BF16** (BFloat16) | **Excellent Compromise.** Quality is nearly identical to FP16, but it uses slightly less VRAM. | The best choice for NVIDIA GPUs from the 30-series onwards, if FP16 is too heavy. |
| **FP8** (8-bit Float) | **Maximum Efficiency.** Slightly lower quality, but a much-reduced VRAM consumption. | If you have a GPU with low VRAM (e.g., 6-8 GB) and still want to use heavy models. |
| **GGUF** (Quantized) | **Super Versatile.** A "compressed" format that can also run on a CPU or non-NVIDIA hardware. | The mandatory choice if you don't have an NVIDIA GPU, have low VRAM, or want to experiment with CPU-run models. Quality varies (Q8 is the best). |

**In summary:** Start with **BF16** or **FP16**. If you run out of VRAM, step down to **FP8**. Use **GGUF** if you have low VRAM, for the CPU, or for specific hardware.