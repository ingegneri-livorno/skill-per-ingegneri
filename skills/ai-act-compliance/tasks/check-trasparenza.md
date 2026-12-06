# Task: Verifica obblighi di trasparenza (art. 50)

Per sistemi che presentano "rischi specifici di trasparenza" (chatbot, generazione contenuti, riconoscimento emozioni, deepfake, testo AI per informazione pubblica), verifica gli obblighi di trasparenza dell'art. 50.

## Obiettivo

Checklist conforme degli obblighi di trasparenza per fornitori e/o deployer del sistema, con riferimenti normativi e raccomandazioni operative.

## Input richiesti

- Descrizione del sistema (cosa fa, come si presenta all'utente)
- Tipologia: chatbot? generazione audio/immagine/video/testo? riconoscimento emozioni? categorizzazione biometrica? deepfake? testo per informazione pubblica?
- Ruolo organizzazione (provider del sistema, deployer)
- Eccezioni applicabili (attivita' contrasto autorizzate, contenuto artistico, testo con responsabilita' editoriale)

## Fonti

Leggere prima: [estratto art. 50](../references/estratti/ai-act-art-50-trasparenza.md). Per le date: [Omnibus](../references/fonti/ai-omnibus-2026-1744.md), art. 1, punti 39-40. Le [linee guida adottate dalla Commissione, C(2026) 5054 final](../references/fonti/ec-art50-guidelines-c2026-5054.md), sono non vincolanti; per il transitorio prevale l'art. 111, par. 4.

L'art. 50 si applica anche ai sistemi ad alto rischio se pertinenti (par. 6). Per il solo art. 50, par. 2, l'art. 111, par. 4, prevedeva tempo fino al 2 dicembre 2026 per i fornitori di sistemi che generano contenuti sintetici immessi sul mercato prima del 2 agosto 2026. Non estendere il transitorio alla sola messa in servizio o agli altri paragrafi dell'art. 50.

## Procedura per categoria di sistema

### A) Sistema interagente con persone fisiche (chatbot, assistente vocale)

**Soggetto obbligato**: fornitore (provider).

- [ ] Sistema progettato e sviluppato in modo che le persone interessate **siano informate di interagire con un'AI**
- [ ] Eccezione "ovvieta'": l'obbligo non si applica se ovvio dal punto di vista di persona ragionevolmente informata, attenta e avveduta
- [ ] Eccezione attivita' di contrasto autorizzate: non applicabile (con tutele)

Pattern raccomandati:
- Disclaimer iniziale: "Sto parlando con un assistente AI"
- Label visibile nel prodotto (es. "AI Assistant")
- Risposta a domanda diretta "sei umano?" deve essere sincera

### B) Generazione contenuti audio/immagine/video/testo (anche da GPAI)

**Soggetto obbligato**: fornitore (provider) - **anche per GPAI**.

- [ ] Output **marcati in formato machine-readable e rilevabili** come generati/manipolati artificialmente
- [ ] Verificare le eccezioni: editing standard, nessuna modifica sostanziale degli input del deployer o della semantica, oppure attivita' di contrasto autorizzate.
- [ ] Soluzioni tecniche **efficaci, interoperabili, robuste, affidabili** nella misura tecnicamente fattibile

Pattern tecnici di riferimento:
- C2PA (Coalition for Content Provenance and Authenticity)
- Watermarking robusto invisibile
- Metadati EXIF/IPTC con segnatura

Lasciate da pubblicare: standard armonizzati specifici per AI-generated content.

### C) Riconoscimento emozioni o categorizzazione biometrica (non vietato)

**Soggetto obbligato**: deployer (utilizzatore).

- [ ] Persone fisiche esposte **informate del funzionamento del sistema**
- [ ] Trattamento dati personali conforme a GDPR + LED
- [ ] Eccezione attivita' di contrasto autorizzate: non applicabile (con tutele)

**Importante**: l'art. 5 lett. f vieta riconoscimento emozioni in **luoghi di lavoro e istituti di istruzione**. Quindi questo task si applica solo a contesti diversi (es. retail, sanita', sicurezza pubblica con eccezione).

### D) Deepfake (immagini/audio/video manipolati artificialmente)

**Soggetto obbligato**: deployer.

- [ ] Divulgazione che il contenuto e' generato/manipolato artificialmente
- [ ] Eccezioni:
  - Attivita' di contrasto autorizzate
  - Contenuto **manifestamente artistico, creativo, satirico, fiction o analoghi**: divulgazione limitata, modo che non ostacoli la fruizione

Pattern raccomandati:
- Watermark visibile/invisibile
- Caption "Contenuto AI-generated" o "Immagine sintetica"
- Per uso satirico in pubblicazione editoriale: nota a pie' di articolo o caption

### E) Testo AI per informazione pubblica (par. 4, secondo comma)

**Soggetto obbligato**: deployer.

- [ ] Verificare che il testo sia pubblicato per informare il pubblico su questioni di interesse pubblico. Solo allora verificare la divulgazione della generazione o manipolazione artificiale.
- [ ] Eccezioni:
  - Attivita' di contrasto autorizzate
  - Testo sottoposto a **revisione umana o controllo editoriale**, se una persona fisica o giuridica detiene la responsabilita' editoriale della pubblicazione.

In pratica:
- Bollettino pubblico su un rischio locale, generato da IA senza revisione o controllo editoriale: divulgazione richiesta.
- Bollettino sullo stesso tema con revisione umana o controllo editoriale e responsabilita' editoriale documentata: verificare l'eccezione.

