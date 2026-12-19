# Scanner documenti EP – guida di installazione

Web app per telefono che scansiona rapportini e formulari, propone il nome del file e salva il PDF in una cartella di OneDrive.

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
3. "Add file" → "Upload files" → carica tutti i file della cartella → "Commit changes".
4. Settings → Pages → Source: "Deploy from a branch", Branch: `main`, cartella `/ (root)` → Save.
5. Dopo 1-2 minuti l'app è su `https://<tuo-utente>.github.io/scanner-ep/`. Annota questo indirizzo esatto, con la barra finale.

In alternativa l'IT può pubblicarla su Azure Static Web Apps o su un server aziendale con https.

## 3. Cartella su OneDrive

1. Apri OneDrive (web o PC) con l'account aziendale.
2. In "I miei file" crea la cartella, ad esempio `Scansioni documenti`.
3. Il percorso da inserire nell'app è relativo a "I miei file": `Scansioni documenti` (oppure `Cartella/Sottocartella`).
4. Sul computer, se OneDrive è sincronizzato, i PDF compaiono da soli in quella cartella.

## 4. Registrare l'app su Microsoft Entra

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

## 5. Chiave per la lettura automatica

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
2. Incolla ID applicazione, ID directory, percorso della cartella e chiave API. Per non digitarli, invia i valori a te stesso via mail o Teams e copiali dal telefono.
3. Controlla che l'"URI di reindirizzamento" mostrato sia identico a quello registrato su Entra.
4. "Accedi a Microsoft" → accedi con l'account aziendale → accetta le autorizzazioni.
5. "Verifica cartella" → deve comparire «Cartella trovata».
6. "Salva impostazioni" e fai una scansione di prova.

## 8. Uso

1. "Scansiona documento" → scatta la foto.
2. L'app ritaglia e raddrizza la pagina, riconosce il tipo e propone il nome.
3. I campi in giallo sono letti con incertezza: controllali. Puoi correggere ogni campo, cambiare tipo, ritagliare a mano, ruotare o aggiungere pagine.
4. "Salva su OneDrive". Se il nome esiste già, l'app chiede se salvare con un nome diverso o sostituire.

## Limiti noti della versione 1

- L'accesso a Microsoft dura circa 24 ore (regola Microsoft per le app senza server): poi basta toccare "Accedi"; la scansione in corso non si perde.
- Serve la connessione internet per lettura e salvataggio.
- Il riconoscimento dei bordi lo fa l'IA dopo lo scatto, non in tempo reale nel mirino.
- Le foto vengono inviate all'API di Anthropic: verificare con IT/DPO la compatibilità con le regole aziendali sui dati (GDPR).
