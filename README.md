# Peek7M - Anteprima P7M

**Publisher: McNewell · versione 2.3.0**

Peek7M apre in anteprima e verifica:
- file firmati digitalmente **`.p7m`**;
- **fatture elettroniche XML**;
- **bilanci d'esercizio XBRL**;
- **PDF**.

Non serve scaricare gli allegati né installare altri programmi. È disponibile come **estensione per Google Chrome** (Outlook sul web e Gmail) e come **programma per Windows e macOS**.

## Scarica la versione desktop

| Sistema | Download |
|---|---|
| Windows 10 e 11 | [Peek7M-Windows.zip](https://github.com/marco9lli/Peek/releases/latest/download/Peek7M-Windows.zip) |
| macOS 11 o successivo (Apple Silicon e Intel) | [Peek7M-macOS.zip](https://github.com/marco9lli/Peek/releases/latest/download/Peek7M-macOS.zip) |

Tutte le versioni e le novità: [Releases](https://github.com/marco9lli/Peek/releases).

### Installazione su Windows
1. Estrai lo zip (tasto destro › **Estrai tutto…**). `Peek7M.exe` e `WebView2Loader.dll` devono restare nella stessa cartella.
2. Avvia `Peek7M.exe`. Il programma non è ancora firmato digitalmente: se compare «Windows ha protetto il PC», scegli **Ulteriori informazioni › Esegui comunque**.
3. Fai clic su **Installa**. Non servono permessi di amministratore. Peek7M si aggiunge al menu Start e si registra per aprire con un doppio clic:
   - i file `.p7m`, `.xbrl` e `.xbr`;
   - le fatture `.xml` e i PDF, fra le app di «Apri con».
4. Per aprire sempre le fatture `.xml` con Peek7M: **Impostazioni › Fatture elettroniche XML › Imposta come predefinita**.

Disinstallazione: **Impostazioni di Windows › App › App installate › Peek7M › Disinstalla**.

### Installazione su macOS
1. Apri lo zip e trascina **Peek7M.app** nella cartella **Applicazioni**.
2. Al primo avvio macOS avvisa che l'app non è notarizzata da Apple. Scegli **Fine**, poi apri **Impostazioni di Sistema › Privacy e sicurezza** e fai clic su **Apri comunque**. Serve una volta sola.
3. I file `.p7m`, `.xbrl` e `.xbr` si aprono con un doppio clic. Per le fatture `.xml` e i PDF: tasto destro sul file › **Ottieni informazioni › Apri con: Peek7M › Modifica tutto…**.

L'interfaccia si apre in una finestra di Google Chrome, Microsoft Edge, Brave o Chromium, se installati, altrimenti nel browser predefinito. La finestra è collegata solo al programma sul Mac (indirizzo 127.0.0.1), mai a internet. Peek7M resta nel Dock: per chiuderlo, tasto destro sull'icona › **Esci**.

Disinstallazione: trascina Peek7M.app dalla cartella Applicazioni al Cestino.

## Estensione per Google Chrome

L'estensione aggiunge il pulsante **Anteprima** accanto agli allegati in **Outlook sul web** e in **Gmail**, per i file `.p7m`, `.xml` e `.xbrl`, e per i `.pdf` se attivi «Anteprima PDF». Dal popup dell'estensione:
- scegli su quali siti funziona. Gmail si attiva con l'interruttore «Gmail»: la prima volta Chrome chiede il permesso per mail.google.com;
- attivi l'anteprima dei PDF;
- con **Installa versione desktop** scarichi la versione per il tuo sistema operativo.

## Cosa fa

- **Verifica firma** con esito immediato:
  - spunta verde con i nomi dei firmatari;
  - X rossa se il documento è stato alterato o la firma non è valida;
  - arancione se il certificatore non risponde (firma accettata con nota) o se il certificato oggi è scaduto.
- **Controlli della firma**: integrità del documento, certificato del firmatario, certificatore qualificato secondo l'elenco pubblico AgID e stato di revoca (OCSP o CRL).
- **Estrai PDF / XML / XBRL**: salva il documento senza la busta di firma. **Salva P7M** conserva il file originale con le firme.
- **Bilanci e fatture anche in PDF**: «Salva una copia» chiede **Come la vuoi salvare?**
  - **Stesso Formato XBRL / XML**: il file originale, con estensione `.xbrl` o `.xml`;
  - **Salva in formato PDF**: il bilancio impaginato in A4 come quelli depositati al registro delle imprese (frontespizio, prospetti, nota integrativa, «Pag. n di N»), oppure la fattura così come la vedi;
  - la stampa del bilancio usa le stesse pagine.
- **Fatture elettroniche FatturaPA** con due fogli di stile inclusi, **Ministeriale** e **AssoSoftware**, da cambiare con un clic.
- **Bilanci XBRL** come prospetti leggibili, con le etichette della tassonomia italiana dei principi contabili (PCI 2018-11-04) e i due esercizi a confronto:
  - informazioni generali;
  - stato patrimoniale e conto economico;
  - rendiconto finanziario;
  - prospetti e testi della nota integrativa.
- Firme multiple e controfirme, buste annidate (`.p7m.p7m`), marche temporali, file in Base64.

## Privacy

- I documenti vengono elaborati **solo sul computer, in memoria**, e non vengono mai inviati a server esterni.
- Nessuna raccolta di dati, nessun cookie, nessuna statistica d'uso inviata. L'estensione conta solo quanti documenti hai aperto, per la finestra «Offrimi un caffè»: il numero resta sul computer e si cancella con «Non mostrare più».
- Le verifiche online della firma (elenco AgID dei certificatori e servizio di revoca del certificatore) partono solo con il tuo consenso, chiesto una volta sola. Al certificatore viene inviato solo il numero di serie del certificato, mai il documento.
- L'informativa completa si apre dal pulsante **Privacy Policy** dell'estensione e dei programmi.

## Offrimi un caffè

Peek7M è gratuito e sviluppato nel tempo libero da una sola persona: nessuna pubblicità, zero tracciamento e file elaborati solo in locale. Se ti è utile, puoi sostenerlo:
- con il pulsante **Offrimi un caffè**, che apre PayPal con l'importo che scegli, oppure su [paypal.me/marco9lli](https://paypal.me/marco9lli);
- con [**GitHub Sponsors**](https://github.com/sponsors/marco9lli);
- lasciando una [recensione sul Chrome Web Store](https://chromewebstore.google.com/detail/kiiimgheamgdklmaaclhobpldpfgleod/reviews).

Nell'estensione la stessa finestra compare da sola quando arrivi a 20, 100, 500 e 1000 documenti aperti, e poi ogni 500, e ti mostra quanto tempo hai risparmiato. Dai 1000 documenti puoi scegliere **Non mostrare più**. Nessuna funzione dipende da una donazione.

## Contatti

Per domande o segnalazioni: markmcnewell@gmail.com

---

Peek7M è un progetto indipendente, non affiliato né approvato da Microsoft, Google, Apple o AssoSoftware. Outlook è un marchio di Microsoft Corporation; Gmail è un marchio di Google LLC; macOS è un marchio di Apple Inc. I componenti open source inclusi (licenze MIT, Apache 2.0 e BSD) sono elencati alla voce **Licenze** di ogni versione.
