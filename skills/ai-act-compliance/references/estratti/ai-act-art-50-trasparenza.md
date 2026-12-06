# Estratto: AI Act Art. 50 - Obblighi di trasparenza

**Fonti**: [Reg. (UE) 2024/1689](../fonti/ai-act-it-eurlex.md), art. 50, GURI pp. 317-318; [Reg. (UE) 2026/1744](../fonti/ai-omnibus-2026-1744.md), art. 1, punti 39-40, GURI p. 159. Provenienza, data e SHA256 in `sources.yaml`.

---

## Articolo 50 - Obblighi di trasparenza per i fornitori e i deployer di determinati sistemi di IA

L'art. 50 si verifica indipendentemente dalla classe di rischio. Il par. 6 lascia impregiudicati gli obblighi applicabili del capo III e gli altri obblighi UE o nazionali per i deployer.

**Applicazione generale: 2 agosto 2026** (art. 113). Per il solo art. 50, par. 2, l'art. 111, par. 4, prevedeva tempo fino al 2 dicembre 2026 per i fornitori di sistemi che generano contenuti sintetici immessi sul mercato prima del 2 agosto 2026. Non estendere il transitorio alla sola messa in servizio o agli altri paragrafi dell'art. 50.

### Par. 1 - Sistemi che interagiscono con persone (chatbot, assistenti)

I fornitori garantiscono che i sistemi di IA destinati a interagire con persone fisiche:
- Siano **progettati e sviluppati** in modo che le persone interessate siano informate del fatto che stanno interagendo con un sistema di IA, **a meno che cio' non sia ovvio** dal punto di vista di una persona fisica ragionevolmente informata, attenta e avveduta, considerando le circostanze e il contesto d'uso.

**Eccezione**: l'obbligo non si applica ai sistemi di IA autorizzati per legge per **rilevamento, prevenzione, indagine e perseguimento di reati**, fatte salve le tutele appropriate.

### Par. 2 - Contenuti generati o manipolati (deepfake e simili) - lato fornitore

I fornitori di sistemi di IA, **inclusi sistemi di IA per finalita' generali (GPAI)**, che generano contenuti audio, immagine, video o testo sintetici, **garantiscono che gli output siano marcati in un formato leggibile dalla macchina** e **rilevabili come generati o manipolati artificialmente**.

I fornitori garantiscono che le loro **soluzioni tecniche siano efficaci, interoperabili, robuste e affidabili** nella misura tecnicamente fattibile, considerando le specificita' e i limiti dei diversi tipi di contenuti. Il par. 2 prevede eccezioni: assistenza all'editing standard, nessuna modifica sostanziale dei dati di input del deployer o della loro semantica, oppure attivita' di contrasto autorizzate.

### Par. 3 - Sistemi di emozioni o categorizzazione biometrica - lato deployer

I deployer di sistemi di **riconoscimento emozioni** o **categorizzazione biometrica** (non vietati dall'art. 5):
- Informano le persone fisiche esposte al sistema del **suo funzionamento**
- Trattano i dati personali ai sensi di GDPR e LED

**Eccezione**: per attivita' di contrasto autorizzate dalla legge.

### Par. 4 - Deepfake - lato deployer

I deployer di sistemi di IA che generano o manipolano immagini/audio/video che costituiscono un **deepfake** (es. immagine palesemente artificiale di una persona reale) **divulgano** che il contenuto e' stato generato o manipolato artificialmente.

**Eccezioni**:
- Uso per attivita' di contrasto autorizzate
- Quando il contenuto fa parte di un'**opera o programma manifestamente artistici, creativi, satirici, di fiction o analoghi**, l'obbligo si limita a divulgare l'esistenza del contenuto generato/manipolato in **modo appropriato che non ostacoli la fruizione dell'opera**

### Par. 4, secondo comma - Testo per informazione pubblica

I deployer di sistemi di IA che **generano o manipolano testo** pubblicato per **informare il pubblico su questioni di interesse pubblico** divulgano che il testo e' stato generato o manipolato artificialmente.

**Eccezioni**:
- Attivita' di contrasto autorizzate
- Quando il contenuto e' soggetto a **revisione umana o controllo editoriale** e una persona fisica/giuridica detiene la **responsabilita' editoriale** della pubblicazione

### Par. 5 - Modalita' di informazione

Le informazioni di cui ai par. 1-4 sono fornite alle persone fisiche **al piu' tardi al momento della prima interazione o esposizione**, in modo:
- **Chiaro e distinguibile**
- Conforme ai requisiti di accessibilita' applicabili

### Par. 6 - Conservazione obblighi piu' rigorosi

I parr. 1-4 lasciano impregiudicati i requisiti e gli obblighi del capo III e gli altri obblighi di trasparenza dell'Unione o nazionali per i deployer.

---

## Sintesi rapida - chi fa cosa

| Sistema | Obbligo | Soggetto |
|---------|---------|----------|
| Chatbot/assistente che interagisce con utente | Disclosure "stai parlando con AI" | Fornitore |
| Generazione contenuti sintetici (audio/immagine/video/testo) | Marcatura tecnica machine-readable | Fornitore (anche GPAI) |
| Riconoscimento emozioni / categorizzazione biometrica (non vietato) | Informare persone esposte al funzionamento | Deployer |
| Deepfake | Divulgare che e' artificiale | Deployer |
| Testo AI per informazione pubblica | Divulgare generazione AI | Deployer |

## Note operative per ingegneri

- **Chatbot**: anche uno bot "ovvio" (es. su sito ecommerce con label "AI Assistant") soddisfa il requisito di "ovvieta'". La regola e' lo standard del **ragionevolmente informato**.
- **Marcatura tecnica deepfake** (par. 2): standard emergente. C2PA, watermarking robusto, metadati EXIF. La Commissione preparera' standard di riferimento.
- **Eccezione editoriale** (par. 4, secondo comma): documentare sia la revisione umana o il controllo editoriale, sia chi detiene la responsabilita' editoriale della pubblicazione.
- **Accessibilita'**: la disclosure deve essere accessibile (screen reader, lingua semplice). Un footer minuto in 8pt non basta.

## Sanzioni

Violazione art. 50: fino a **15 milioni EUR o 3% del fatturato globale annuo** (art. 99 par. 4).
