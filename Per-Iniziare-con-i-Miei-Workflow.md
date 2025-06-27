[[English Version|Getting-Started-with-My-Workflows‐EN]]

---

# Per Iniziare con i Miei Workflow

Questa pagina contiene i passaggi fondamentali per usare i miei workflow senza incontrare problemi.

---

### Prerequisiti Fondamentali

Questa guida presume che tu abbia già **un'installazione di ComfyUI funzionante**. Se non l'hai ancora installato, il modo migliore è seguire le istruzioni ufficiali direttamente dalla loro pagina.

*   **Link:** [Guida all'installazione ufficiale di ComfyUI](https://github.com/comfyanonymous/ComfyUI#installing)

I miei workflow sono testati principalmente su Windows con GPU NVIDIA, ma dovrebbero funzionare su qualsiasi sistema supportato da ComfyUI.

---

### 1. Installa il ComfyUI-Manager (Indispensabile!)

Quasi tutti i miei workflow utilizzano dei **Custom Node**, ovvero dei "mattoncini" aggiuntivi creati dalla community. Per evitare errori di "nodo non trovato", lo strumento migliore è il **ComfyUI-Manager**.

Questo tool fantastico ti permette di:
*   Installare automaticamente tutti i nodi mancanti di un workflow.
*   Mantenere aggiornati i nodi e ComfyUI stesso.

**Come si installa:**
1.  Apri un terminale o prompt dei comandi.
2.  Naviga fino alla cartella di ComfyUI, e poi entra nella sottocartella `custom_nodes`. Il percorso sarà simile a questo: `C:\ComfyUI\custom_nodes`.
3.  Una volta dentro la cartella `custom_nodes`, esegui questo comando:
    ```sh
    git clone https://github.com/ltdrdata/ComfyUI-Manager.git
    ```
4.  Riavvia ComfyUI. Se tutto è andato a buon fine, vedrai un nuovo pulsante "Manager" in basso nel menu.

---

### 2. Carica il Mio Workflow

Una volta che hai ComfyUI e il Manager pronti, caricare un mio workflow è semplicissimo.

Ci sono due metodi:
1.  **Trascinando il file `.json`** direttamente dentro la finestra del browser dove hai aperto ComfyUI. (Metodo consigliato)
2.  Cliccando sul pulsante **"Load"** nel menu a destra e selezionando il file `.json` dal tuo computer.

Se dopo aver caricato il workflow appaiono dei nodi rossi, non preoccuparti! Usa il pulsante "Install Missing Custom Nodes" del ComfyUI-Manager per risolvere.