### F) Modalita' di informazione (par. 5 - tutti i casi)

- [ ] Informazione fornita **al piu' tardi alla prima interazione/esposizione**
- [ ] Modo **chiaro e distinguibile**
- [ ] Conforme a requisiti di **accessibilita'** (WCAG, screen reader, lingua semplice)

## Output strutturato

```markdown
# Verifica obblighi trasparenza art. 50 - [nome sistema]

**Data verifica**: [data]
**Sistema**: [descrizione]
**Organizzazione**: [...]
**Ruolo**: [provider / deployer / entrambi]

## Categorie applicabili

| Categoria | Si/No | Soggetto obbligato |
|-----------|-------|---------------------|
| A) Chatbot / interazione persone | [SI/NO] | Provider |
| B) Generazione contenuti sintetici | [SI/NO] | Provider |
| C) Riconoscimento emozioni / cat. biometrica | [SI/NO] | Deployer |
| D) Deepfake | [SI/NO] | Deployer |
| E) Testo AI per informazione pubblica | [SI/NO] | Deployer |

## Verifica obblighi per ciascuna categoria applicabile

[per ogni Si dalla tabella, riportare gli specifici obblighi e lo stato]

### Categoria [X]
- [ ] Obbligo 1: stato + note
- [ ] Obbligo 2: stato + note

## Eccezioni applicabili?

- Attivita' di contrasto autorizzate: [Si/No + base]
- Ovvieta' (cat. A): [Si/No + valutazione]
- Contenuto artistico (cat. D): [Si/No + valutazione]
- Revisione editoriale (cat. E): [Si/No + valutazione]

## Modalita' di informazione (par. 5)

- [ ] Tempistica (prima interazione)
- [ ] Chiarezza e distinguibilita'
- [ ] Accessibilita' (WCAG, lingua, screen reader)

## Gap rilevati

[Lista]

## Raccomandazioni

[Lista]

## Sinergie

- **GDPR**: trattamento dati personali (informativa art. 13/14)
- **DSA** (Digital Services Act): per piattaforme online, obblighi paralleli
- **Direttiva ePrivacy**: per cookie/tracking nelle interazioni utente
- **Copyright DSM Directive 2019/790**: per generazione contenuti

## Sanzioni

Violazione art. 50: fino a **15M EUR o 3% del fatturato globale** (art. 99 par. 4).

## Limiti

- Standard tecnici per marcatura sintetici (cat. B) in via di sviluppo
- Linee guida Commissione C(2026) 5054 final: interpretazione non vincolante.
```

## Casi tipici

### ChatBot di customer service basato su GPT-4 in sito ecommerce
- Categoria A applicabile: provider del chatbot (azienda) deve informare
- Pattern: label "AI Assistant" + disclaimer iniziale = ovvieta' soddisfatta
- Categoria B da verificare per chi fornisce il **sistema** generativo; l'uso di un modello a monte non esonera automaticamente il fornitore del sistema.

### Sistema di videosorveglianza retail con analisi sentiment cliente
- Lecito? L'art. 5 lett. f vieta in lavoro e istruzione, non in retail
- Categoria C applicabile: deployer (retailer) informa clienti del funzionamento
- Cartello visibile + privacy policy

### App che genera deepfake video per intrattenimento (TikTok-like)
- Categoria D applicabile per deployer (app)
- Watermark visibile + caption "AI-generated"
- Per contenuti satirici: nota appropriata

### Newsletter commerciale B2B generata con IA
- La pubblicazione o l'assenza di revisione da sole non rendono applicabile il par. 4, secondo comma: verificare se lo scopo e' informare il pubblico su questioni di interesse pubblico.
- La marcatura tecnica del par. 2 resta una verifica distinta per il fornitore del sistema.

### Software di customer support AI per banche con voice biometrics per autenticazione
- Categoria A si (chatbot voce)
- Categoria C: verifica biometrica 1:1 NON e' categorizzazione, NON ricade in art. 50 par. 3
- Trattamento biometrico GDPR + AI Act (se non in Allegato III biometria)

## Limiti

- Standard tecnici (C2PA, watermarking) in evoluzione
- Eccezione "ovvieta'" e "responsabilita' editoriale" hanno margine interpretativo

## Esempi

Casi di regressione da valutare senza presumere altre eccezioni:

| Input | Esito da motivare |
|---|---|
| Sistema generativo immesso sul mercato il 31 luglio 2026 | Art. 111, par. 4: solo marcatura e rilevabilita' entro il 2 dicembre 2026. La disclosure del chatbot, se dovuta, dal 2 agosto. |
| Sistema generativo immesso sul mercato il 10 agosto 2026 | Art. 50, par. 2, gia' applicabile all'immissione; nessun transitorio al 2 dicembre. |
| Sistema solo messo in servizio prima del 2 agosto 2026, senza prova dell'immissione sul mercato | Non applicare automaticamente il transitorio: documentare il fatto e rinviare ogni dubbio al consulente. |
| Sistema ad alto rischio che interagisce direttamente con persone | Valutare l'art. 50, par. 1, anche se il capo III e' pertinente; il par. 6 non esenta. |
| Bollettino pubblico su un rischio locale, senza revisione | Art. 50, par. 4, secondo comma: divulgazione. Diverso il caso con revisione o controllo e responsabilita' editoriale. |
| Solo editing standard senza modifiche sostanziali | Verificare e documentare l'eccezione del par. 2, senza trasferirla agli altri obblighi. |
