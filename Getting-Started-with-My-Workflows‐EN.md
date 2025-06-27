[[Versione Italiana|Per-Iniziare-con-i-Miei-Workflow]]

---

# Getting Started with My Workflows

This page contains the essential steps to use my workflows without running into problems.

---

### Fundamental Prerequisites

This guide assumes you already have a **working installation of ComfyUI**. If you haven't installed it yet, the best way is to follow the official instructions directly from their page.

*   **Link:** [Official ComfyUI Installation Guide](https://github.com/comfyanonymous/ComfyUI#installing)

My workflows are primarily tested on Windows with NVIDIA GPUs, but they should work on any system supported by ComfyUI.

---

### 1. Install the ComfyUI-Manager (Essential!)

Almost all of my workflows use **Custom Nodes**, which are additional "building blocks" created by the community. To avoid "node not found" errors, the best tool is the **ComfyUI-Manager**.

This fantastic tool allows you to:
*   Automatically install all missing nodes for a workflow.
*   Keep your nodes and ComfyUI itself up to date.

**How to install:**
1.  Open a terminal or command prompt.
2.  Navigate to your ComfyUI folder, and then enter the `custom_nodes` subfolder. The path will look something like this: `C:\ComfyUI\custom_nodes`.
3.  Once inside the `custom_nodes` folder, run this command:
    ```sh
    git clone https://github.com/ltdrdata/ComfyUI-Manager.git
    ```
4.  Restart ComfyUI. If everything went well, you will see a new "Manager" button at the bottom of the menu.

---

### 2. Load My Workflow

Once you have ComfyUI and the Manager ready, loading one of my workflows is very simple.

There are two methods:
1.  **Drag and drop the `.json` file** directly into the browser window where you have ComfyUI open. (Recommended method)
2.  Click the **"Load"** button in the right-hand menu and select the `.json` file from your computer.

If red nodes appear after loading the workflow, don't worry! Use the "Install Missing Custom Nodes" button in the ComfyUI-Manager to fix it.