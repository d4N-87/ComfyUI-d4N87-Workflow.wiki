[[English Version|Repository-Structure-Guide-EN]]

---

# Guida alla Struttura del Repository

In questa pagina spiego la logica con cui organizzo i file nel repository. Capire questo vi aiuterà a scegliere sempre il workflow giusto.

---

### Cosa Significa la Versione di un Workflow (es. v0.1, v0.2)?

Molti dei miei file hanno un numero di versione alla fine del nome, come `Mio_Workflow_v0.2.json`. Ecco cosa significa:

*   **v0.1:** Questa è sempre la **prima versione stabile e funzionante** del workflow. È completa e testata.
*   **Versioni successive (v0.2, v0.3, etc.):** Indicano **miglioramenti o affinamenti**. Potrei aver ottimizzato un passaggio, corretto un piccolo bug o aggiunto una nuova funzionalità che ho scoperto in seguito.

**In poche parole:** non si tratta di un software, ma di un flusso di lavoro. La versione `v0.1` è già un prodotto finito e affidabile. Le versioni successive sono semplicemente delle evoluzioni.

> **Il mio consiglio:** Usa sempre la versione con il numero più alto disponibile, perché conterrà le ultime ottimizzazioni.

---

### Perché a Volte ci Sono Più Workflow nella Stessa Cartella?

A volte, all'interno di una cartella (es. `FLUX.1`), potreste trovare più file che sembrano simili. Il motivo è legato alle mie guide su YouTube.

*   **Coerenza con le Guide:** Ogni workflow è spesso il risultato di un video-tutorial specifico. Per garantire che chi segue una guida più vecchia possa trovare esattamente il file mostrato nel video, **mantengo anche le versioni precedenti** nel repository.
*   **Evoluzione delle Tecniche:** Con il tempo, potrei creare un workflow migliore o più avanzato per la stessa tecnica. Invece di sostituire il vecchio, aggiungo il nuovo per mostrare l'evoluzione.

> **Il mio consiglio:** Se non stai seguendo una guida specifica, cerca il file con il nome più descrittivo della funzione che ti interessa o, in generale, quello con la data di modifica più recente.