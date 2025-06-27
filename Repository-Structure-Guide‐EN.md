[[Versione Italiana|Guida-alla-Struttura-del-Repository]]

---

# Repository Structure Guide

On this page, I explain the logic behind how I organize the files in the repository. Understanding this will help you always choose the right workflow.

---

### What Does a Workflow Version Mean (e.g., v0.1, v0.2)?

Many of my files have a version number at the end of their name, like `My_Workflow_v0.2.json`. Here's what it means:

*   **v0.1:** This is always the **first stable and working version** of the workflow. It is complete and tested.
*   **Subsequent versions (v0.2, v0.3, etc.):** These indicate **improvements or refinements**. I might have optimized a step, fixed a minor bug, or added a new feature I discovered later.

**In short:** this isn't software, but a workflow. Version `v0.1` is already a finished and reliable product. Later versions are simply evolutions.

> **My advice:** Always use the version with the highest available number, as it will contain the latest optimizations.

---

### Why Are There Sometimes Multiple Workflows in the Same Folder?

Sometimes, within a folder (e.g., `FLUX.1`), you might find multiple files that look similar. The reason is tied to my guides on YouTube.

*   **Consistency with Guides:** Each workflow is often the result of a specific video tutorial. To ensure that someone following an older guide can find the exact file shown in the video, **I also keep the previous versions** in the repository.
*   **Evolution of Techniques:** Over time, I might create a better or more advanced workflow for the same technique. Instead of replacing the old one, I add the new one to show the evolution.

> **My advice:** If you are not following a specific guide, look for the file with the name that best describes the function you're interested in or, in general, the one with the most recent modification date.