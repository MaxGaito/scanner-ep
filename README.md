# Scanner documenti EP – guida di installazione

Web app per telefono che scansiona rapportini e formulari, propone il nome del file e salva il PDF in una cartella di OneDrive.

Due modalità di salvataggio:
- **Condividi** (predefinita, nessuna registrazione): il PDF si apre nel menu Condividi del telefono, si sceglie l'app OneDrive e la cartella. Serve l'app OneDrive installata sul telefono.
- **OneDrive diretto** (facoltativa): il PDF va nella cartella con un tocco. Richiede la registrazione su Microsoft Entra (punto 4) e i dati nelle Impostazioni.

## 1. File dell'app

| File | Funzione |
|---|---|
| `index.html` | l'app completa |
| `manifest.webmanifest`, `sw.js` | permettono di aggiungerla alla schermata Home |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | icone |

Nessun file contiene password o chiavi: i dati riservati si inseriscono nelle Impostazioni dell'app e restano salvati solo sul telefono.

## 2. Pubblicare l'app (serve un indirizzo https)

Opzione consigliata per iniziare, GitHub Pages (gratuito):

1. Crea un account su github.com.
2. Nuovo repository, ad esempio `scanner-ep` (pubblico).
3. Sul computer scarica lo zip `scanner-ep.zip` ed estrailo (tasto destro → "Estrai tutto…"): ottieni la cartella `scanner-ep` con 7 file. Su GitHub, nel repository, scegli "Add file" → "Upload files" e trascina i 7 file contenuti nella cartella (non la cartella stessa: `index.html` deve stare nella pagina principale del repository) → "Commit changes".
4. Settings → Pages → Source: "Deploy from a branch", Branch: `main`, cartella `/ (root)` → Save.
5. Dopo 1-2 minuti l'app è su `https://<tuo-utente>.github.io/scanner-ep/`. Annota questo indirizzo esatto, con la barra finale.

In alternativa l'IT può pubblicarla su Azure Static Web Apps o su un server aziendale con https.

## 3. Cartella su OneDrive

1. Apri OneDrive (web o PC) con l'account aziendale.
2. In "I miei file" crea la cartella, ad esempio `Scansioni documenti`.
3. Il percorso da inserire nell'app è relativo a "I miei file": `Scansioni documenti` (oppure `Cartella/Sottocartella`).
4. Sul computer, se OneDrive è sincronizzato, i PDF compaiono da soli in quella cartella.

## 4. Registrare l'app su Microsoft Entra (solo per OneDrive diretto)

Salta questo punto se usi la modalità Condividi.

Serve un account aziendale Microsoft 365. Se l'azienda non permette agli utenti di registrare app, questi passaggi li fa l'IT.

1. Vai su https://entra.microsoft.com → Identità (o "Entra ID") → Applicazioni → Registrazioni app → Nuova registrazione.
2. Nome: `Scanner documenti EP`.
3. Tipi di account supportati: "Solo account in questa directory organizzativa (tenant singolo)".
4. URI di reindirizzamento: piattaforma **Applicazione a pagina singola (SPA)**, valore = indirizzo dell'app del punto 2 (es. `https://<tuo-utente>.github.io/scanner-ep/`). Deve coincidere esattamente, barra finale compresa.
5. Registra.
6. Nella pagina "Panoramica" copia **ID applicazione (client)** e **ID della directory (tenant)**.
7. Autorizzazioni API → Aggiungi un'autorizzazione → Microsoft Graph → Autorizzazioni delegate → seleziona `Files.ReadWrite` e `offline_access` → Aggiungi.
8. Se il tenant lo richiede, un amministratore preme "Concedi consenso amministratore per …".

Non serve creare alcun segreto client.

## 5. Chiave per la lettura automatica (facoltativa, a pagamento)

L'app funziona gratis senza chiave: bordi, tipo e campi si impostano a mano. La lettura automatica usa l'API di Claude, a pagamento a consumo e separata dagli abbonamenti Claude; serve un credito prepagato.

1. Vai su https://console.anthropic.com (verifica prima con l'IT se esiste già un account aziendale).
2. API Keys → Create Key, nome `scanner-ep`.
3. Imposta un limite di spesa mensile sull'area di lavoro.
4. Copia la chiave: si vede una volta sola.

Senza chiave l'app funziona lo stesso, ma tipo, codici e targa vanno inseriti a mano.

## 6. Installare sul telefono

- Android (Chrome): apri l'indirizzo → menu ⋮ → "Installa app" o "Aggiungi a schermata Home".
- iPhone (Safari): apri l'indirizzo → Condividi → "Aggiungi alla schermata Home".

Su iPhone l'app installata ha dati separati da Safari: fai la configurazione aprendo l'app dall'icona.

## 7. Configurare l'app

1. Tocca ⚙ (Impostazioni).
2. Uso gratuito: lascia vuoto il campo «Chiave API Anthropic». Con lettura automatica: incolla la chiave (per non digitarla, inviala a te stesso via mail o Teams e copiala dal telefono).
3. Modalità Condividi: lascia vuoti i campi della sezione «OneDrive diretto» e premi "Salva impostazioni".
4. Solo per OneDrive diretto: incolla ID applicazione, ID directory e percorso della cartella; controlla che l'"URI di reindirizzamento" mostrato sia identico a quello registrato su Entra; "Accedi a Microsoft"; "Verifica cartella" (deve comparire «Cartella trovata»); "Salva impostazioni".
5. Fai una scansione di prova.

## 8. Uso

1. "Scansiona documento" → scatta la foto.
2. Senza chiave API: trascina i 4 cerchi sugli angoli del foglio → Applica → scegli il tipo → scrivi sigla o codice e targa. Il nome si compone da solo.
   Con chiave API: l'app ritaglia e raddrizza la pagina, riconosce il tipo e propone il nome.
3. I campi in giallo sono letti con incertezza: controllali. Puoi correggere ogni campo, cambiare tipo, ritagliare a mano, ruotare o aggiungere pagine.
4. Modalità Condividi: "Salva / Condividi" → "Condividi" → scegli OneDrive → scegli la cartella → Carica. Su iPhone puoi anche usare "Salva in File" → OneDrive. In alternativa "Scarica il PDF".
5. Modalità OneDrive diretto: "Salva su OneDrive". Se il nome esiste già, l'app chiede se salvare con un nome diverso o sostituire.

## Limiti noti della versione 1

- Modalità OneDrive diretto: l'accesso a Microsoft dura circa 24 ore (regola Microsoft per le app senza server): poi basta toccare "Accedi"; la scansione in corso non si perde.
- Serve la connessione internet per lettura e salvataggio.
- Il riconoscimento dei bordi lo fa l'IA dopo lo scatto, non in tempo reale nel mirino.
- Le foto vengono inviate all'API di Anthropic: verificare con IT/DPO la compatibilità con le regole aziendali sui dati (GDPR).
