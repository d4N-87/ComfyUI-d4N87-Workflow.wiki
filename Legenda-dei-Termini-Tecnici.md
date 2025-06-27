[[English Version|Glossary-EN]]

---

# Legenda: il Dizionario dei Miei Workflow

In questa pagina ho raccolto tutti i termini tecnici che potreste incontrare usando i miei workflow. L'obiettivo è semplice: fare chiarezza.

Non spaventatevi se vedete sigle strane. Una volta capite, diventeranno i vostri migliori alleati per creare immagini e video pazzeschi.

---

### Tipi di Generazione

Queste sigle descrivono il processo: da cosa partiamo e a cosa arriviamo.

| Sigla | Significato Completo | In Parole Povere... |
| :--- | :--- | :--- |
| **T2I** | Text-to-Image | Scrivi un testo, ottieni un'immagine. |
| **I2I** | Image-to-Image | Modifichi un'immagine esistente usando un testo. |
| **T2V** | Text-to-Video | Scrivi un testo, ottieni un video. |
| **I2V** | Image-to-Video | Animi un'immagine statica per creare un video. |
| **V2V** | Video-to-Video | Applichi uno stile o modifichi un video esistente. |

---

### Componenti Chiave di un Workflow

Questi sono i "mattoncini" fondamentali che compongono quasi tutti i flussi di lavoro.

| Termine | Descrizione Semplice | Il Consiglio di Dan |
| :--- | :--- | :--- |
| **Prompt** | Il testo che descrive cosa vuoi generare. È il comando principale che dai all'IA. | Siate specifici! "Un gatto rosso" è diverso da "Un gatto soriano rosso, stile fotorealistico, seduto su una staccionata al tramonto". |
| **CLIP / Text Encoder** | Il "traduttore" che converte le parole del tuo prompt in un linguaggio che il modello AI può capire. | Non dovete quasi mai toccarlo, ma è fondamentale che ci sia. È il cervello che interpreta i vostri desideri. |
| **LoRA** | Un piccolo modello aggiuntivo che "insegna" al modello principale uno stile, un personaggio o un oggetto specifico. | **Attenzione:** una LoRA creata per Stable Diffusion 1.5 non funzionerà con SDXL o SD3. Controllate sempre la compatibilità! |
| **ControlNet** | Una tecnica potentissima per guidare la generazione con precisione, usando mappe come pose, contorni (Canny) o profondità (Depth). | Volete che un personaggio abbia una posa specifica? Usate una mappa OpenPose con ControlNet. È il modo migliore per avere il controllo totale. |
| **Refiner** | Un secondo modello che interviene alla fine del processo per migliorare i dettagli e la nitidezza dell'immagine generata. | Usato soprattutto con SDXL. È come dare una seconda mano di vernice per far risaltare i particolari. |
| **Inpainting / Outpainting** | Tecniche per modificare o espandere un'immagine. **Inpainting** corregge una piccola area, **Outpainting** allarga l'inquadratura. | Perfetto per correggere mani con sei dita (inpainting) o per trasformare un ritratto in un paesaggio (outpainting). |

---

### Formati dei Modelli (FP16, GGUF, etc.)

Queste sigle indicano la "precisione" e il formato di un modello. La scelta impatta sulla qualità e, soprattutto, sulla VRAM richiesta.

| Formato | Descrizione | Quando Usarlo |
| :--- | :--- | :--- |
| **FP16** (Half Precision) | **Massima Qualità.** È lo standard per le performance migliori, ma richiede più VRAM. | Se hai una GPU potente (es. RTX 3090/4090 in su) e vuoi il miglior risultato possibile. |
| **BF16** (BFloat16) | **Ottimo Compromesso.** Qualità quasi identica a FP16, ma consuma un po' meno VRAM. | La scelta migliore per le GPU NVIDIA dalla serie 30 in su, se FP16 è troppo pesante. |
| **FP8** (8-bit Float) | **Massima Efficienza.** Qualità leggermente inferiore, ma un consumo di VRAM molto ridotto. | Se hai una GPU con poca VRAM (es. 6-8 GB) e vuoi comunque usare modelli pesanti. |
| **GGUF** (Quantized) | **Super Versatile.** Un formato "compresso" che può girare anche su CPU o su hardware diverso da NVIDIA. | La scelta obbligata se non hai una GPU NVIDIA, pochi GB di VRAM o se vuoi sperimentare modelli che girano sulla CPU. La qualità varia (Q8 è la migliore). |

**In sintesi:** Parti da **BF16** o **FP16**. Se la VRAM non basta, scendi a **FP8**. Usa **GGUF** se hai pochi GB di VRAM, per la CPU o per hardware specifico.