# PROGRESS — My Statistics (A.S.D. Fiamma Monza 1970)

Documento di avanzamento del progetto. **Va aggiornato ad ogni nuova funzione,
opzione o modifica di configurazione** (regola registrata anche in CLAUDE.md).
Documentazione completa (manuale utente + tecnica): PDF "MyStatistics_Documentazione"
del 25/05/2026, archiviato in OneDrive `MyStatistics/Docs/`.

## Riferimenti rapidi
| Voce | Valore |
|------|--------|
| URL app | https://massimovassalli643-ship-it.github.io/mystatistics/ |
| Repository GitHub | github.com/massimovassalli643-ship-it/mystatistics (branch `main`, GitHub Pages) |
| Cartella locale | `C:\Users\maxvas\claude-test\mystatistics` |
| Frontend | `index.html` unico (HTML + CSS + JS inline), zero build, PWA landscape per iPad |
| Backend | Google Apps Script "MyStatisticsBackend" — copia di riferimento in `backend/Code.gs` |
| Deployment attivi | Situazione al 20/09/2026 sera (da Gestisci deployment): attivi **"v5.3 - OCR numeri d…"** (quello usato dall'iPad: risponde v5.3) e due "v5 (13/09/2026)…" portati da Max alla versione 17 (v5.3) la sera del 20/09/2026; **"Senza titolo"** (ex deployment dell'iPad, v5.2) è stato **archiviato** e non risponde più; archiviati anche "v5.2 - ping GET c…" e le versioni v4.x. Un deployment archiviato non risponde: prima di archiviarne uno, controllare che non sia l'URL salvato sull'iPad |
| Database | Google Sheets "My Statistics - Fiamma Monza 2026 2027" (tab Partite, Statistiche, Eventi, Marcatrici, ATLETE = elenco tesserate, compilato a mano, Comandi = coda dei comandi vocali, creato dal backend v5.8) |
| OCR | API Anthropic, modello `claude-sonnet-5-5` (da backend v6.7), chiave in Script Properties `CLAUDE_API_KEY` |
| Chiavi localStorage | `mystatistics_matches_v2` (storico), `mystatistics_sheets_url` (URL backend), `mystatistics_atlete` (copia dell'elenco tesserate), `mystatistics_voice_token` / `mystatistics_voice_on` (comandi vocali: token e attivazione), `mystatistics_voice_done` (ultimi 200 comandi vocali già elaborati) |
| Comandi vocali | Guida completa (scorciatoia Watch, frasi, checklist): `COMANDI_VOCALI.md`. Token in Script Property `VOICE_TOKEN` e nelle Impostazioni dell'iPad, **mai nel repository** |
| Cartella distinte su Drive | `My Drive / From Dropbox / CI Fiamma monza prima squadra / Distinte` (letta dal backend, ID in Script Property `DISTINTE_FOLDER_ID`) |

## Stato attuale: v3.55 + backend v6.8 - Cartellino al Mister avversario (13/12/2026)

- In Ammonizione ed Espulsione il "Soggetto" Calciatrice / **Staff** ora c'è anche per la squadra avversaria: lo staff contiene solo **Mister** (costante `OPP_STAFF`), già selezionato. In cronaca compare solo "Mister", senza ruolo.
- Il riquadro "Staff Fiamma Monza" del riepilogo conta solo i cartellini della Fiamma; quello del Mister avversario compare nella cronaca e nei totali degli eventi.
- **Staff Fiamma** (`FIAMMA_STAFF`): Marco Silani (Allenatore) al posto di Giacomo Gaggiani; aggiunto Oliviero Gritti (Direttore sportivo). I vecchi cartellini a Gaggiani restano nelle rispettive partite. A voce "giallo Gritti" va all'atleta Gritti: per Oliviero serve "giallo staff Gritti".
- Solo frontend, `Code.gs` invariato. Il Mister avversario non si assegna da Apple Watch (come prima, a voce lo staff è solo Fiamma).
- **Provato** nel browser del PC; **non provato** su iPad. **Pubblicata** il 13/12/2026 (push su `main`).

## Stato precedente: v3.54 + backend v6.8 - Foto delle distinte conservate (anche su Drive) e stampabili; nuovi tentativi OCR (12/12/2026)

### Foto delle distinte
- Ogni foto (Scatta foto, Libreria foto, immagine da Drive; non i PDF) viene conservata sul dispositivo in IndexedDB (`mystatistics_distinte`), **prima** della lettura OCR, quindi anche se la lettura fallisce. Copia ridotta a 2400 px, JPEG.
- Tasto **📋 Distinte** in Home (tutte), nel setup e nel riepilogo (solo quella partita): **Stampa**, **Condividi**, **Elimina**. Eliminando una partita si eliminano le sue foto.
- **Copia su Drive** (backend v6.8, action `saveDistintaDef`): ogni foto finisce in `My Drive / From Dropbox / CI Fiamma monza prima squadra / Distinte definitive` (cartella creata il 12/12/2026), nome `AAAA-MM-GG_HHMMSS_<partita>_<squadra>.jpg`. Senza rete o con backend vecchio resta "⏳ Da inviare" e riprova da sola (lettura successiva, apertura app, ritorno della rete, 📋 Distinte). Eliminare sul dispositivo non elimina da Drive.
- La copia in "Distinte squadre avversarie" (v6.1) resta com'era.
- **Pubblicato** il 12/12/2026: `Code.gs` v6.8 (versione 72) sui 4 deployment, ping 6.8 su tre (il quarto chiede l'accesso Google, come prima); app v3.54 con push su `main`. `BACKEND_MIN_VERSION` = 6.8.
- Limiti: l'elenco 📋 Distinte è solo di quel dispositivo (non entra in Esporta, Importa né Sheets). Le distinte caricate prima della v3.54 non ci sono.
- **Provato** nel browser del PC (salvataggio, elenco, ricarica, eliminazione; stampa e backend simulati; `handleSaveDistintaDef` con Drive finto in node). **Non provato** su iPad, su carta né col Drive vero.

### Nuovi tentativi OCR

- **Problema**: di nuovo, con "Scatta foto" il backend non ha risposto; la stessa distinta dal rullino è andata subito. Causa **non confermata**; ipotesi: al ritorno dalla fotocamera iOS fa cadere la prima richiesta.
- **Fix**: `postOcr` ritenta fino a 2 volte (`OCR_RETRY_DELAYS_MS`: 2 s, 5 s) solo sugli errori di rete, per Scatta foto, Libreria foto e immagini da Drive. Se la richiesta era arrivata e si è persa solo la risposta, l'OCR viene pagato due volte (circa $0,04). Backend invariato.
- **Non provato** su iPad.

## Stato precedente: v3.53 - Cronometro: conferma e tasto Indietro (06/12/2026)

- **Problema** (partita 06/12): un "Prossimo" di troppo tra primo e secondo tempo faceva saltare il periodo (2° tempo -> supplementari -> Partita conclusa); da lì lo Start non partiva più e non c'era modo di tornare indietro.
- **Fix**: dopo un "Prossimo" il tasto resta bloccato 3 s (`NEXT_PERIOD_LOCK_MS`) e "Prossimo" salta i supplementari (1° tempo -> 2° tempo -> Partita conclusa), così un secondo tocco non salta un altro periodo; nuovo tasto **⏮ Indietro** (con conferma) che torna al periodo precedente e ripristina il tempo già giocato (`timer.elapsedByPeriod`). Backend invariato.
- **Non provato** su iPad. Da pubblicare (push su `main`).

## Stato precedente: backend v6.7 - Nuovo modello OCR (02/12/2026)

- **Problema**: caricando una distinta, errore 404: `claude-sonnet-4-5` ritirato il 30/11/2026.
- **Fix**: `CLAUDE_MODEL` = `claude-sonnet-5-5`, `thinking: between_tools`, `max_tokens` 8000, `fallbacks: "default"` (header `CLAUDE_BETA`), rifiuto segnalato. Frontend invariato.
- **Pubblicato** il 02/12/2026 sui 4 deployment (versione 71). `testOcrDiretto()`: HTTP 200. Distinta sintetica 3024x4032: 20/20 nomi e 20/20 numeri di maglia, circa 8 s.
- **Non provato**: foto vera dal rullino dell'iPad.

## Stato precedente: v3.52 + backend v6.6 - Avviso iPad scollegato e recupero comandi Watch (02/12/2026)

- **Problema** (partita 29/11): l'iPad (in hotspot dall'iPhone) ha perso la rete; dal Watch il ✅ arrivava comunque, e 7 comandi dalle 19:43 in poi non sono mai stati ritirati. L'unico segnale era la riga "Watch non collegato".
- **Avviso grande**: dopo `VOICE_OFFLINE_MS` (20 s) senza risposta, barra rossa lampeggiante in alto con il tempo trascorso (✕ la nasconde fino al prossimo scollegamento). Ogni richiesta ha un limite di `VOICE_TIMEOUT_MS` (15 s).
- **Recupero**: i comandi non ritirati entro 2 minuti diventano `scaduto` e tornano all'app (per 24 ore). Barra "N comandi da recuperare" → finestra con frase, ora, minuto proposto dal cronometro (modificabile), avviso se c'è già un evento dello stesso tipo entro 5 minuti, "Registra" / "Scarta". Funziona anche a partita conclusa (riepilogo o modifica). "Annulla" dettato non si recupera.
- **Cronometro**: avvii, pause e cambi di periodo sono salvati in `timer.log` (serve per il minuto). Partite iniziate con versioni precedenti: il minuto va scritto a mano.
- **Provato** con backend simulato (node) e fetch simulato nel browser. **Non provato** su iPad con Watch e backend vero.
- **Pubblicato** il 02/12/2026: `Code.gs` v6.6 (versione 70) sui 4 deployment attivi; il ping risponde 6.6 su tre, il quarto chiede l'accesso Google (impostato su "Chiunque abbia un Account Google"). `BACKEND_MIN_VERSION` = 6.6.

## Stato precedente: v3.49 - Dashboard: riquadri a scomparsa (15/11/2026)

- **Dashboard › Analisi gol subiti**: i riquadri **"⚡ Episodi ravvicinati"** e **"👥 Chi era in campo quando subiamo"** sono chiusi di default e si aprono col pulsante "Apri ▾" / "Chiudi ▴" (44 px). Nella vista singola partita vale lo stesso per "🥅 Gol per gol: chi era in campo" e "👥 Chi era in campo, tratto per tratto" (stessa chiave `field`).
- Implementazione: classe `gs-fold` / `gs-open`, stato in `gsOpenCards` (sopravvive ai ridisegni, si azzera al riavvio), `toggleGsFold(key)`. Il riquadro a tutto schermo (`openCardZoom`) e il **Report PDF** (`buildGraphicReport`, che imposta `gsOpenCards` a true e poi ripristina) li mostrano sempre aperti; il pulsante è nascosto nel PDF.

## Stato precedente: backend v6.5 - Fix "Backend occupato" dal Watch (15/11/2026)

- **Problema** (partita 15/11, 14:30-16:15): dal Watch compariva "❌ Backend occupato, riprova" dopo qualche secondo. Le esecuzioni `doPost` della giornata durano tutte 1-3,5 s e nessuna è fallita: non è l'attesa di 15 s del blocco (`waitLock`), ma un'eccezione immediata di `LockService`, che il vecchio `catch` nascondeva dietro lo stesso messaggio.
- **Fix** (`handleVoiceRequest`): il comando `voice` del Watch (solo `appendRow` in coda) non dipende più dal blocco: lo prova per 2 s e, se non c'è, procede lo stesso. Poll e ack: 3 tentativi da 4 s, errore reale in `console.error` e nel messaggio ("Backend occupato, riprova (…)"), così la prossima volta la causa si legge. `VOICE_SCAN_ROWS` 300 → 60 (i comandi scadono dopo 2 minuti).
- **Da pubblicare**: `Code.gs` v6.5 su **tutti** i deployment. `BACKEND_MIN_VERSION` resta 6.4 (l'app non cambia).

## Stato precedente: v3.48 + backend v6.4 - Tiro in porta avversario da Apple Watch (15/11/2026)

- **Comandi vocali**: "tiro in porta avversario nello specchio" / "tiro avversario fuori dallo specchio" registrano l'evento `shot` della squadra avversaria; senza squadra resta la Fiamma. Se si dicono sia fiamma sia avversario: errore "Squadra ambigua". Backend `parseVoiceCommand` (`team: 'fiamma'|'avversario'`), app: ramo `cmd.type === 'shot'` di `runVoiceCommand`. `VOICE_TEST_PHRASES`: 38 frasi, tutte ok.
- **Da pubblicare**: `Code.gs` v6.4 su **tutti** i deployment (`BACKEND_MIN_VERSION = 6.4`).

## Stato precedente: v3.47 - Tiro in porta anche per la squadra avversaria (15/11/2026)

- **Modale "Tiro in porta"**: torna il campo **Squadra** (default Fiamma, `ourSideOf`) oltre a minuto/tempo ed Esito (nello specchio / fuori). L'evento `shot` ha `team` = lato scelto; gli eventi vecchi (solo Fiamma) restano validi.
- **Silos**: nuovo silo "Tiri in porta avversarie" accanto a quello Fiamma (griglia silos da 5 a 6 colonne, `SILOS` con `['shot','opp']`).
- **`shotCounts(m, side)`**: conteggio per squadra (senza `side` somma entrambe). Riquadro di riepilogo partita con una riga per squadra; Excel Riepilogo con 4 righe (Casa/Ospite, specchio/fuori); Dashboard e Report con gruppi Fiamma/Avversarie e colonne avversarie nella tabella per partita (`oppShotsOn`/`oppShotsOff`).
- **Non incluso**: comandi vocali da Watch (restano solo Fiamma, backend invariato v6.3).

## Stato precedente: v3.46 - Tiro in porta da Apple Watch (08/11/2026)

- **Comandi vocali**: "tiro in porta nello specchio" e "tiro in porta fuori dallo specchio" registrano l'evento `shot` della Fiamma con il minuto del timer (backend **v6.3**, parser `parseVoiceCommand`; app: ramo `cmd.type === 'shot'` in `runVoiceCommand`). Dato di squadra: niente giocatrice né squadra da risolvere. Accettate anche le varianti "nello specchio" da solo, "tiro fuori" e "tiro in porta fiamma nello specchio". Rifiutate: "tiro in porta" senza esito e con "avversario". "annulla" lo toglie come gli altri eventi da voce. 6 nuove frasi in `VOICE_TEST_PHRASES` (36 test, tutti ok in `testParserComandi()`).
- **Da pubblicare**: `Code.gs` v6.3 sui **4** deployment (la v6.2 è già online; `BACKEND_MIN_VERSION = 6.3`, finché non è pubblicata "Verifica versioni" segnala il backend vecchio).
- Solo il tiro è nuovo: stesso schema di v3.45 per Excel, riepilogo, Dashboard e Report.

## Stato precedente: v3.45 - Pulsante "Tiro in porta" e menù Dashboard leggibile (08/11/2026)

- **Nuovo pulsante 🎯 "Tiro in porta"** nella schermata partita, tra Goal e Giallo. Dato **di squadra, solo Fiamma Monza** (niente avversarie, niente tiratrice). La modale ha solo minuto/tempo (precompilati dal timer di partita come gli altri eventi) ed **Esito**: "Nello specchio" (default) o "Fuori dallo specchio". Evento `type: 'shot'` con `team` = lato Fiamma (`ourSideOf`) e `shotResult` (`'specchio'` | `'fuori'`), senza `player`; modificabile (✏️) ed eliminabile come gli altri.
- **Nuovo silo** "Tiri in porta Fiamma" sotto i pulsanti (griglia silos da 4 a 5 colonne, pulsanti da 6 a 7). I tiri non finiscono nella colonna destra.
- **Export Excel**: nel Riepilogo due righe (tiri nello specchio / fuori) e nel foglio Eventi la riga "Tiro in porta" con l'esito nelle note.
- **Riepilogo di ogni partita**: riquadro "🎯 Tiri in porta · FIAMMA MONZA" (totale, nello specchio, fuori, precisione %), visibile solo se in quella partita ne sono stati registrati (quindi dalla prossima settimana in poi).
- **Dashboard**: KPI "Tiri in porta" e riquadro "🎯 Tiri in porta" (barre specchio/fuori, % di precisione; in vista stagione anche la tabella per partita e la media). Contano solo le partite con tiri registrati (`shotCounts`): quelle precedenti non falsano la media. Nel **Report PDF** il riquadro è nella "Vista totale" e c'è la sezione dedicata "Tiri in porta".
- **Importa da Sheets** (nuovo pulsante in Home, backend **v6.2**, `BACKEND_MIN_VERSION = 6.2`): ogni sync scrive la partita completa in JSON nel foglio **`PartiteJSON`** (A id, B data, C salvata il, D… JSON a blocchi da 40000 caratteri, max 8) e la nuova action `partiteFull` (sola lettura) le restituisce. L'app aggiunge le partite mancanti; una già presente è sostituita solo se quella di Sheets è più recente (`editedAt`/`endedAt`) e quella locale è conclusa; una partita in corso locale non si tocca. Il sync scrive anche gli eventi "Tiro in porta" nel foglio Eventi.
- **Import automatico all'apertura**: `importFromSheets(true)` parte da sola come prima azione all'avvio dell'app, in background (nessun alert; riga di stato sotto i pulsanti della Home, errori e assenza di rete silenziosi). Non sostituisce mai la partita aperta. Le partite eliminate a mano (`deleteMatch`) sono ricordate in `localStorage` (`mystatistics_deleted`, ultime 500) e non vengono reimportate. Il pulsante "☁️ Importa da Sheets" resta per l'import manuale con riepilogo.
- **Da fare dopo il deploy**: pubblicare `Code.gs` v6.2 su **tutti e 3** i deployment, aggiornare l'app sull'iPad e **risincronizzare dall'iPad** le partite che devono arrivare sul desktop (quelle sincronizzate con versioni precedenti non hanno ancora il JSON). Poi sul desktop: Home → "☁️ Importa da Sheets". Nessun nuovo scope.
- **Non incluso**: tiri nei comandi vocali, nell'aggiunta evento in partita conclusa e nel foglio Statistiche di Sheets.
- **Fix Dashboard**: il menù a tendina "Vista" mostrava solo la prima voce perché le altre avevano testo bianco su sfondo chiaro del popup nativo; ora `.dash-select option` ha sfondo navy e testo bianco.
- Solo frontend.

## Stato precedente: v3.44 - Zoom dei riquadri: sfondo opaco, più largo, nomi squadra per intero (05/11/2026)

**Segnalazione di Max** (Chrome su desktop, monitor da 21"): nel riquadro "Quando subiamo, partita per partita" aperto a tutto schermo (1) i nomi delle squadre a sinistra erano tagliati ("C.s.d. Uesse Sa...") e non si capiva chi fosse l'avversaria; (2) il riquadro risultava trasparente e sotto restavano visibili, in filigrana, le altre schede della dashboard.

- **Non dipendeva dallo schermo dell'iPad**: il taglio avveniva nel codice (`gsMatchLabel` accorciava il nome a 16 caratteri) e la colonna dei nomi del grafico era larga fissa (`X0 = 176`), quindi succedeva su qualunque dispositivo; lo zoom ingrandiva solo il taglio.
- **Nuova `gsShortTeam(name)`**: toglie le sigle societarie (`C.S.D.`, `A.S.D.`, `S.S.D.`, `A.R.L.`, `ASD`, `SSDARL`, `POL.D.`…) e i codici numerici (`58287`), tenendo gli anni di fondazione. Esempi: "C.S.D. UESSE SARNICO 1908" → "Uesse Sarnico 1908"; "C.S. TREVIGLIESE S.S.D. A.R.L." → "Trevigliese"; "58287 A.C.D. CAVENAGO" → "Cavenago"; "POL.D. CITTA DI SEGRATE" → "Citta Di Segrate". Tetto a 26 caratteri (poi "…"), se il nome resta vuoto si usa l'originale. Vale per tutte le viste che usano l'etichetta partita (grafico, "Episodi ravvicinati", "Gol per gol").
- **Grafico stagione** (`gsSeasonSvg`): colonna dei nomi più larga (`X0 = 262`, larghezza `W = X0 + 604`) e font dei nomi 13 px, così "13/09 Womens Soccer Team Brescia (C) 0–1" sta per intero.
- **Zoom** (CSS `.card-zoom-*`): overlay **opaco** (`#060c22`, prima `rgba(…,0.94)`, che lasciava intravedere la pagina sotto) e pannello fino a **1600 px** (prima 1100).
- **Provato** (browser, 8 partite di prova con gli stessi nomi di squadra e gli stessi minuti dei gol, senza nomi di giocatrici): zoom a 1700 px con nomi completi e sfondo pulito; riquadro normale a 1180 px (iPad) leggibile; nessun errore in console.
- Solo frontend.

## Versione precedente: v3.43 - Diagnostica errore di rete su "Scatta foto" (01/11/2026)

**Contesto**: Max riferisce che con "Scatta foto" (iPad) compariva "Nessuna risposta dal backend" (fetch fallita), mentre da "Libreria foto" la stessa distinta si caricava. Il percorso di invio è identico: cambia l'immagine in ingresso (foto piena della fotocamera vs file di libreria) o il comportamento di iOS (pagina scaricata dopo la fotocamera). Causa **non confermata**.

- `handleOcr`: se l'errore è di rete, sotto il messaggio compare "Dettaglio: file X MB tipo · N immagini · invio Y MB · preparazione Z s · dopo T s". Se la pagina si ricarica non si vede nulla e lo stato (partita, rosa) risulta perso.
- Intanto la strada sicura sull'iPad è "Libreria foto".
- Da fare: prova sull'iPad con "Scatta foto" e annotare il dettaglio.

## Versione precedente: v3.42 - Correzione del numero di maglia in una partita conclusa (26/10/2026)

### Novità v3.42 (26/10/2026)

**Richiesta di Max**: il 25/10 (partita col Pavia) l'OCR ha letto male due
numeri scritti a mano (Gargaro Emma 4 invece di 7, Guidi Sofia 17 invece di
12). In modalità modifica mancava un modo guidato per correggere il numero di
un'atleta già presente.

- **Modale "➕ Atleta" in modalità modifica** (partita conclusa): titolo
  "✏️ Correggi numero di maglia", il menu parte da "— Scegli la calciatrice —"
  (entrambe le squadre, con il selettore squadra), "➕ Nuova calciatrice" è in
  fondo, "Salva correzione" resta spento finché non se ne sceglie una. A
  partita in corso la modale è quella di prima. La correzione usava già
  `confirmAddPlayer` / `relinkPlayerRefs`, ma il menu partiva da "Nuova
  calciatrice" e sembrava servire solo ad aggiungere.
- **Doppioni**: blocco della v3.41 nella stessa squadra della stessa partita
  ("⛔ Il numero X è già assegnato a …", nessun salvataggio). Squadre diverse
  possono avere lo stesso numero.
- **Propagazione** (`relinkPlayerRefs`): rosa della partita, formazione,
  eventi (marcatrice, assist, cartellini, rigori parati, entrate/uscite) e ora
  anche le **statistiche corrette a mano** nel riepilogo (`statsOverrides`,
  chiave "numero_nome": prima andavano perse in silenzio). Punteggio, minuti e
  altri dati non cambiano. Gli eventi salvano una copia `{ num, name }`
  dell'atleta (nessun id); il testo "Entra 17 GUIDI SOFIA" si compone solo a
  video e nella sincronizzazione.
- **Solo per la partita**: non esiste una rosa generale con i numeri (foglio
  ATLETE = solo nomi; ogni partita ha la rosa della sua distinta), quindi la
  correzione non tocca le altre partite. La Dashboard raggruppa per nome.
- **"Ultima modifica"** aggiornata subito a ogni correzione (`markPlayerFix`);
  con "↩️ Torna al riepilogo" la partita si **risincronizza da sola** su Sheets
  (`state.pendingResync`; solo se c'è stata una correzione atleta). Il backend
  cancella e riscrive le righe con lo stesso id partita: nessun duplicato,
  `Code.gs` invariato. Senza rete resta il tasto "Sincronizza" lampeggiante.
  `syncToSheets(btnEl)` accetta il pulsante come parametro.
- **Provato** (26/10/2026, browser 1180×820 con backend v6.1 simulato
  in memoria, partita conclusa costruita sul caso Pavia): Guidi → 4 bloccato
  ("già assegnato a GARGARO EMMA"), nessuna modifica; Gargaro 4 → 7 e Guidi
  17 → 12: rosa, formazione, 5 eventi, statistiche (g1 a1 y1 / g1, minuti 80 e
  60) e correzione manuale dei minuti spostata su `12_GUIDI SOFIA`; punteggio
  2-1 invariato; Pavia: Neri → 17 bloccato (Bruni), Neri → 7 consentito (altra
  squadra); nessun doppione nelle due rose. "Torna al riepilogo" → 1
  sincronizzazione automatica, "Ultima modifica" aggiornata; seconda
  sincronizzazione manuale → sempre 1 riga Partite, 9 Statistiche, 5 Eventi,
  con i numeri nuovi. Uscita dalla modalità modifica senza correzioni → nessuna
  sincronizzazione automatica. Modale a partita in corso invariata.


### Novità v3.41 (25/10/2026)

Due atlete della stessa squadra non possono avere lo stesso numero di maglia.

- **Correzione a mano** (riga della rosa `confirmRosterRow` e modale "➕ Atleta"
  in correzione o aggiunta): se il numero è già di un'altra atleta compare
  "⛔ Il numero X è già assegnato a …" e la modifica non viene salvata (la riga
  resta in modifica).
- **Caricamento distinta** (`applyOcrResult`):
  - i numeri prestampati non vengono assegnati se il numero è già di
    un'atleta in rosa non presente in questa lettura (altro scatto o
    inserimento a mano);
  - un numero letto dall'OCR già di un'altra atleta non sovrascrive quello
    esistente (atleta già in rosa) oppure resta vuoto (atleta nuova); conta nei
    "numeri già usati: da inserire a mano";
  - se alla fine la rosa contiene doppioni: "⚠️ N numeri di maglia doppi" nel
    messaggio e avviso con l'elenco (`warnDuplicateNumbers`).
- Helper nuovi: `findDuplicateNumbers`, `numberTakenIn`,
  `duplicateNumberMessage`, `warnDuplicateNumbers`.
- **Provato** (node, logica frontend simulata): prestampato già occupato →
  vuoto; numero OCR doppione → vuoto; rosa già con un doppione → avviso con
  l'elenco. Sintassi dello script verificata.
- Solo frontend.

## Versione precedente: v3.40 + backend v6.1 - Copia distinte avversarie su Drive (18/10/2026)

- **Richiesta di Max**: la distinta di una squadra avversaria caricata da foto o da file va copiata su Drive in `G:\My Drive\From Dropbox\CI Fiamma monza prima squadra\Distinte squadre avversarie`.
- **Frontend** (`saveOpponentDistinta`): dopo la lettura OCR di "Scatta foto", "Libreria foto" e "Carica file"/"Sfoglia dal dispositivo", se il nome squadra letto NON e' la Fiamma (`teamOverlap` con `OUR_TEAM_NAME`), manda l'originale al backend (action `saveDistinta`). Non vale per le distinte gia' lette dalla cartella Drive. Un errore non tocca la rosa gia' caricata: compare solo l'avviso "Copia NON salvata". `BACKEND_MIN_VERSION` = 6.1.
- **Backend v6.1** (`handleSaveDistinta`): cartella "Distinte squadre avversarie" creata accanto a "Distinte" (ID in Script Property `DISTINTE_AVV_FOLDER_ID`), nome `AAAA-MM-GG_HHMM_<squadra>.<ext>`, max 15 MB, niente doppioni (stessa squadra, giorno e dimensione).
- **A carico di Max PRIMA di pubblicare**: scrivere su Drive richiede lo scope completo `drive` (finora lettura). Incollare `Code.gs` nell'editor, eseguire una volta `testSalvaDistinta()` e accettare il consenso Drive, poi nuova versione su TUTTI e 3 i deployment. Se il progetto ha un `appsscript.json` con `oauthScopes` espliciti, aggiungere `https://www.googleapis.com/auth/drive`.
- **Hotfix**: la v3.39 pubblicata aveva un apice non escapato in `runVoiceStaffCard` ("di' nome e cognome") che rompeva TUTTO lo script dell'app. Corretto qui. Lezione: dopo ogni modifica a `index.html` controllare la sintassi del blocco script con node prima del commit.
- Non provato sull'iPad ne' su Drive reale.

### Stato precedente: v3.39 + backend v6.0 (live) - Comandi vocali: staff e badge (18/10/2026)

- **Cartellini allo staff da voce** (solo frontend, backend invariato): `giallo staff Redaelli`, `rosso fiamma staff Gaggiani`, oppure senza "staff" se il nome non e' in rosa (`giallo Gaggiani`). Nomi da `FIAMMA_STAFF`, tolleranza 1 lettera, nome ambiguo = errore. Sempre della Fiamma (mai per `avversario`). Evento `isStaff` come quelli dei pulsanti (v3.37). Funzioni: `voiceStaffMatch`, `runVoiceStaffCard`.
- **Badge**: con comandi non attivi (token / URL / spunta mancanti) mostra "Comandi vocali non attivi ..." invece di sparire.
- `COMANDI_VOCALI.md` aggiornato. Provato in node (`voiceStaffMatch`, `resolveVoicePlayer`); non provato sull'iPad con il Watch.

### Stato precedente: v3.38 + backend v6.0 (live) — Comandi vocali: cognomi uniti/separati (18/10/2026)

**Problema** (prova sul Watch, 18/10/2026): "Sostituzione esce Bocchi, entra solo hub" -> "non trovata in nessuna delle due rose", ma SOLOHUB VALENTINA e' in distinta. Il Watch trascrive "solo hub" in due parole, la rosa ha "SOLOHUB" in una.
**Fix (solo frontend)**: `resolveVoicePlayer` confronta anche il dettato unito con ogni gruppo di parole contigue del nome in rosa (esatto, poi con 1 lettera di tolleranza). Copre anche "de luca" / DELUCA. Backend invariato.
**Nota**: le Impostazioni dell'iPad avevano perso token e spunta "Ricevi i comandi" (badge sparito): reinseriti e salvati. Il backend live risponde v6.0 mentre `backend/Code.gs` dice 5.9: da riallineare.

### Stato precedente: v3.37 + backend v5.9 — Staff cartellini + eventi in edit mode (11/10/2026)

### Novità v3.37 (11/10/2026)

Quattro funzionalità implementate in un unico passaggio. Solo frontend; backend invariato (v5.9).

**1 — Celle riepilogo modificabili (completamento v3.36)**
Tocco su qualsiasi cella numerica del Riepilogo → input numerico; Invio o blur salva, Esc annulla. Valori negativi o non numerici rifiutati.

**2 — Punteggio automatico da gol modificati**
Quando cambiano i gol di una giocatrice, `m[side].score` viene ricalcolato come somma dei
gol di tutte le giocatrici + autogol dell'avversaria (dagli eventi). Già implementato in v3.36.

**3 — Staff con cartellini (Fiamma Monza)**
- **Costante `FIAMMA_STAFF`**: Luigi De Luca (Assistente arbitro), Laura Redaelli (Dirigente),
  Massimo Vassalli (Dirigente), Giacomo Gaggiani (Allenatore), Alessandro Monguzi (Vice allenatore).
  (Dalla v3.55: Marco Silani al posto di Giacomo Gaggiani, più Oliviero Gritti, Direttore sportivo.)
- **Form evento**: per ammonizione/espulsione sulla nostra squadra compare il toggle
  **Calciatrice | Staff**; se Staff si seleziona il membro dal menu (nome + ruolo).
- **Modello evento**: `isStaff: true`, `player: { num: null, name, role }`.
  `computePlayerStats` ignora gli eventi con `isStaff: true`.
- **`computeStaffStats(m)`**: legge eventi staff + override `m.staffOverrides`.
  Restituisce tutti e 5 i membri FIAMMA_STAFF (anche a 0 cartellini).
- **Riepilogo**: `staffPanelHtml()` aggiunta in coda al pannello della nostra squadra;
  colonne 🟨/🟥 modificabili con lo stesso meccanismo delle giocatrici (`data-side="staff"`).
  I cartellini staff **non modificano il punteggio**.
- **Cronologia**: `eventCardHtml` mostra nome + ruolo per gli eventi staff.
- **Override staff**: salvati in `m.staffOverrides[name][field]`.

**4 — Aggiungi evento in modalità modifica**
- Pulsante **➕ Aggiungi evento** (`#add-event-edit-btn`) visibile solo in edit mode
  (`applyMatchScreenMode`), nascosto durante la partita live.
- `openEditModeEventPicker()`: mostra i 3 tipi (Ammonizione / Espulsione / Sostituzione)
  nella modale evento; il pulsante Conferma è nascosto fino alla scelta del tipo.
- `startEditModeEvent(type)`: draft con nostra squadra, 2° tempo, minuto 45; poi form completo.
- **Override clearing** (`checkAndClearStatOverride`): se la giocatrice/staff coinvolta
  in un nuovo evento ha un override manuale sul campo interessato (yellows, reds, saves,
  goals), viene mostrato un avviso; su conferma l'override viene eliminato e il valore
  torna calcolato automaticamente dagli eventi.

### Stato precedente: v3.36 + backend v5.9 — Statistiche riepilogo modificabili (11/10/2026)

### Novità v3.36 (11/10/2026)

**Richiesta**: nella modalità Riepilogo (statistiche calciatrici), rendere
modificabili i valori numerici di ogni giocatrice — gol, assist, ammonizioni,
espulsioni e minuti giocati — direttamente toccando la cella.

- **Celle modificabili**: ogni cella numerica nella tabella "Statistiche
  calciatrici" porta la classe `.editable-stat` con attributi `data-side`,
  `data-pkey` (chiave `num_nome`) e `data-field`. Toccarla sostituisce il
  contenuto con un `<input type="number" inputmode="numeric" min="0">` da 44 px,
  adatto all'iPad. Il valore si conferma con Invio o perdita del focus; Escape
  annulla. Valori negativi o non numerici vengono rifiutati e la tabella si
  ripristina.
- **Override**: le modifiche si salvano in `m.statsOverrides[side][pkey][field]`
  nella partita corrente. `computePlayerStats` applica gli override sopra i
  valori calcolati dagli eventi, quindi Excel, PDF e "Sincronizza su Sheets"
  ricevono sempre i dati corretti senza modifiche aggiuntive.
- **Punteggio**: quando cambiano i gol di una giocatrice, `m[side].score` viene
  ricalcolato come somma dei gol di tutte le giocatrici di quella squadra più
  gli autogol dell'avversaria (dagli eventi). Il punteggio in testata e la scheda
  Partite su Sheets si aggiornano al salvataggio successivo.
- **Persistenza**: ogni modifica aggiorna `m.editedAt` e chiama `persistCurrent()`
  (localStorage); la sincronizzazione su Sheets con il pulsante "Sincronizza"
  porta i dati aggiornati su Statistiche e Partite.
- **Invarianza**: la vista live di partita (`#match-screen`) non è toccata.
  `initSummaryStatEditing()` usa event delegation su `#summary-stats`, quindi
  sopravvive ai re-render di `renderSummary()`.
- Solo frontend; backend invariato (v5.9).

### Stato precedente: v3.35 + backend v5.9 — Grafica Fiammamonza (09/10/2026)

### Novità v3.35 (09/10/2026)

Restyling su richiesta di Max, coerente con le app presenze e convocazioni. Scelto di **restare scuri** (l'app si usa in partita, con grafici e PDF tarati sul fondo scuro): cambiano solo colori di sfondo (blu del club), logo, font, pulsanti e dimensioni di tocco.

- Barra in alto con il logo del club e un filo rosso; titoli e numeri grandi in Barlow Condensed (le cifre del cronometro restano a larghezza fissa).
- Pulsante principale bianco su blu (Nuova partita, Esporta, Conferma).
- Più comodi da toccare: X/M delle rose, spunta del recupero, modifica/elimina eventi, scelte nei moduli.
- **Da riprovare sull'iPad prima della prossima partita**: Home, Setup, schermata partita, Dashboard.

### Stato precedente: v3.34 + backend v5.9 — Schermata partita a silos (03/10/2026)

### Novità v3.34 (03/10/2026)

Ritocco estetico chiesto da Max: i due silos delle ammonizioni si chiamano
**"🟨 Giallo Fiamma"** e **"🟨 Giallo avversarie"**, come il pulsante GIALLO.
Solo testo, nessun cambio di logica.


### Novità v3.33 (03/10/2026, sera)

**Richiesta di Max** (mockup sulla schermata partita): non avere tutto insieme
nella colonna di destra.

- Sotto i pulsanti, **4 silos** affiancati che riempiono lo spazio fino in
  fondo: 🔄 Sostituzioni Fiamma · 🔄 Sostituzioni avversarie · 🟨 Ammonizioni
  Fiamma · 🟨 Ammonizioni avversarie, ciascuno con contatore e scorrimento
  proprio. Fiamma / avversarie con `ourSideOf` (nuova costante `OUR_TEAM_NAME`
  = FIAMMA MONZA, usata anche da `VOICE_OUR_TEAM`).
- **Colonna di destra** ("Goal · Espulsioni · Rigori parati"): solo goal,
  espulsioni e rigori parati; il contatore conta quelli.
- Stesso aspetto della pagina: fondo scuro e bordi della colonna eventi, bordo
  alto del colore del pulsante (blu sostituzioni, giallo ammonizioni), stesse
  schede evento con ✏️ e × (versione compatta senza la riga del tipo, che è nel
  titolo del silo). I silos occupano tutta la larghezza (4 colonne) invece
  delle sole prime 4 colonne dei pulsanti come nel mockup: a 1/6 della
  larghezza i nomi non ci starebbero.
- Pulsanti, modali, riepilogo e comandi vocali invariati (`renderEvents` divide
  gli eventi; `eventCardHtml(e, compact)`).
- **Provato** nel browser a 1180×820 (iPad landscape) con una partita di prova:
  eventi nei silos e nella colonna giusti, contatori, modifica ed eliminazione
  dai silos.


### Correzione backend v5.9 (03/10/2026, sera)

**Problema**: la scorciatoia "Statistiche" sull'iPhone riceveva
`{"ok":false,"error":"Payload mancante"}` e nel foglio "Comandi" non compariva
nessuna riga, con l'URL giusto (ping GET → v5.8) e i campi `action`=`voice`,
`token`, `text`=Testo dettato in apparenza corretti. "Payload mancante" e'
l'errore della sincronizzazione partita: il backend non aveva riconosciuto
`action` come `voice` (causa probabile: spazio o carattere invisibile inserito
dai suggerimenti della tastiera iOS, non verificabile dalle foto).

- `doPost` legge il corpo con `readPostPayload` (JSON, JSON doppio, oppure
  modulo `e.parameter`), ripulisce le chiavi da spazi/caratteri invisibili e
  accetta `voice` con spazi o maiuscole.
- Una richiesta senza action riconosciuta e senza `match` risponde
  "❌ Richiesta non riconosciuta. Ricevuto: chiavi [...], action=..., tipo=...,
  lunghezza=..." (mai il valore del token), invece di "Payload mancante".
- Provato in node con il backend simulato: `"action ":"Voice "` → "✅ Giallo
  Fiamma GARGARO"; corpo a modulo → OK; chiavi estranee → messaggio diagnostico;
  parser 29/29. `BACKEND_MIN_VERSION` resta 5.8 (il frontend non cambia).
- **Pubblicato** da Max sui 3 deployment ("v5.9 - comandi vocali Watch
  tolleranti", 03/10/2026 sera). Subito dopo, la scorciatoia dall'iPhone ha
  risposto "✅ Giallo Fiamma BIGNOTTI" e l'iPad ha registrato l'ammonizione
  (3 BIGNOTTI CHIARA). Durante la pubblicazione il badge dell'iPad ha mostrato
  per un momento "Watch non collegato: The string did not match the expected
  pattern" (risposta non JSON di Google mentre i deployment si aggiornavano;
  l'app riprova da sola).
- Scorciatoia "Statistiche" (iPhone, iOS con le azioni "Detta testo",
  "Ottieni contenuti di", "Ottieni valore del dizionario", "Mostra contenuto"):
  in questa versione di iOS "Mostra risultato" si chiama **"Mostra contenuto"**;
  per diagnosticare, "Mostra" con la variabile **Contenuti URL** fa vedere la
  risposta completa del backend.


### Novità v3.32 + backend v5.8 (03/10/2026)

**Richiesta di Max** (brief "comandi vocali da Apple Watch"): registrare gli
eventi dettando una frase all'Apple Watch Ultra invece di toccare l'iPad, con i
pulsanti che restano identici. Sviluppato sul branch `comandi-vocali`.

- **Architettura**: Watch (Comandi: Detta testo → Ottieni contenuti URL, POST) →
  backend `voice` → riga nel nuovo foglio **"Comandi"** (coda; i dati di
  partita non vengono mai scritti dal backend) → l'iPad legge con `voicePoll`
  ogni 4 s, registra l'evento e risponde con `voiceAck`.
- **Backend v5.8**: action `voice` / `voicePoll` / `voiceAck`, tutte protette da
  `token` = Script Property `VOICE_TOKEN` (da creare a mano) e da `LockService`.
  Parser `parseVoiceCommand` (numeri a parole, accenti, sinonimi
  ammonita/giallo, espulsa/rosso, cambio; "assist", "entra/esce/per", "annulla").
  Frase non interpretabile → riga `errore` con il motivo, mostrato anche sul
  Watch. Stessa frase entro 15 s = doppione (`errore`). Un comando non ritirato
  entro 2 min scade (`errore`), mai applicato in ritardo. Una riga scritta a mano
  in colonna C (resto vuoto) viene interpretata al giro successivo (prova senza
  Watch). Foglio creato da solo con le colonne ID · Ricevuto · Testo dettato ·
  Evento · Squadra · Maglia · Dettaglio · Stato · Messaggio · Dati (JSON).
  Test dall'editor: `testParserComandi()` (29 frasi), `testComandoVocale()`.
  Nessun nuovo scope.
- **Scelta tecnica**: il numero di maglia / cognome si risolve sull'**iPad**,
  non nel backend come previsto dal brief, perché la rosa con i numeri esiste
  solo nella partita aperta (arriva dalla distinta, cambia ogni gara). Il
  foglio "Rose calciatrici" citato nel brief non esiste: le tesserate stanno in
  ATLETE, senza numeri di maglia.
- **Frontend v3.32**: "fiamma" = la squadra il cui nome contiene FIAMMA MONZA
  (`ourSideOf`, vale anche in trasferta), "avversario" = l'altra. Numero → atleta
  con quella maglia; cognome → confronto tollerante (`athleteWords`/`wordsAlike`),
  ambiguo o assente = errore e nessun evento. Avversaria senza numero = "Non
  indicata". Evento creato con `addMatchEvent` (stessa logica del ramo "nuovo
  evento" di `confirmEvent`, minuto dal cronometro), marcato `voiceCmd`.
  Riquadro di conferma in basso per 8 s con **↩️ Annulla** (errori in rosso per
  12 s); "annulla" dettato toglie l'ultimo evento **vocale** (mai quelli a
  mano). Badge di stato sopra l'elenco eventi (in ascolto / in attesa / non
  collegato + ultimo comando). Con una finestra aperta i comandi aspettano.
  Comandi già elaborati ricordati in `mystatistics_voice_done`: se la conferma
  al backend non passa, il comando non viene applicato due volte.
  Impostazioni: token (solo sul dispositivo) + "Ricevi i comandi durante la
  partita" + "Prova token". `deleteEvent` ora usa `removeEvent` (stesso
  comportamento, senza conferma per l'Annulla). `BACKEND_MIN_VERSION` = 5.8.
- **Matrice dei comandi di Max** (03/10/2026, stessa versione, prima del
  rilascio): evento · squadra · giocatrice · facoltativi. Goal: `goal fiamma
  Gargaro [assist Bignotti] [su azione|rigore|punizione|autogol]`; giallo,
  rosso, rigore parato: `giallo fiamma Gargaro`; sostituzione: `sostituzione
  fiamma esce Gargaro entra Bignotti [tattica|infortunio]`. Avversarie: nome
  della squadra come da distinta (o `avversario`) + numero di maglia (o
  cognome). Fiamma di norma per cognome (in rosa non ci sono omonimie). Autogol
  = autogol della nostra giocatrice, punto all'avversaria. Tolti il "corner"
  (non esiste nei pulsanti) e "cambio 7 per 14"; nessun motivo per il rosso.
  Squadra detta per nome: il backend la passa come `lead`, l'iPad la confronta
  con i nomi delle due squadre (`voiceTarget`, `voiceNameIsTeam`); squadra non
  detta: dedotta dalla rosa che contiene la giocatrice, rifiutata se ambigua.
  Parser: 29 frasi di prova. Guida aggiornata in `COMANDI_VOCALI.md`.
- **Provato** (03/10/2026, nel browser con il backend v5.8 simulato in memoria):
  con la matrice: assist + rigore, "città di Brugherio sette", "Brugherio
  Bruni" (squadra + cognome), squadra dedotta dalla rosa ("giallo Gritti"),
  autogol (punto all'avversaria), sostituzioni Fiamma con motivo e avversarie con
  numeri, "giallo 7" presente in entrambe le rose → rifiutato, cognome doppio
  avversario → rifiutato, "rosso avversario 22", squadra sconosciuta → rifiutata.
  Prima versione:
  parser; Fiamma in trasferta; gol, gol avversario senza numero,
  ammonizione per cognome accentato, sostituzione; maglia fuori rosa e cognome
  ambiguo → errore senza evento; Annulla dal riquadro e "annulla" dettato
  (punteggio corretto, righe `annullato`); doppione; comando scaduto; modale
  aperta → comando in attesa; conferma fallita (offline) → nessuna doppia
  applicazione; pulsanti Goal e cestino invariati. **Non ancora provato** con il
  backend vero né con il Watch.
- **Backend v5.8 pubblicato** da Max sui 3 deployment (03/10/2026), con
  `VOICE_TOKEN` e test dall'editor OK.
- **Da fare (Max)**: vedi `COMANDI_VOCALI.md` — token nelle Impostazioni dell'iPad,
  scorciatoia sul Watch, checklist di prova.

## Versione precedente: v3.31 + backend v5.7 — Numeri di maglia prestampati (27/09/2026)

### Novità v3.31 + backend v5.7 (27/09/2026)

**Richiesta di Max**: la distinta Calcio Desenzano del 27/09/2026 non ha numeri
nella colonna "N° del Ruolo": la società usa la numerazione di default del
modulo LND, cioè il contatore prestampato a sinistra di ogni riga. Max fa da
garante al momento del caricamento.

- **Backend v5.7**: ogni riga riporta anche `row` = numero di riga prestampato
  nel margine (anche per righe barrate e scritte a mano). `num` resta SOLO la
  cella "N° del Ruolo" (null se vuota): le regole v4.2/v5.3 sul contatore sono
  invariate.
- **Frontend v3.31** (`applyOcrResult`): se ci sono atlete con la cella vuota e
  `row` letto, compare la conferma *"Usare come numero di maglia il numero
  PRESTAMPATO…?"*. Sì → `num = row` dove la cella è vuota; il numero scritto a
  mano vince sempre (caso misto Desenzano: 18 sulla riga 15, 15 sulla riga 18);
  un prestampato già usato da un'altra atleta resta vuoto ("⚠️ N numeri già
  usati: da inserire a mano"). No → come prima, numeri vuoti. Una riga barrata
  non sposta la numerazione (nessuna prende il 12, CAREDDU resta 19). Messaggio
  "🔢 N numeri prestampati". `row` non viene salvato in rosa.
  `BACKEND_MIN_VERSION` = 5.7.
- **Provato** (node, logica frontend con la risposta simulata della distinta
  Desenzano e FRACCARO già in rosa): 18 atlete, FRACCARO tolta, numeri 1–11,
  13, 14, 18 (Schivalocchi), 16, 17, 15 (Pasini), 19 (Careddu). **Non ancora
  provato** con la foto vera: serve il backend v5.7 pubblicato.
- **Da pubblicare**: backend v5.7 su TUTTI e 3 i deployment (nessun nuovo scope).

## Versione precedente: v3.30 + backend v5.6 — Distinte con righe barrate o scritte a mano (27/09/2026)

### Novità v3.30 + backend v5.6 (27/09/2026)

**Richiesta di Max** (foto della distinta Calcio Desenzano del 27/09/2026): una
calciatrice con la riga **barrata** (FRACCARO CAMILLA, riga 12, sottolineata e
tirata via) deve essere scartata; una calciatrice **aggiunta a penna**
(CAREDDU GIULIA, riga 19, in stampatello) deve essere letta. In entrambi i casi
il caricamento (Scatta foto, Libreria foto, Drive) deve concludersi senza
bloccarsi.

- **Backend v5.6 — prompt OCR**: nuove sezioni "RIGHE BARRATE" (nome o dati
  attraversati da una linea, sottolineati e barrati, X o scarabocchio → fuori
  da `players`, riportata in `excluded`, non contata in `rowsCounted`; una
  semplice sottolineatura sotto il nome non conta) e "RIGHE SCRITTE A MANO"
  (stampatello o corsivo = atlete valide, lettere incerte con "?", mai saltare
  la riga né fermarsi). Nuovo campo di risposta `excluded: [{name, reason}]`.
- **Backend v5.6 — risposta robusta**: `parseOcrJson` / `cleanJson` tollerano
  testo attorno al JSON, blocchi markdown, commenti `//` e `/* */`, virgole
  finali e risposte troncate (tiene le righe complete già lette, segnala
  `truncated`); `sanitizeOcrPlayers` scarta righe senza nome testuale o marcate
  barrate. `max_tokens` 3000 → 4000. Prima un commento dell'AI ("// barrata")
  bastava a far fallire `JSON.parse` e l'intero caricamento.
- **Frontend v3.30** (`applyOcrResult`): scarta anche lato app i nomi presenti
  in `excluded` o con `struck:true`; salta righe malformate senza interrompere
  le altre; il messaggio finale mostra "🚫 N barrate scartate (nomi)" ed
  eventualmente "⚠️ lettura incompleta". `BACKEND_MIN_VERSION` = 5.6.
- **Seconda passata (stesso giorno)**: prima prova di Max sull'iPad (app
  ancora v3.29, versione del backend in uso non verificata): FRACCARO caricata
  comunque, 19 atlete. Rinforzi: ogni riga ha ora il flag **obbligatorio
  `struck`** (true/false), così l'AI deve decidere riga per riga invece di
  compilare una lista a parte; il backend (`isStruckRow`) sposta le
  `struck:true` in `excluded`; il prompt descrive la barratura sottile (linea a
  metà altezza dei caratteri su nome, matricola, documento). Il frontend ora
  **toglie dalla rosa** un'atleta barrata già presente da una scansione
  precedente (prima l'unione per nome la lasciava lì), purché non sia già in
  formazione o in un evento.
- **Provato**: parser del backend con risposte sporche (testo attorno, commento
  in coda a una riga, virgola finale, risposta troncata a metà riga, URL nel
  testo) → sempre JSON valido con le righe complete. **Non ancora provato** con
  la foto vera: serve il backend v5.6 pubblicato.
- **Da pubblicare**: incollare `backend/Code.gs` nell'editor, salvare, nuova
  versione su TUTTI e 3 i deployment (nessun nuovo scope).

## Versione precedente: v3.29 — Addio referto testuale: ogni PDF è il report grafico (26/09/2026)

### Novità v3.29 (26/09/2026)

**Segnalazione di Max** (foto dall'iPad, Real Trezzano – Fiamma Monza): il PDF
aperto mostrava ancora la squadra avversaria, le sigle GK, la "Cronologia
eventi" con gli eventi avversari e una grafica giudicata orribile. Era il
**vecchio referto testuale** (`exportMatchPdf`), ancora raggiungibile dal
pulsante "📄 PDF" del riepilogo di fine partita e da "📕 Referto testuale"
nel Report.

- **Rimosso `exportMatchPdf`** e la voce "Referto testuale" del Report.
- Il pulsante del riepilogo partita diventa **"📄 PDF (Mail / WhatsApp)"**
  (`exportSummaryPdf`): report grafico in Vista totale di quella partita
  (serve la partita conclusa), con il pannello di condivisione.
- Resta "📗 Excel dati" per la singola partita (invariato: contiene ancora
  entrambe le squadre e la colonna Ruolo, è un export di dati grezzi).
- **Provato** (browser, trasferta di prova): PDF dal riepilogo = report
  grafico di 3 pagine; Minuti giocati con le sole 16 calciatrici nostre;
  nessuna sigla GK.
- Solo frontend.

## Versione precedente: v3.28 — Solo le nostre calciatrici anche in trasferta (26/09/2026)

### Novità v3.28 (26/09/2026)

**Segnalazione di Max**: nel Report, "Minuti giocati" mostrava anche le
calciatrici della squadra avversaria.

- **Causa**: la nostra squadra (`detectOurTeam`) si riconosceva dal nome
  scritto *esattamente* uguale in tutte le partite, e `ourSideOf` in caso di
  dubbio sceglieva la squadra di casa. Con i nomi letti dalle distinte
  ("A.S.D. FIAMMA MONZA 1970" / "FIAMMA MONZA") una trasferta prendeva la
  rosa avversaria: le sue calciatrici finivano in Minuti giocati, Tutte le
  calciatrici, classifiche e Analisi gol subiti.
- **Correzione**: `teamWords` / `teamOverlap` confrontano le parole
  significative del nome (senza sigle come A.S.D., SSD, POL, CALCIO e senza
  numeri); `detectOurTeam` raggruppa le grafie simili; `ourSideOf` sceglie il
  lato con più parole in comune e, a parità, quello con più calciatrici del
  foglio ATLETE (`sameAthlete`); solo se ancora indeciso resta "casa".
- Vale per tutta la Dashboard e per il Report, non solo per i minuti.
- **Provato** (browser): trasferta "A.S.D. REAL TREZZANO – A.S.D. FIAMMA
  MONZA 1970" con la stagione salvata come "FIAMMA MONZA" → lato riconosciuto
  "away", 0 avversarie in minuti e tabelle (prima: tutta la rosa avversaria).
- Solo frontend.

## Versione precedente: v3.27 — Report grafico a sezioni (Mail / WhatsApp) (26/09/2026)

### Novità v3.27 (26/09/2026)

**Richiesta di Max**: il referto PDF (`exportMatchPdf`, solo testo) era "molto
al di sotto delle aspettative". Il pulsante **Report** deve offrire più
opzioni con la **grafica originale della dashboard**, e il PDF deve potersi
inviare via mail o WhatsApp.

- **Nuovo Report** (`openReportModal`): 1) *Cosa analizzare*: "Tutta la
  stagione" oppure una partita conclusa; 2) *Sezioni* combinabili:
  1 Vista totale (seleziona tutto) · 2 Blocco iniziale · 3 Sezione analisi
  gol subiti (intestazione, Cosa emerge, indicatori) · 4 Quando subiamo (per
  la stagione anche "1° tempo vs 2° tempo"; per la partita "Minuto per
  minuto") · 5 Episodi ravvicinati (solo stagione) · 6 Chi era in campo
  quando subiamo (stagione: **tutte e 3 le schede**; partita: gol per gol e
  tratto per tratto) · 7 Minuti giocati · 8 Tutte le calciatrici. La Vista
  totale aggiunge Marcatrici, Assist e Rigori parati.
- **Come funziona** (`buildGraphicReport`): la dashboard della vista scelta
  viene disegnata **fuori schermo** (classe `.report-capture`: 1000 px,
  colonna unica, niente icone ⤢), i "Mostra gli altri N gol" vengono aperti,
  e ogni riquadro viene "fotografato" con **html2canvas** (scala 2) e
  impaginato in un A4 con fondo scuro come l'app (`REPORT_BG`). Un riquadro
  che sta in una pagina non si spezza; quelli più lunghi di una pagina sì.
  Alla fine vista, scheda e menu della dashboard tornano come prima.
- **html2canvas 1.4.1** da cdnjs, caricata **solo al primo report**
  (`loadHtml2canvas`): senza internet il report grafico dà un errore chiaro.
  Nuova dipendenza approvata da Max (26/09/2026), regola aggiornata in CLAUDE.md.
- **Invio**: "📤 Condividi (Mail / WhatsApp)" → pannello di sistema
  (`sharePdfDoc`; dove non c'è, download); "⬇️ Scarica"; resta l'invio email
  dal backend (`sendReport`, ora con il PDF grafico) in un riquadro
  richiudibile. **Altri formati** per la singola partita: Excel dati e
  referto testuale (download, come prima).
- Il pulsante "📤 Esporta PDF" in fondo alla Dashboard (v3.26) ora produce lo
  stesso report grafico in Vista totale per la vista scelta nel menu;
  rimosso l'export testuale della v3.26 (`dashboardPdfDoc`, `pdfText`).
- Il Report elenca solo le partite **concluse** (come la dashboard).
- **Provato** (browser, 2 partite di prova con formazione, cambio, rigore
  parato): stagione in Vista totale 4 pagine (~1,1 MB, ~10 s), singola
  partita con 4 sezioni 2 pagine; testi, grafici e ovali con i nomi
  identici all'app; nessun errore in console. Da provare sull'iPad la
  condivisione reale e i tempi con molte partite.
- Solo frontend.

## Versione precedente: v3.26 — Dashboard esportabile in PDF (Mail / WhatsApp) (26/09/2026)

### Novità v3.26 (26/09/2026)

**Richiesta di Max**: il risultato della dashboard deve poter essere
esportato in PDF e inviato via mail o WhatsApp, con un pulsante in fondo alla
schermata (come nella dashboard dell'app Convocazioni).

- Nuovo pulsante **"📤 Esporta PDF (Mail / WhatsApp)"** in fondo a
  `#dashboard-screen` (`exportDashboardPdf`).
- Il PDF riguarda la **vista scelta nel menu** (tutta la stagione o una
  singola partita): intestazione come il referto, riquadri KPI (letti da
  quanto è a schermo), per la stagione le frasi di "Cosa emerge" (solo quelle
  della finestra 3'/5'/10' selezionata), classifiche Marcatrici, Assist,
  Minuti giocati (stesso abbinamento al foglio ATLETE, `dashMinutesRows`) e
  Rigori parati, poi la tabella "Tutte le calciatrici". Grafici SVG e
  "Chi era in campo" non sono inclusi.
- `pdfText()` toglie emoji e simboli fuori dal set WinAnsi dell'Helvetica di
  jsPDF (′ › → ecc.), che altrimenti uscirebbero come caratteri spuri.
- Condivisione con la Web Share API (pannello di sistema: Mail, WhatsApp…);
  dove la condivisione di file non è supportata il PDF viene scaricato;
  se l'utente annulla il pannello non succede nulla. Nome file
  `dashboard_stagione_AAAA-MM-GG.pdf` oppure
  `dashboard_<casa>_vs_<ospite>_<data>.pdf`.
- **Provato** (browser, 2 partite di prova): PDF di 2 pagine generato senza
  errori con tutte le sezioni. Da provare sull'iPad la condivisione reale.
- Solo frontend.

## Versione precedente: v3.25 — "Cosa emerge" espandibile a tutto schermo (23/09/2026)

### Novità v3.25 (23/09/2026)

**Richiesta di Max**: anche il riquadro "💡 Cosa emerge" di "Analisi gol
subiti" deve potersi aprire a tutto schermo, per leggerne meglio il testo.

- `.gs-insights` non è una `.dash-card`, quindi lo zoom della v3.22 non lo
  prendeva: `initCardZoom` ora apre al tocco sia `.dash-card` sia
  `.gs-insights` (stessa `openCardZoom`, che lo racchiude nel `.gs-sec` clone
  così le frasi dei gol ravvicinati seguono la finestra 5'/10' scelta).
- Icona ⤢ in alto a destra anche su "Cosa emerge"; a tutto schermo il testo
  passa da 15 a **24 px** (avviso "Solo N partite" da 13 a 19 px, titolo 17 px).
- **Provato** (browser 1180×820, 2 partite di prova): apertura al tocco, solo
  la frase della finestra attiva visibile, chiusura con Esc, gli altri
  riquadri si aprono come prima, nessun errore in console.
- Solo frontend (CSS + gestore del tocco).

## Versione precedente: v3.24 — Minuti giocati: nomi abbinati al foglio ATLETE (23/09/2026)

### Novità v3.24 (23/09/2026)

Il primo `testAtlete()` sul foglio vero (22 tesserate) ha mostrato che 4
atlete sono scritte diversamente tra distinta e foglio ATLETE: FANTOZZI MARIA
CHIARA / MARIACHIARA, GRITTI ALICE AMBRA / ALICE, BARDELLA CHIARA RITA /
CHIARA, CERRI LIUBA MARIA / LJUBA MARIA SOLE. Con l'abbinamento esatto della
v3.23 sarebbero comparse due volte (con i minuti e a 0').

- **`sameAthlete(a, b)`** sostituisce `athleteKey`: stessa atleta se i nomi
  scritti attaccati coincidono (anche con parole in ordine diverso), oppure se
  ogni parola del nome più corto (almeno 2 parole) si ritrova nel più lungo,
  con 1 lettera di tolleranza nelle parole di almeno 4 lettere (`wordsAlike`).
- **Grafico "Minuti giocati"**: una riga per ogni tesserata con il **nome del
  foglio ATLETE**; i minuti delle calciatrici della distinta abbinate si
  sommano sulla tesserata (anche se in partite diverse l'OCR l'ha scritta in
  modi diversi). Chi non è nel foglio resta con il nome della distinta.
- **Provato** (Node) con i 22 nomi del foglio e i 18 della dashboard dell'iPad:
  22 righe, nessun doppione, le 4 atlete sopra abbinate, DAUSTRIA, GUIDI,
  MONGUZZI e ROSSINI a 0'; nessun falso abbinamento tra atlete con lo stesso
  nome proprio (MAGNI/BIGNOTTI CHIARA, GUIDI/ARNESE SOFIA...).
- Solo frontend; backend invariato (v5.5).

## Versione precedente: v3.23 + backend v5.5 — Minuti giocati: tutte le tesserate, anche a 0' (23/09/2026)

### Novità v3.23 + backend v5.5 (23/09/2026)

**Richiesta di Max**: nel riquadro "⏱️ Minuti giocati" della Dashboard devono
comparire tutte le atlete, anche quelle con 0 minuti (infortunate o convocate
ma mai schierate). L'elenco delle calciatrici tesserate è il nuovo foglio
**ATLETE** dello spreadsheet My Statistics.

- **Backend v5.5 — action `atlete`** (`handleAtlete`): legge il foglio `ATLETE`
  (`SHEET_ATLETE`) e restituisce `{ ok, atlete: [{ name }] }` (nomi in
  maiuscolo, senza duplicati). Le colonne si riconoscono dall'intestazione:
  "Cognome" + "Nome" separati, oppure una colonna unica ("Cognome e nome",
  "Atleta", "Nome"…); senza intestazione si usa la prima colonna con testo.
  **Il numero a lato delle atlete è solo un progressivo e viene ignorato**
  (non è il numero di maglia). Funzione di prova `testAtlete()` nell'editor.
  Nessun nuovo scope: lo script è già legato allo spreadsheet.
- **Frontend**: all'apertura della Dashboard `refreshAtlete()` scarica la lista
  in background e la salva in localStorage (`mystatistics_atlete`); se è
  cambiata, la dashboard si ridisegna. Offline o con backend vecchio resta
  l'ultima copia salvata (all'inizio vuota: il grafico si comporta come prima).
- **Grafico "Minuti giocati"** = calciatrici delle distinte delle partite
  considerate + tesserate del foglio ATLETE non presenti, a 0'. Vale sia per
  "Tutta la stagione" sia per la singola partita. Chi ha giocato ma non è nel
  foglio ATLETE resta comunque (non si perde nessun minuto).
- **Stessa atleta tra distinta e foglio** (`athleteKey`, sostituita in v3.24 da `sameAthlete`): maiuscole, senza
  accenti né apostrofi, parole in ordine alfabetico — "Di Gabriele Giulia" =
  "GIULIA DI GABRIELE", "D'Angelo" = "DANGELO". Se l'OCR ha scritto un nome
  diversamente (lettera sbagliata), l'atleta compare due volte: una con i
  minuti, una a 0'. Si corregge sistemando il nome nella partita.
- **`barChartHtml(rows, unit, limit, includeZero)`**: nuovo parametro
  `includeZero`; le righe a 0 hanno la barra vuota e mostrano `0'`. A parità di
  valore l'ordine è alfabetico. Solo "Minuti giocati" lo usa; Marcatrici,
  Assist e Rigori parati invariati.
- **`BACKEND_MIN_VERSION` = 5.5**: finché i deployment non sono aggiornati,
  Verifica versioni lo segnala; il resto dell'app funziona come prima.
- La tabella "Tutte le calciatrici" non cambia (solo atlete delle distinte).
- **Provato** (Node, fuori dal browser): lettura del foglio con intestazione
  Cognome/Nome separati, con colonna unica e senza intestazione (progressivo
  in colonna A ignorato); abbinamento nomi; grafico con righe a 0'. **Non
  provato** sul foglio ATLETE reale (il connettore Drive non ha i permessi):
  dopo il deploy eseguire `testAtlete()` nell'editor e controllare i nomi nel log.
  → Eseguito da Max il 23/09/2026: 22 tesserate lette correttamente.

## Versione precedente: v3.22 — Riquadri Dashboard espandibili a tutto schermo (23/09/2026)

### Novità v3.22 (23/09/2026)

**Richiesta di Max**: poter toccare i riquadri della Dashboard (grafici, KPI di
"Analisi gol subiti", tabella calciatrici) per ingrandirli a tutto schermo e
leggerli meglio, in particolare sull'iPad.

- **Ogni `.dash-card`** (tutti i riquadri con titolo, sia nella griglia
  principale — Marcatrici, Assist, Rigori parati, Minuti giocati, Tutte le
  calciatrici — sia dentro "Analisi gol subiti" — Quando subiamo partita per
  partita, 1° tempo vs 2° tempo, Episodi ravvicinati, Chi era in campo quando
  subiamo, Minuto per minuto, Gol per gol, Chi era in campo tratto per tratto —
  è ora **cliccabile** (icona ⤢ in alto a destra) e apre una copia ingrandita
  a tutto schermo (`openCardZoom`/`closeCardZoom`), chiudibile con il pulsante
  "✕ Chiudi", toccando fuori dal riquadro o con Esc.
- **Si clona il riquadro** invece di spostarlo, così la dashboard sotto resta
  intatta e riutilizzabile subito dopo la chiusura. I riquadri interni a
  "Analisi gol subiti" dipendono dagli attributi `data-w`/`data-tab`
  dell'antenato `.gs-sec` (mostrano/nascondono figli via CSS): la copia viene
  quindi racchiusa in un `.gs-sec` clone con gli stessi attributi, altrimenti
  risulterebbe vuota.
- **`setGsWindow`/`setGsTab`** ora aggiornano *tutti* i `.gs-sec`/`.gs-chip`/
  `.gs-tab` del documento (non più solo quelli dentro `#dash-conceded`): se il
  riquadro "Chi era in campo quando subiamo" è aperto a tutto schermo, i suoi
  pulsanti tab funzionano e restano sincronizzati con la pagina sotto.
- Clic su pulsanti, tendine, link o `<details>` dentro un riquadro non apre lo
  zoom (altrimenti i controlli esistenti — tab, soglia gol ravvicinati,
  "Come vengono calcolati i numeri" — smetterebbero di funzionare).
- Solo frontend, nessuna modifica a dati, backend o export.
- **Provato** (browser, con partite di prova): zoom su tutti i tipi di
  riquadro elencati sopra, chiusura con pulsante/click fuori/Esc, cambio tab e
  soglia gol ravvicinati funzionante sia a schermo intero sia tornando alla
  dashboard normale; nessun riquadro vuoto, nessun errore in console.

## Versione precedente: v3.21 — Gol su rigore in Dashboard (23/09/2026)

### Novità v3.21 (23/09/2026)

**Richiesta di Max**: nella Dashboard, un riquadro sotto "Gol fatti" con quanti
di questi sono arrivati su rigore, e uno sotto "Gol subiti" con lo stesso per i
gol incassati — la causale "rigore" esisteva già per l'evento gol, mancava solo
di essere riepilogata.

- **`buildDashboardStats`**: due nuovi contatori `team.gfPen` / `team.gaPen`,
  calcolati scorrendo `m.events` di ogni partita e contando i gol con
  `goalType === 'rigore'` fatti dalla nostra squadra o dall'avversaria
  (l'autogol resta un tipo a parte, non si sovrappone al rigore).
- **`kpiStackHtml(topHtml, bottomHtml)`**: impila due tessere KPI nella stessa
  cella della griglia (`.kpi-stack`, flex a colonna) invece di aggiungerle come
  voci separate — cosi "Gol fatti su rigore"/"Gol subiti su rigore" restano
  **sempre visivamente sotto** la tessera principale, qualunque sia il numero
  di colonne che il layout responsive sceglie per riquadro.
- Vale sia per la vista "Tutta la stagione" sia per la singola partita. Nessuna
  modifica al modello dati, al backend o agli export: i rigori si leggono già
  dagli eventi esistenti (`goalType`, presente dalla v3.x che introduce i tipi
  di gol).
- **Provato** (browser): con partite di prova che includono gol "rigore" per
  entrambe le squadre, le due nuove tessere mostrano i conteggi corretti sotto
  "Gol fatti" e "Gol subiti" in entrambe le viste; con zero rigori mostrano 0
  invece di sparire (coerente con le altre tessere KPI, sempre visibili).

## Versione precedente: v3.20 — "Chi era in campo" con i nomi (21/09/2026)

### Novità v3.20 (21/09/2026)

**Richiesta di Max**: nella sezione "Chi era in campo quando subiamo" della Dashboard,
niente più "Formazione base", nomi barrati di chi è uscita, nomi di chi è entrata e
"Molto diversa dalla base": al loro posto un ovale con il nome di ogni calciatrice
presente.

- **`gsPlayersHtml(keys, names)`** disegna un ovale per ogni calciatrice in campo,
  in ordine alfabetico (stesso ordine in ogni riga, per confrontare a colpo d'occhio).
  Sostituisce `gsDeltaHtml` e `gsElevenHtml`.
- **Vale ovunque nella sezione**: "Gol per gol" (stagione e singola partita),
  "Formazioni", "Episodi ravvicinati" (formazione all'ultimo gol) e i tratti S1, S2…
  della vista singola partita. Nelle righe "Formazioni" ho tolto il dettaglio
  apribile "Chi era in campo (11)", ora ridondante.
- **Rimossi**: il concetto di formazione "base" (`gsBaseXI`, `st.base`) e il relativo
  CSS (`.gs-d*`, `.gs-pc.new/.gone`). Le note esplicative sono state riscritte.
- Solo frontend, nessun cambio a calcoli, dati, export o backend.
- **Provato** (browser, 8 partite di prova): 11 ovali per ogni gol, formazione e
  tratto, nessun nome barrato né ▲/▼/"Base"; nessun errore in console.

## Versione precedente: v3.19 + backend v5.4 — Rigori parati (21/09/2026)

### Novità v3.19 + backend v5.4 (21/09/2026)

**Richiesta di Max**: un pulsante "Rigore parato" tra Sostituz. e Atleta, per
registrare squadra, atleta e minuto, con il dato che compare nelle statistiche.

- **Pulsante** "🧤 Rigore parato" (verde acqua) tra Sostituz. e Atleta; la griglia
  dei pulsanti passa da 5 a 6 colonne elastiche (`minmax(0, 1fr)`), quindi i pulsanti
  si restringono invece di sconfinare sotto la colonna degli eventi.
- **Modale** come gli altri eventi: Squadra, Minuto + Tempo (1° T / 2° T) e
  "Atleta che ha parato". Modificabile con ✏️ ed eliminabile come ogni evento.
- **Modello dati**: nuovo evento `{ type: 'penaltysave', team, player: {num, name},
  period, periodMinute, minute }`. `team` = squadra dell'atleta che ha parato (come per
  gli altri eventi); usa `player`, quindi `relinkPlayerRefs` la segue se si corregge
  nome o numero. Non tocca il punteggio.
- **Statistiche**: `computePlayerStats` conta `saves` per atleta.
  - *Riepilogo partita*: colonna 🧤 nelle tabelle delle due squadre, visibile solo se
    in partita c'è stato almeno un rigore parato.
  - *Dashboard*: tessera "Rigori parati" (della nostra squadra, in entrambe le viste),
    grafico "🧤 Rigori parati" (solo se ce n'è almeno uno) e colonna "🧤 Parati" nella
    tabella "Tutte le calciatrici".
  - *Excel*: riga "Rigori parati" nel Riepilogo (entrambe le squadre), colonna
    "Rigori parati" in fondo al foglio Statistiche (le altre colonne non si spostano),
    tipo "Rigore parato" nel foglio Eventi.
  - *PDF*: colonna "PAR" tra R e MIN e riga "RIGORE PARATO" nella cronologia.
- **Backend v5.4** (solo `Code.gs`, nessun nuovo scope): il foglio Eventi di Sheets
  scrive tipo "Rigore parato" per questi eventi (con un backend precedente la riga
  avrebbe il tipo vuoto). Il foglio **Statistiche resta a 12 colonne**: i rigori
  parati per atleta non ci sono, si leggono dal foglio Eventi.
  `BACKEND_MIN_VERSION` = 5.4: finché i 3 deployment non sono alla v5.4,
  "Verifica versioni" mostra l'avviso.
- **Da fare per Max**: incollare `backend/Code.gs` nell'editor Apps Script, salvare e
  pubblicare una nuova versione su TUTTI e 3 i deployment (nessuna ri-autorizzazione).
- **Provato** (browser): modale per entrambe le squadre e per entrambi i tempi,
  cronologia, riepilogo, dashboard, Excel (fogli Riepilogo, Statistiche, Eventi) e PDF;
  i 6 pulsanti restano quadrati e uguali a 1024 px. **Da provare sull'iPad** in partita.

## Versione precedente: v3.18 — Dashboard: analisi gol subiti (21/09/2026)

### Novità v3.18 (21/09/2026)

**Richiesta**: analizzare i pattern dei gol subiti (minuti che si ripetono, gol
ravvicinati, split 1°/2° tempo) e capire quale formazione in campo ne prende di
più. Mockup approvato da Max (soglia ravvicinati 5', sezione sotto i KPI e prima
dei grafici a barre).

- **Nuova sezione "🥅 Analisi gol subiti"** nella Dashboard, tra la riga di KPI e i
  grafici a barre (`<div id="dash-conceded">`, `renderConceded()` chiamata da
  `renderDashboard()`). Solo frontend: nessuna modifica a backend, Sheets, modello
  dati o export.
- **Vista "Tutta la stagione"**: box "Cosa emerge" (frasi generate), 4 KPI (porta
  inviolata, % nel tempo peggiore, gol ravvicinati, fascia critica), grafico "una
  riga per partita" con i minuti dei gol + istogramma per fasce da 15' allineato,
  scheda 1° vs 2° tempo, elenco degli episodi ravvicinati, e una scheda a tre tab:
  **Gol per gol** (per ogni gol subito, la formazione in campo in quel momento),
  **Formazioni** (gruppi di 11 per tempo, gol ogni 90') e **Singole calciatrici**
  (gol subiti mentre è in campo, ogni 90').
- **Vista singola partita** (stesso menu a tendina): KPI, linea 0–90' con gol, cambi
  numerati e tratti di formazione (S1, S2…), "Gol per gol" e una scheda per ogni
  tratto con i nomi e chi è entrata/uscita.
- **Formazione in campo** = titolari (`lineup`) + cambi e rossi della nostra
  squadra in ordine (`gsAnalyzeMatch`). Mostrata come **Base − chi esce + chi entra**;
  "Base" = i titolari più ricorrenti nelle partite analizzate (`gsBaseXI`). Un gol
  nello stesso minuto di un cambio conta dopo il cambio. Le calciatrici si
  riconoscono per nome (i numeri di maglia cambiano da una partita all'altra).
- **Tempo e minuti**: il tempo si legge da `period` (un recupero del 1° tempo resta
  nel 1° tempo); i minuti mostrati sono assoluti (51', non 6' del 2° tempo). Si
  analizzano solo i tempi regolamentari; i gol dei supplementari sono contati a
  parte e non entrano nei grafici. Autogol nostri = gol subiti.
- **Gol ravvicinati**: due o più gol subiti nella stessa partita entro N minuti,
  anche a cavallo dell'intervallo. Soglia 3'/5'/10' con i pulsanti in testata
  (predefinita 5'); cambiare soglia o tab non ridisegna la sezione (attributo
  `data-w`/`data-tab`), quindi i dettagli aperti restano aperti.
- **Limiti dichiarati a video**: sotto 30' in campo una formazione non si confronta,
  sotto 60' (formazioni) / 180' (calciatrici) compare "campione piccolo"; con meno
  di 5 partite un avviso ricorda che i pattern sono indicativi. Il ruolo non è
  registrato, quindi niente schema tattico. Se manca la formazione iniziale di una
  partita, quella partita resta nei conteggi dei gol ma non nelle formazioni.
- **Colori**: blu `#4a8fe0` = 1° tempo, ambra `#d17a26` = 2° tempo (validati per
  protanopia/deuteranopia/tritanopia con ΔE > 24); il colore non è mai l'unico
  segnale (numeri, etichette, legenda).
- **Grafico "Minuti giocati" allungato**: mostra tutte le calciatrici con almeno
  1 minuto invece delle prime 8 (`barChartHtml` ha ora un parametro `limit`;
  marcatrici e assist restano alle prime 8). Chi ha 0 minuti resta solo nella
  tabella "Tutte le calciatrici" (superato in v3.23: ora compaiono anche le
  atlete a 0').
- **Costanti** (`index.html`, blocco Dashboard): `GS_WINDOWS`, `GS_MIN_FORM`,
  `GS_SMALL_FORM`, `GS_MIN_PLAYER`, `GS_SMALL_PLAYER`, `GS_RATE_MAX`,
  `GS_GOALS_SHOWN`.

**Provato** (browser, 8 partite di prova salvate in localStorage): totali, fasce e
episodi coincidono col mockup (15 gol, 67% nel 2° tempo, picco 45–60', 2 episodi a
5'); vista stagione e partita; cambio soglia e tab; casi limite (rosso, autogol
nostro, gol nel recupero del 1° tempo, gol nei supplementari, cambio nello stesso
minuto di un gol, evento senza `period`, partita senza formazione, nessun gol
subito). **Da provare con partite vere**: finora c'è una sola partita reale.

## Versione precedente: v3.17 — Messaggi d'errore OCR leggibili (20/09/2026)

### Novità v3.17 (20/09/2026)

**Contesto**: con "📷 Scatta foto" il caricamento della mattina falliva con un
errore dal backend, mentre da "Libreria foto" funzionava. In serata "Scatta
foto" ha funzionato (app v3.13 + backend v5.3), quindi l'errore non si è
ripetuto e **la sua causa non è confermata**.

- **Messaggi d'errore** (`humanOcrError`): risposta AI non valida ("La distinta
  non è stata letta… riprova con la pagina dritta e che riempie l'inquadratura
  oppure usa Libreria foto") e "L'AI ha rifiutato la richiesta", entrambi con il
  **dettaglio tecnico** in piccolo; gli errori dell'OCR restano visibili **30
  secondi** invece di 6. Se l'errore ricapita, copiare il messaggio esatto.
- **Ipotesi scartata (non pubblicata)**: la fotocamera dell'iPad scatta foto
  orizzontali (4032×3024) con la distinta verticale al centro; il codice
  taglia le foto orizzontali in strisce a piena larghezza, quindi la pagina
  occupa ~40% di ogni striscia e il testo arriva ~2× più piccolo (simulato: da
  ~1200 px a 1568×388). Era stato scritto un ritaglio della pagina
  (`findPageBox`: soglia di Otsu su miniatura + protezioni di dimensione e di
  contrasto), ma non era dimostrato necessario e non è mai stato provato con una
  foto reale: rischio di tagliare la colonna dei numeri per un vantaggio
  ignoto. **Rimosso prima della pubblicazione**; resta nella cronologia git
  (commit `6852a35`) e si può riprendere se "Scatta foto" ridà l'errore.

## Versione precedente: v3.16 + backend v5.3 — Numeri di maglia scritti a mano (20/09/2026)

### Novità v3.16 + backend v5.3 (20/09/2026)

**Problema emerso alla prima partita reale**: caricata la distinta, tutti i
numeri di maglia risultavano vuoti e sono stati inseriti a mano dalla foto.
**Causa**: sulle distinte della Fiamma Monza i numeri di maglia non sono
stampati: si scrivono **a mano con il pennarello** nella cella "N° del Ruolo"
poco prima della chiamata dell'arbitro (cifre grandi, che sconfinano verso il
margine). Il prompt del backend (v4.2, scritto per un PDF digitale con celle
vuote) diceva che quella cella è "MOLTO SPESSO VUOTA" e imponeva `null` se i
numeri sembravano il contatore di riga: il modello scartava i numeri veri.
Sulla foto ci sono due tipi di numeri a sinistra: il **contatore di riga**
stampato piccolo *fuori* dalla tabella (1, 2, 3…) e i **numeri di maglia** a
mano *dentro* la tabella.

- **Backend v5.3 (solo prompt, nessun nuovo scope)**: descrive i due tipi di
  numeri e dice di leggere sempre quello a mano nella cella. Il numero di maglia
  è **solo** la colonna con il titolo "N° del Ruolo" (regola già della v4.2),
  con un punto di riferimento fisso: è la cella subito a sinistra della data di
  nascita; la colonnina senza titolo più a sinistra non è mai il numero, anche
  se una cifra a penna la sfiora (nella foto il "13" tocca il contatore). `null` solo se la
  cella è vuota (distinta digitale non compilata) o la cifra è davvero
  ambigua ("meglio vuoto che sbagliato"); numeri di una squadra tutti diversi,
  se ne legge due uguali ricontrolla. Resta la protezione contro il contatore:
  se le uniche cifre viste sono quelle stampate nel margine e sono esattamente
  1, 2, 3… → `null` (caso del PDF digitale su cui era nata la v4.2).
- **Frontend v3.16** (`applyOcrResult`): (1) una nuova scansione che non
  legge il numero **non cancella** più quello già presente, es. inserito a
  mano; (2) se la nuova lettura cambia un numero, formazione ed eventi seguono
  (`relinkPlayerRefs`, v3.14); (3) il numero letto è sempre un intero valido
  o vuoto, mai `NaN`. **`BACKEND_MIN_VERSION` = 5.3**: finché un deployment non
  è alla v5.3, "Verifica versioni" mostra l'avviso.
- **Verificato sull'iPad (20/09/2026, sera)**: con il backend v5.3 su "Senza
  titolo" i numeri di maglia scritti a mano arrivano correttamente sia da
  "Scatta foto" sia da "Libreria foto" (stessa distinta, prima tutti vuoti).
  Il prompt non si poteva eseguire dall'ambiente di sviluppo (la chiave è nelle
  Script Properties): provati lì solo la costruzione del prompt e la fusione
  frontend con risposte simulate.

## Versione precedente: v3.15 — Niente più tag ruolo (GK) a video (20/09/2026)

### Novità v3.15 (20/09/2026)

Alla prima partita reale il tag **GK** compariva ancora accanto ad alcune
atlete (quelle che l'OCR aveva marcato come portiere con "(P)"). Il ruolo non è
un dato utile per chi usa l'app, e in v3.9 era stato tolto solo dalla
formazione. Ora non compare più **in nessuna schermata**:
- menu di scelta dell'atleta (goal, assist, cartellini, cambi): tolto `[GK]`
- riepilogo: tabella marcatrici e pannelli statistiche per squadra: tolto il badge
- modale "➕ Atleta": tolto il selettore del ruolo (ora le atlete aggiunte a mano
  hanno sempre `role: ''`); rimossi anche `ROLES`, `ROLE_LABELS` e il CSS
  `.player-role-badge*`, non più usati
- Il campo `role` **resta nel modello dati**: lo imposta l'OCR per i "(P)", ordina
  la formazione (portiere in cima) e alimenta la colonna Ruolo degli export
  (Excel, PDF, Sheets, schema a 12 colonne invariato). Per toglierla anche
  dagli export basta dirlo.

**Provato** (browser): menu goal, riepilogo e modale senza `[GK]`/badge/selettore;
con il cronometro in marcia, aprire "➕ Atleta", correggere un'atleta e salvare
non interrompe il tempo (stesso timer, il conto continua a modale aperta e dopo).

## Versione precedente: v3.14 — Correzione atlete che segue eventi e formazione (20/09/2026)

### Novità v3.14 (20/09/2026)

**Problema emerso alla prima partita reale**: il nome importato dall'OCR era
sbagliato (SOLINZI invece di SGUINZI). In partita l'unico strumento sulla rosa
era "➕ Atleta", che serve solo ad aggiungere; correggere un nome era possibile
solo nella schermata rose, prima del fischio. In più, un'atleta è identificata
ovunque dalla coppia **numero + nome** (formazione, eventi, statistiche) e gli
eventi ne memorizzano una copia: cambiando nome o numero dopo un goal, il goal
restava legato al nome vecchio e spariva da statistiche e marcatrici, e le
titolari perdevano lo stato "titolare" (quindi i minuti).

- **`relinkPlayerRefs(side, oldP, newP)`**: quando si cambia nome o numero di
  un'atleta, formazione ed eventi (marcatrice, assist, cartellino, cambi) della
  **stessa squadra** vengono aggiornati. Una squadra avversaria con un nome
  uguale non viene toccata. Usata da `confirmRosterRow` (schermata rose, ✓) e
  dalla nuova modale sotto. Nessun cambio al modello dati né agli export.
- **Correzione in partita**: la modale "➕ Atleta" (ora "Aggiungi o correggi
  calciatrice") ha un menu **"Correggi una calciatrice già in rosa"**. Scelta
  un'atleta, i campi si precompilano e il pulsante diventa **"Salva
  correzione"**; senza scelta resta "Aggiungi" come prima. Anche l'aggiunta
  ora crea `birthDate: ''` come le altre righe.
- **Partita già giocata con il problema**: da riepilogo → ✏️ Modifica → ✏️
  sull'evento → riselezionare l'atleta giusta; oppure correggere l'atleta con la
  nuova modale. Farlo prima di "Sincronizza su Sheets".

**Provato** (browser): rinomina + numero dalla rosa e dalla modale; goal,
assist, giallo, cambio e formazione seguono; goal della squadra avversaria con
lo stesso nome intatto; statistiche (goal, assist, titolare) corrette; nuova
atleta ancora aggiungibile e salvata.

## Versione precedente: v3.13 — Verifica versioni app/backend (20/09/2026)

### Novità v3.13 + backend v5.2 (20/09/2026)

**Problema**: sull'iPad non c'era modo di sapere se l'app e il backend fossero
l'ultima versione. Il frontend è servito da GitHub Pages con `max-age=600` e la
web app da Home Screen può tenerne una copia vecchia; il backend ha 3 deployment
e il ping GET rispondeva con lo stesso testo ("v5") per le versioni 13 e 14.

- **`APP_VERSION`** (frontend) e **`BACKEND_VERSION`** (`backend/Code.gs`) sono
  due costanti da **aggiornare ad ogni modifica** del rispettivo file.
  `BACKEND_MIN_VERSION` in `index.html` è la versione minima di backend che quel
  frontend richiede.
- La versione dell'app compare in **Home** (accanto al sottotitolo) e in
  **Impostazioni**.
- **⚙️ Impostazioni → "🔍 Verifica versioni (app + backend)"**:
  - *App*: rilegge `index.html` dal server senza cache e confronta `APP_VERSION`.
    Se online c'è una versione più nuova compare **"Ricarica ora"**.
  - *Backend*: chiama il ping GET dell'URL salvato (o scritto nel campo) e legge
    `version`. Distingue: ok · versione non dichiarata (backend precedente alla
    5.2) · troppo vecchio · errore di rete · URL non impostato. Ogni riga ha
    icona + testo. Il controllo riguarda **il deployment raggiunto da quell'URL**:
    è quello che l'iPad usa davvero.
- Backend v5.2: il ping GET restituisce `version`. **Nessun nuovo scope**: non
  serve ri-autorizzare, basta pubblicare la nuova versione sui **3** deployment.
- **Limite**: l'app che gira sull'iPad prima di ricevere la v3.13 non ha il
  pulsante. La prima volta serve chiudere/riaprire l'app (o rimuovere e
  riaggiungere l'icona) finché in Home non compare "v3.13".
- Nessuna modifica alla logica di partita.

**Provato** (browser, risposte del backend simulate): tutto ok, backend senza
versione, backend 5.1, backend 5.10 (confronto numerico, non testuale), errore
di rete, URL vuoto, app indietro rispetto al server, file online senza versione.

## Versione precedente: v3.12 — Schermo sempre acceso + cronometro ripristinabile (20/09/2026)

### Novità v3.12 (20/09/2026)

**Problema**: l'app non faceva nulla per impedire all'iPad di andare in pausa
durante la partita (nessun Wake Lock), e se iPadOS scartava la pagina mentre
l'iPad era bloccato il cronometro tornava indietro all'ultimo evento/pausa.

**1) Screen Wake Lock** (blocco `Navigazione`, `showScreen`)
- Lo schermo resta acceso su **Setup, Formazione e Partita** (`WAKE_SCREENS`),
  cioè da "Nuova partita"/riapertura fino a "Termina partita". Su Home,
  Riepilogo e Dashboard il blocco viene rilasciato: l'iPad può riposare.
  Anche la modalità "✏️ Modifica" di una partita conclusa lo riacquisisce.
- Il browser rilascia il lock da solo quando la pagina non è visibile (app in
  background, iPad bloccato): `visibilitychange` lo richiede di nuovo al rientro.
- Nella schermata partita, accanto al periodo, un badge mostra lo stato:
  **🔆 Schermo sempre acceso** (verde) oppure **⚠️ Schermo non protetto**
  (giallo: API non disponibile, iPadOS troppo vecchio, o pagina non visibile).
  Icona e testo sempre presenti, il colore non è mai l'unico segnale.
- **Limite noto**: il Wake Lock NON impedisce lo spegnimento causato dalla
  **chiusura della cover** (sensore magnetico hardware). Va disattivato nelle
  Impostazioni di iPadOS (vedi "Da verificare").

**2) Cronometro ripristinabile dopo la riapertura**
- La partita salva ora `timer.runningSince` (istante dell'ultimo avvio, `null`
  in pausa) e `timer.elapsedMs` come **base** fino a quell'avvio (prima era il
  tempo "vivo" al momento del salvataggio). `startTimer()` ora salva subito.
- Riaprendo dallo storico una partita non conclusa con `runningSince`
  valorizzato (`restoreRunningTimer`), il tempo trascorso nel frattempo si somma
  alla base e il cronometro **riparte in marcia**, con un avviso.
- Oltre `TIMER_RECOVERY_MAX_MS` (2 ore) il salvataggio è considerato abbandonato
  (partita dimenticata aperta): cronometro **in pausa** alla base salvata, con
  avviso a controllare il tempo.
- Nessun impatto sulle partite vecchie (senza `runningSince`) né sull'export:
  per le partite concluse `elapsedMs` coincide con il tempo finale come prima.

**Provato** (browser, `navigator.wakeLock` simulato): richiesta su Setup/Match,
nessuna richiesta doppia, rilascio da hidden e nuova richiesta al ritorno,
rilascio a fine partita e su Home, riacquisizione in modifica; cronometro:
ripristino a 06:00 con base 1:00 + 5 min, caso oltre 2 ore in pausa, `runningSince`
azzerato su pausa/prossimo periodo. Da provare sul campo con l'iPad reale.

## Versione precedente: v3.11 — Partite concluse modificabili (14/09/2026)

### Novità v3.11 (14/09/2026)

**Correzione dati dopo la fine della partita.** Finora una partita marcata
"Completata" si apriva solo sul riepilogo di sola lettura: per correggere un
errore (un goal segnato dalla giocatrice sbagliata, un cartellino attribuito
al tempo sbagliato, ecc.) non c'era alternativa a cancellare la partita e
rifarla da capo. Ora:

- Sul riepilogo, un nuovo pulsante **"✏️ Modifica"** (accanto a Home) chiede
  conferma esplicita ("le correzioni restano solo su questo dispositivo
  finché non premi di nuovo Sincronizza") e riapre la partita nella
  schermata di gara normale, ma con il cronometro e i suoi controlli
  nascosti (sostituiti da un banner "Modalità modifica") — non deve poter
  ripartire un tempo su una gara già finita. Da lì rosa, formazione ed
  eventi sono modificabili con gli strumenti già esistenti; un pulsante
  "↩️ Torna al riepilogo" chiude la modifica.
- **Modifica diretta di un evento**: ogni evento in cronologia ha ora,
  oltre alla ×, anche una ✏️ che riapre il modal precompilato con marcatrice,
  assist, tipo, minuto/tempo ecc. già impostati — non serve più cancellare e
  reinserire un evento per correggerlo. Il punteggio resta coerente anche
  se si cambia squadra o tipo di un goal (autogol ↔ regolare): l'effetto
  del goal originale viene prima annullato, poi riapplicato con i nuovi dati.
  Nel riepilogo la cronologia resta invece di sola lettura (le azioni di
  modifica/elimina compaiono solo nella match-screen), per evitare tocchi
  accidentali su dati già consolidati fuori dal percorso guidato sopra.
- La partita registra ora anche **`editedAt`** (quando si chiude la
  modifica): il riepilogo mostra "✏️ Ultima modifica: ..." sotto la data, e
  il pulsante "☁️ Sincronizza su Sheets" lampeggia quando ci sono modifiche
  non ancora inviate (mai sincronizzata, oppure modificata dopo l'ultimo
  invio) — per non dimenticarsi di rimandare la correzione online. Nessuna
  modifica al backend: la sincronizzazione già sostituiva le righe esistenti
  per `match.id` invece di accodarle, quindi correggere e ri-sincronizzare
  non crea doppioni su Sheets.

### Novità v3.10 — Minuto ed evento diviso in "tempo" (13/09/2026)

Nella schermata di inserimento evento (goal, ammonizione, espulsione,
sostituzione), la riga "Minuto" ora è divisa in due metà:
- **a sinistra**: campo minuto, editabile, che rappresenta il minuto **nel
  tempo scelto** (es. "5" e non più "50");
- **a destra**: due pulsanti **1° T** / **2° T** per scegliere a quale tempo
  appartiene l'evento (comportamento identico alla selezione squadra/tipo già
  presente nello stesso modal).

Il minuto assoluto di partita (usato per l'ordinamento cronologico degli
eventi e per le esportazioni, es. "50'") si calcola sommando il minuto
digitato all'offset del tempo selezionato (1° T = +0, 2° T = +45). All'apertura
del modal il tempo è precompilato in base al cronometro in corso, ma resta
liberamente modificabile per correggere un evento inserito in ritardo, senza
dover fare il calcolo a mente. Se l'evento cade in un eventuale supplementare
(1°/2° supplementare, gestiti dal cronometro ma non esposti come pulsanti
qui) il tempo pre-impostato viene comunque rispettato finché non si tocca uno
dei due pulsanti 1° T / 2° T.

Corretto anche un piccolo difetto preesistente nello stesso modal: cambiare
squadra o tipo goal dopo aver digitato il minuto ne azzerava il valore al
successivo ridisegno del pannello (ora il valore digitato viene sempre
salvato prima di ridisegnare).

### Novità v3.9 (13/09/2026)

Rimosso il badge di ruolo (GK/DEF/MID/FWD/LM, o "—" se assente) dalle righe
della schermata "Formazione iniziale", per entrambe le squadre: confermato
in precedenza che il ruolo non è un campo utile per chi usa l'app (era stato
tolto già come colonna dalla rosa). Il campo `role` resta comunque nel
modello dati — lo imposta l'OCR per i portieri "(P)" — perché continua ad
alimentare l'ordinamento della lista (portieri in cima) e la colonna Ruolo
negli export; è stato tolto solo dalla visualizzazione di questa schermata.

### Novità v3.8 (13/09/2026)

**1) Pulsante "svuota tutta la rosa" per squadra**

Nella schermata "Rose calciatrici", accanto al contatore "X atlete" di ogni
pannello (Casa/Ospiti), un pulsante 🗑️ chiede conferma e cancella l'intero
elenco di quella squadra in un tocco — prima si poteva eliminare solo una
riga alla volta con la ✕.

**2) Pulsante "deseleziona tutte" nella formazione iniziale**

Segnalato un contatore "1/11" già valorizzato all'ingresso nella schermata
"Formazione iniziale" pur senza alcuna titolare selezionata a video. Il
contatore riflette fedelmente `lineup[side].length`: uno stato del genere può
comparire riprendendo una partita già salvata in precedenza (es. una prova
fatta prima della gara) con una selezione parziale rimasta in memoria, oppure
tornando indietro e avanti nel flusso di setup dopo aver già toccato una
titolare (comportamento voluto, per non perdere le scelte già fatte se si
torna a correggere la rosa). In entrambi i casi ora c'è un pulsante 🗑️
accanto al contatore di ciascuna squadra per azzerare la selezione con un
tocco, invece di dover deselezionare una per una.

**3) Corretto: la lettura OCR duplicava le atlete invece di correggerle**

Segnalato che, passando da "Rose calciatrici" a "Formazione iniziale", il
numero di maglia di alcune atlete della squadra ospite risultava diverso
(es. "9" diventato "90"). Causa individuata in `applyOcrResult`: ogni
scansione della distinta veniva **accodata** alla rosa esistente senza
controllare se un'atleta con lo stesso nome fosse già presente — un secondo
scatto/scansione (es. dopo una foto sfocata, o rifacendo l'inquadratura)
aggiungeva una riga in più invece di correggere quella già letta, lasciando
in rosa sia il numero vecchio sia quello nuovo per la stessa persona. Il
commento nel codice dichiarava già questa intenzione ("il nome letto ha la
precedenza, corregge una lettura precedente") ma non era mai stata
implementata per le singole atlete, solo per il nome squadra.

Corretto: la nuova lettura ora viene confrontata per nome (stessa
normalizzazione usata per scartare le righe duplicate tra le strisce
sovrapposte) con le atlete già in rosa — se il nome coincide, il numero di
maglia/data di nascita/ruolo vengono aggiornati sulla riga esistente invece
di crearne una nuova; solo un nome mai visto genera una riga aggiuntiva. Il
messaggio di esito ora distingue "N nuove" da "M corrette". Vale per tutte
e tre le vie di caricamento (fotocamera, libreria foto, Drive/PDF), che
condividono la stessa funzione di merge.

### Novità v3.7 (13/09/2026)

**Caricamento distinta: tre sorgenti esplicite, non più due**

Prima la riga sopra ogni rosa (Casa/Ospiti) mostrava solo due pulsanti,
"Scatta foto" (apre subito la fotocamera) e "Carica file" (sfoglia la
cartella Drive "Distinte"); la possibilità di scegliere una foto già
presente in libreria/rullino esisteva già, ma solo come link secondario
"Sfoglia dal dispositivo" nel footer della modale Drive — poco visibile.

- Aggiunto un terzo pulsante di pari livello, **"🖼️ Libreria foto"**, tra
  "Scatta foto" e "Carica file": apre un normale selettore file
  (`<input type="file">` senza `capture`, quindi il sistema operativo
  propone la libreria foto/rullino insieme alle altre opzioni), per foto o
  PDF già salvati sul dispositivo — non solo dalla cartella Drive fissa.
- La riga dei tre pulsanti (`.ocr-upload-row`) è passata da 2 a 3 colonne;
  ridotti leggermente padding/font per restare leggibile in orizzontale su
  iPad.
- Nessuna nuova logica di invio: la gestione file (immagine → ritaglio a
  strisce ad alta risoluzione; PDF → invio diretto in base64) è stata
  estratta dalla vecchia `handleLocalPick` in una funzione condivisa
  `handleFilePick(input, side)`, richiamata sia dal nuovo pulsante sia dal
  vecchio "Sfoglia dal dispositivo" nella modale Drive (che resta, come
  ripiego, se la cartella Drive non si apre).

### Novità v3.2 (12/09/2026)

**1) Sezione "Rose calciatrici": 4 colonne**

| Colonna | Contenuto |
|---------|-----------|
| N° | numero di maglia (ex "N. ruolo" della distinta) |
| COGNOME E NOME | testo libero |
| DATA NASCITA | testo libero (`GG/MM/AAAA`), già estratta dall'OCR |
| AZIONI | ✕ rossa · M gialla · ✓ verde |

- La riga è in **sola lettura** per default (niente modifiche accidentali a bordo
  campo): mostra ✕ (elimina la riga) e **M** gialla (apre i 3 campi in modifica).
- In modifica i 3 campi sono `input` a **testo libero**; i pulsanti diventano
  ✕ (elimina) e **✓** verde (conferma inserimento manuale o modifica).
- "+ Aggiungi calciatrice" crea la riga già in modifica.
- ✕ chiede conferma solo se la riga ha contenuto.
- La colonna **Ruolo** (menù a tendina GK/DEF/MID/FWD/LM) **non esiste più**: la
  distinta FIGC non lo riporta. Il campo `role` **resta nel modello dati** — lo
  imposta l'OCR per i portieri "(P)" e la modale "Atleta" durante la partita — e
  continua ad alimentare l'ordinamento della formazione e la colonna Ruolo negli
  export (Excel, PDF, Sheets: **schema a 12 colonne invariato**).
- Nuovo campo `birthDate` sul giocatore, solo lato rosa/localStorage: le partite
  già salvate vengono migrate all'apertura (`birthDate: ''`).
- Stato di modifica in `state.rosterEdit[side]` (bozze per indice riga): niente
  scrittura sul modello finché non si preme ✓.

**2) "Carica file" apre la cartella Distinte su Google Drive**

Un'app web **non può** aprire una cartella locale (`G:\My Drive\...` non esiste
neppure sull'iPad): il browser non consente di impostare la cartella di partenza
del selettore file. La cartella viene quindi letta **dal backend Apps Script**,
che gira con l'account Google di Max:

| Azione backend | Effetto |
|----------------|---------|
| `driveList` | elenco dei file di "Distinte" dal più recente (nome, data, KB, tipo) |
| `driveOcr` + `fileId` | **PDF** → letto e interpretato dal backend (blocco `document` Anthropic, nessuna perdita di risoluzione); **immagine** → restituita al client in base64, che applica la solita pipeline a strisce |

- Il pulsante "Carica file" apre una modale con l'elenco delle distinte; un tocco
  avvia l'OCR. I campi estratti sono gli stessi 3 di "Scatta foto".
- Ripiego sempre disponibile: "Sfoglia dal dispositivo" (foto in galleria o PDF),
  anche con `action:'ocr'` + `pdfBase64`.
- La cartella è risolta per percorso (My Drive → From Dropbox → CI Fiamma monza
  prima squadra → Distinte) e l'ID viene messo in cache in `DISTINTE_FOLDER_ID`.

**Autorizzazione Drive — FATTA il 12/09/2026 alle 22:13** (`testDriveDistinte`
eseguita da Max, consenso `drive.readonly` concesso; log: `Cartella trovata:
Distinte (id 1FNK8xUBjx8RyjX5vBkW9e1eG9KLA8Ue0)`). Lo scope è dichiarato
esplicitamente in `appsscript.json`, quindi va tenuto lì: senza quella riga
`DriveApp` fallisce anche con il consenso concesso.

**Deployment**: versione 11 sui **3** deployment attivi il 12/09/2026 alle 22:16;
versione **12 (v4.1)** alle 23:12; versione **13 (v4.2)** alle 23:25.

### Correzione v4.1 — `teamName` dall'intestazione (12/09/2026, 23:12)
Nel campo squadra arrivava `A.S.D. FIAMMA MONZA 1970 - C.S.D. UESSE SARNICO 1908
(A)`: il modello leggeva la riga "Distinta dei/delle giocatori/trici partecipanti
alla gara", che contiene **due** squadre. Il prompt ora dice dove guardare:
- il nome squadra sta **in cima**, sotto "F.I.G.C. - LEGA NAZIONALE DILETTANTI",
  preceduto dalla matricola (`953833 A.S.D. FIAMMA MONZA 1970`) → si toglie la
  matricola
- la riga della gara è vietata, con un **controllo finale**: due nomi separati da
  trattino, o `(A)`/`(C)` in fondo, significano riga sbagliata

### Correzione v4.2 — `num` = cella "N° del Ruolo" (13/09/2026, 23:25)
Sulla rosa comparivano numeri di maglia **1, 2, 3, …** progressivi mentre sulla
distinta quelle celle sono vuote. Ingrandendo la distinta si vede che il "1" e il
"2" sono stampati **nel margine, FUORI dal bordo sinistro della tabella**: è il
contatore di riga, non il numero di maglia. Il prompt ora:
- descrive la colonnina del margine come elemento da ignorare
- definisce `num` come il contenuto della cella intestata **"N° del Ruolo"**, la
  prima **dentro** la tabella, "molto spesso vuota" → `null`
- impone una **verifica finale**: se i numeri risultanti sono esattamente
  1, 2, 3, … nell'ordine delle righe, è il contatore → `num = null` su tutte

Test dopo le due correzioni, stesso PDF: `teamName` = `A.S.D. FIAMMA MONZA 1970`
(una sola squadra), tutti e 20 i `num` = `null`, 20 nomi e 20 date di nascita
corretti.

### v3.6 / backend v5 — Dashboard statistiche e Report via email (13/09/2026)

**Dashboard** (pulsante `📊 Dashboard` in home, accanto a Impostazioni).
Un solo schermo con un menu a tendina in testa: **"Tutta la stagione"** oppure
una **singola partita**. La squadra di riferimento non si configura: è dedotta
come il nome che ricorre più spesso nello storico (`detectOurTeam`), quindi ogni
partita sa da sola se eravamo in casa o in trasferta.

| Vista | Indicatori |
|-------|-----------|
| Stagione | partite, bilancio V–N–P, punti e media, gol fatti/subiti e media, differenza reti |
| Partita | risultato, esito, gol fatti/subiti, cartellini |

Sotto, tre grafici a barre orizzontali (⚽ marcatrici, 🅰️ assist, ⏱️ minuti
giocati, primi 8) e la tabella completa delle calciatrici con presenze, minuti,
gol, assist, gialli, rossi.

*Scelte di visualizzazione*: ogni grafico rappresenta **una sola grandezza**,
quindi usa **un solo colore** (blu `#5598e7`) — il colore non codifica identità,
la posizione in classifica sì; niente palette categoriche da validare. I colori
di stato (giallo/rosso) restano solo in tabella e viaggiano **sempre con icona ed
etichetta**, mai da soli. Valori scritti in chiaro a fine barra.

**Report** (pulsante `📄 Report` in home, accanto a Dashboard). Tre passi:
1. scegli la partita dall'elenco (con data e risultato)
2. scegli il formato: **PDF** (referto) o **Excel** (dati)
3. destinatari + oggetto, poi **📧 Invia** — oppure **⬇️ Scarica** sul dispositivo

**Perché l'email passa dal backend**: un'app web non può allegare un file a una
mail (`mailto:` non supporta allegati). Il report viene generato sull'iPad,
inviato al backend in base64 e spedito da `MailApp`, che gira con l'account
Google proprietario dello script: **il mittente è la casella Gmail di Max**.
Nuova action `sendReport`, nuovo scope `script.send_mail`, quota Gmail gratuita
100 destinatari/giorno (la risposta riporta quante ne restano).

**Refactoring abilitante**: `computePlayerStats(side, match)`, `exportMatchPdf`
e `exportMatchXlsx` accettano ora una partita qualsiasi e, con `asBase64`,
restituiscono `{filename, mimeType, dataBase64}` invece di scaricare il file.

**Autorizzazione — passo a carico di Max, PRIMA di pubblicare**: nell'editor
Apps Script eseguire una volta `testInvioEmail()` e concedere il permesso di
inviare email; solo dopo pubblicare la nuova versione sui 3 deployment. Il
codice v5 è già salvato nell'editor, i deployment sono ancora alla versione 13.

24 test automatici sull'aggregazione (squadra dedotta, casa/trasferta, bilancio,
gol nostri vs avversari, assist, presenze, minuti, ordinamento, stati vuoti,
escape HTML): tutti verdi.

### v3.5 — Messaggi d'errore leggibili a bordo campo (13/09/2026)
L'OCR mostrava il JSON grezzo dell'API. `humanOcrError()` traduce ora i casi
noti in una frase con la contromossa: credito API esaurito, rate limit, chiave
rifiutata o mancante, cartella Drive non trovata, rete assente, URL backend non
impostato. Quando l'OCR non è disponibile il messaggio ricorda che si può
compilare la rosa a mano con "+ Aggiungi calciatrice".

**Nota operativa (13/09/2026)**: il credito dell'account API Anthropic collegato
a `CLAUDE_API_KEY` si è esaurito → `invalid_request_error: Your credit balance is
too low`. È un fatto di fatturazione, non un difetto dell'app: si ricarica su
console.anthropic.com → Plans & Billing (account **API**, diverso
dall'abbonamento Claude). Costo indicativo: ~$0,04 per distinta da foto,
sensibilmente meno da PDF.

### v3.4 — Cronometro: bug del blocco, conto alla rovescia, recupero (13/09/2026)

**Bug risolto: il tempo si fermava dopo ogni evento.** `renderMatchScreen()` è
la funzione di INGRESSO nella schermata partita: ricarica il cronometro dalla
partita salvata e lo mette in pausa (`running = false`). Veniva però richiamata
anche dopo ogni goal, ammonizione, espulsione, sostituzione e cancellazione
evento: il cronometro si fermava, l'intervallo restava appeso e i secondi
trascorsi dall'ultimo salvataggio andavano persi. Ora:
- `renderMatchInfo()` aggiorna punteggio, nomi e cronologia **senza toccare il
  cronometro** ed è ciò che viene chiamato dopo gli eventi
- `renderMatchScreen()` resta solo per l'ingresso nella schermata e ora pulisce
  anche l'intervallo e riallinea il pulsante
- `persistCurrent()` salva il tempo **vivo** (`currentElapsedMs()`), non più
  solo quello congelato all'ultima pausa, con una guardia `timer.matchId` che
  impedisce di scrivere il cronometro di una partita dentro un'altra

Il tempo ora avanza fino a Pausa o Termina partita, qualunque cosa si registri.

**Conto alla rovescia.** A destra del tempo trascorso c'è un secondo cronometro
che mostra quanto manca alla fine del periodo: `PERIOD_DURATIONS = [45, 45, 15,
15]` minuti. Superato lo zero conta in avanti con il segno `+` in rosso
("Oltre il tempo").

**Minuti di recupero.** Casella numerica + **spunta verde** a lato dei due
cronometri. Alla conferma il valore:
- allunga il periodo, quindi entra nel conto alla rovescia (45' + 3' → mancano
  3 minuti in più)
- compare nell'etichetta del periodo come `1° tempo +3`, così il cronometro
  crescente si legge sapendo dov'è la fine
Il recupero è memorizzato **per periodo** (`timer.stoppage[]`), salvato con la
partita e riproposto nella casella quando si cambia periodo. Valori ammessi
0–30; input non numerico ripulito.

18 test automatici sulla logica (formattazione, countdown, recupero, cambio
periodo, supplementari, clamp, tempo vivo): tutti verdi.

### Correzione frontend v3.3 — barra Home dell'iPad (13/09/2026)
Sull'iPad in standalone l'**indicatore Home** (la barra bianca in fondo allo
schermo) sta SOPRA la pagina e copriva il pulsante "Termina partita". Il meta
`viewport-fit=cover` c'era già, ma nessuna regola CSS usava
`env(safe-area-inset-*)`. Ora il margine di sicurezza inferiore è applicato a:
`.events-sidebar` (che contiene "Termina partita"), `.match-main`,
`#home-screen`, `#setup-screen`, `#lineup-screen`, `#summary-screen`.
Su desktop e Android `env()` vale 0, quindi il layout non cambia.

### Correzione frontend v3.3 — nome squadra sovrascritto dall'OCR (13/09/2026)
Il campo squadra veniva riempito solo se **vuoto**, quindi una lettura sbagliata
salvata in precedenza restava lì per sempre. Ora il nome letto dalla distinta ha
sempre la precedenza e aggiorna anche `state.currentMatch[side].name`.

**Test end-to-end (12/09/2026, 22:20)** — `driveList` + `driveOcr` sul PDF
"fiamma monza uesse sarnico.pdf" della cartella Drive: cartella elencata
correttamente, `pdfReceived: true`, `rowsCounted: 20`, **20/20 calciatrici** con
cognome/nome e data di nascita corretti, `teamName` =
"A.S.D. FIAMMA MONZA 1970". Nota: sulla distinta digitale il portiere non è
marcato "(P)", quindi `role` torna vuoto per tutte — si imposta a partita in
corso dalla modale Atleta.

Nota storica (procedura da ripetere a ogni nuovo scope):
il backend v4 aggiunge lo scope `drive.readonly`. Nell'editor Apps Script
eseguire una volta `testDriveDistinte()` e accettare la richiesta di accesso a
Drive; solo dopo pubblicare la nuova versione sui 3 deployment attivi. (Se si
pubblica prima, la web app può chiedere la ri-autorizzazione e OCR/sync si
fermano.)

## Versione precedente: v3.1 — OCR multi-immagine (12/09/2026)

### Funzionalità (riepilogo)
- Home: storico partite, Nuova partita, Backup JSON, Importa, Impostazioni (URL backend)
- Setup partita: nomi squadre, rose casa/ospiti (OCR da foto o file, editing inline, aggiunta manuale)
- Formazione iniziale: selezione 11 titolari per squadra
- Match live: cronometro multi-periodo, eventi (goal/assist, gialli, rossi, sostituzioni), sidebar cronologia
- Summary: statistiche per calciatrice (G/A/Y/R/MIN), marcatrici, cronologia
- Export: JSON backup, Excel 4 fogli, PDF referto, Sincronizzazione Google Sheets (idempotente)

### Novità v3.1 — OCR distinte robusto (12/09/2026)
**Problema**: da foto iPad di una distinta cartacea l'OCR restituiva nomi di
fantasia (es. "BIGNESE SOFIAN RAFA" per ARNESE SOFIA). Causa: l'API Anthropic
riduce ogni immagine a ~1568 px sul lato lungo (~1,15 MP); una pagina A4 intera
arriva al modello con caratteri di ~10 px e i nomi vengono "indovinati".

**Soluzione** (frontend `index.html`, blocco "OCR via Claude API"):
- `prepareOcrImages(file)`: dalla foto genera 5 immagini →
  1 pagina intera a bassa risoluzione (contesto, nome squadra, conteggio righe)
  + 4 strisce sovrapposte (8%) della parte sinistra della distinta (62% della
  larghezza: N. ruolo, data di nascita, cognome e nome), ciascuna entro i limiti
  API (≤1568 px, ≤1,15 MP) → il testo arriva ~2× più grande per lato
- `enhanceContrast`: scala di grigi + stretch dei livelli 2°/98° percentile
  (carta grigia/riflessi → bianco, testo → nero)
- Foto orizzontali (W>H): niente ritaglio colonne, solo strisce a piena larghezza
- Dedup client-side dei nomi (le strisce si sovrappongono)
- Messaggio finale con conteggio "da verificare" (nomi con `?` o ILLEGGIBILE) e costo
- Costo stimato aggiornato ai prezzi Sonnet 4.5 ($3/M in, $15/M out): ~$0.04 per distinta

**Backend `Code.gs` v3** (deployato il 12/09/2026 come versione 10 su tutti e 3 i
deployment attivi):
- `handleOcrRequest` accetta `images[]` (nuovo) oppure `imageBase64` (compatibilità)
- Prompt con istruzioni per lettura a strisce, dedup per data di nascita + cognome,
  controllo del numero di righe; output con `birthDate` e `rowsCounted`
- Risposta con `imagesReceived` per diagnostica

**Test eseguito** (12/09/2026, dal browser sul sito in produzione, distinta sintetica
3024×4032 con 20 nomi reali): 20/20 nomi corretti, nome squadra corretto,
rowsCounted 20, 5 immagini ricevute, ~15 s, 8.7k token input.

### Opzioni e costanti (`index.html`, blocco OCR)
| Costante | Valore | Significato |
|----------|--------|-------------|
| `OCR_MAX_EDGE` | 1568 | lato lungo massimo di ogni immagine inviata |
| `OCR_MAX_PIXELS` | 1150000 | area massima (~1,15 MP) per evitare la riduzione lato API |
| `OCR_STRIPS` | 4 | numero di strisce orizzontali |
| `OCR_STRIP_OVERLAP` | 0.08 | sovrapposizione tra strisce (frazione dell'altezza) |
| `OCR_LEFT_CROP` | 0.62 | frazione di larghezza tenuta per le strisce (foto verticali) |
| `OCR_JPEG_QUALITY` | 0.9 | qualità JPEG delle immagini inviate |
| `DISTINTA_MAX_EDGE` / `DISTINTA_JPEG_QUALITY` | 2400 / 0.85 | dimensione e qualità della foto di distinta conservata |
| `DISTINTE_DEF_NAME` (`Code.gs`) | Distinte definitive | cartella Drive delle foto di distinta (ID in cache nella Script Property `DISTINTE_DEF_FOLDER_ID`) |
| `OCR_RETRY_DELAYS_MS` | 2 s, 5 s | attese prima dei nuovi tentativi se la richiesta OCR cade per la rete |
| `APP_VERSION` | 3.55 | versione del frontend, da aggiornare ad ogni modifica di `index.html` |
| `GS_WINDOWS` | 3, 5, 10 | soglie (minuti) dei "gol ravvicinati" nella dashboard; predefinita 5 (`gsWindow`) |
| `GS_MIN_FORM` / `GS_SMALL_FORM` | 30 / 60 | minuti minimi per confrontare una formazione / sotto i quali compare "campione piccolo" |
| `GS_MIN_PLAYER` / `GS_SMALL_PLAYER` | 60 / 180 | come sopra, per le singole calciatrici |
| `GS_RATE_MAX` | 5 | fondo scala delle barre "gol ogni 90'" |
| `GS_GOALS_SHOWN` | 12 | righe di "Gol per gol" visibili prima di "Mostra gli altri" |
| `BACKEND_MIN_VERSION` | 6.8 | versione minima di backend richiesta dal frontend (Verifica versioni) |
| `BACKEND_VERSION` (`Code.gs`) | 6.8 | versione del backend, restituita dal ping GET |
| `WAKE_SCREENS` | setup, lineup, match | schermate su cui lo schermo resta acceso (Wake Lock) |
| OCR `max_tokens` (`Code.gs`) | 4000 | limite di token della risposta OCR (era 3000) |
| `TIMER_RECOVERY_MAX_MS` | 2 h | oltre questo intervallo un cronometro "in marcia" salvato non viene ripristinato |
| `VOICE_POLL_MS` | 4000 | ogni quanto l'iPad legge i comandi vocali nuovi (solo schermata partita, gara in corso) |
| `VOICE_UNDO_MS` / `VOICE_ERROR_MS` | 8 s / 12 s | durata del riquadro di conferma (con Annulla) / del riquadro d'errore |
| `OUR_TEAM_NAME` / `VOICE_OUR_TEAM` | FIAMMA MONZA | nome che identifica "fiamma" nei comandi vocali; "avversario" = l'altra squadra |
| `VOICE_UNKNOWN_PLAYER` | Non indicata | nome usato per l'avversaria senza numero ("gol avversario azione") |
| `VOICE_DONE_MAX` | 200 | comandi vocali già elaborati ricordati sull'iPad (contro la doppia applicazione) |
| `VOICE_MAX_AGE_MS` (`Code.gs`) | 2 min | oltre: comando "scaduto", mai applicato senza conferma |
| `VOICE_LATE_MS` (`Code.gs`) | 24 h | per quanto un comando scaduto si può recuperare dall'iPad |
| `VOICE_TIMEOUT_MS` / `VOICE_OFFLINE_MS` | 15 s / 20 s | limite di una richiesta / attesa prima dell'avviso rosso |
| `VOICE_LATE_POLL_MS` | 30 s | ricerca dei comandi da recuperare a partita conclusa |
| `VOICE_DUP_MINUTES` | 5 | distanza in minuti per l'avviso "già in elenco" nel recupero |
| `VOICE_DUP_MS` (`Code.gs`) | 15 s | stessa frase entro questo intervallo = doppione |
| `VOICE_SCAN_ROWS` (`Code.gs`) | 120 | righe recenti del foglio Comandi lette a ogni giro |
| `VOICE_TOKEN` (Script Property) | — | token condiviso Watch/iPad/backend; da creare a mano, mai nel repository |

## Changelog
| Data | Modifica |
|------|----------|
| 13/12/2026 | Frontend v3.55: staff Fiamma, Marco Silani al posto di Giacomo Gaggiani, aggiunto Oliviero Gritti |
| 13/12/2026 | Frontend v3.55: cartellino giallo/rosso anche allo staff avversario (Mister); costante `OPP_STAFF` |
| 12/12/2026 | Frontend v3.54 + backend v6.8: copia delle foto di distinta su Drive in "Distinte definitive" |
| 12/12/2026 | Frontend v3.54: foto delle distinte conservate sul dispositivo e stampabili (📋 Distinte) |
| 12/12/2026 | Frontend v3.54: la lettura distinta ritenta fino a 2 volte se la rete cade (errore visto ancora con "Scatta foto"). Solo frontend, `Code.gs` invariato |
| 02/12/2026 | Backend v6.7: OCR su `claude-sonnet-5-5` (il 4.5 è stato ritirato il 30/11). Pubblicato sui 4 deployment (versione 71) |
| 06/12/2026 | Frontend v3.53: blocco di 3 s su "Prossimo" e nuovo tasto "Indietro" per tornare al periodo precedente (ripristina il tempo giocato) |
| 02/12/2026 | Frontend v3.52 + backend v6.6: avviso grande quando l'iPad non riceve i comandi del Watch, limite di 15 s per richiesta, recupero con conferma dei comandi persi (stati `scaduto` / `scartato`). Da pubblicare su tutti i deployment |
| 26/11/2026 | Frontend v3.51: layout compatto per iPhone in orizzontale (media query altezza < 560 px: schermata partita scorrevole, colonna eventi 240 px, pulsanti più bassi); messaggio "Ruota il dispositivo"; sfondo html e `100dvh` contro la striscia bianca in basso. Da verificare su iPhone reale. Solo frontend |
| 26/11/2026 | Frontend v3.50: pulsante "Backup completo" rinominato "Esporta"; Esporta e "JSON" della partita aprono il pannello di condivisione (Mail, WhatsApp, AirDrop) con download come ripiego. Solo frontend |
| 08/11/2026 | Backend v6.3 + frontend v3.46: comandi vocali "tiro in porta nello specchio" / "fuori dallo specchio" (solo Fiamma, minuto dal timer). Da pubblicare su tutti e 4 i deployment |
| 15/11/2026 | Frontend v3.49: Dashboard, riquadri "Episodi ravvicinati" e "Chi era in campo quando subiamo" chiusi di default con pulsante Apri/Chiudi (aperti nel PDF e nello zoom) |
| 15/11/2026 | Backend v6.5: fix "Backend occupato" dal Watch (comando voice senza blocco obbligatorio, poll più leggero, errore reale registrato). Da pubblicare su tutti i deployment |
| 15/11/2026 | Backend v6.4 + frontend v3.48: comandi vocali tiro in porta avversario ("tiro in porta avversario nello specchio" / "fuori"). Da pubblicare su tutti i deployment |
| 15/11/2026 | Frontend v3.47: tiro in porta anche per la squadra avversaria (scelta squadra nella modale, silo avversarie, statistiche/Excel/Dashboard per squadra). Backend invariato |
| 08/11/2026 | Backend v6.2 + frontend v3.45: "Importa da Sheets" (foglio `PartiteJSON`, action `partiteFull`, `BACKEND_MIN_VERSION` 6.2); tiri in porta nel riepilogo partita, nella Dashboard e nel Report PDF; evento Tiro in porta nel foglio Eventi. Da pubblicare su tutti e 3 i deployment |
| 08/11/2026 | Frontend v3.45: pulsante "Tiro in porta" (nello specchio / fuori dallo specchio, solo Fiamma, dato di squadra, minuto dal timer) tra Goal e Giallo, con silo dedicato ed export Excel; fix menù "Vista" della Dashboard (voci invisibili). Solo frontend |
| 05/11/2026 | Frontend v3.44: zoom dei riquadri con sfondo opaco e pannello fino a 1600 px; nomi delle squadre avversarie per intero nel grafico "Quando subiamo" (`gsShortTeam` toglie sigle e codici, colonna nomi più larga). Solo frontend |
| 01/11/2026 | Frontend v3.43: se "Scatta foto" fallisce con "Nessuna risposta dal backend", il messaggio mostra il dettaglio tecnico (peso file, n. immagini, MB inviati, secondi) per capire la causa. Solo frontend, `Code.gs` invariato |
| 26/10/2026 | Frontend v3.42: in una partita conclusa la modale "➕ Atleta" si apre per correggere il numero di maglia (scelta atleta di entrambe le squadre, blocco doppioni v3.41); il numero nuovo segue formazione, eventi e statistiche corrette a mano; "Ultima modifica" subito e risincronizzazione automatica tornando al riepilogo. Solo frontend, `Code.gs` invariato |
| 25/10/2026 | Frontend v3.41: numeri di maglia doppi nella stessa squadra bloccati nelle correzioni a mano e nel caricamento distinta (prestampati e numeri OCR già occupati restano vuoti), avviso con l'elenco dei doppioni. Solo frontend |
| 18/10/2026 | `backend/Code.gs` riallineato alla copia live nell'editor (v6.0): aggiunta action `partite` / `handlePartiteList`. Nessuna modifica al comportamento live |
| 18/10/2026 | v3.40 + backend v6.1: copia su Drive delle distinte avversarie caricate da foto/file (`saveDistinta`). HOTFIX di un errore di sintassi introdotto nella v3.39 |
| 18/10/2026 | v3.39: cartellini allo staff da comando vocale (`giallo staff Redaelli`); badge "Comandi vocali non attivi" quando token/URL/spunta mancano. Solo frontend |
| 18/10/2026 | v3.38: comandi vocali riconoscono cognomi detti separati/uniti rispetto alla rosa ("solo hub" = SOLOHUB). Solo frontend |
| 23–26/05/2026 | Versioni 1–9 del backend: OCR Claude, permessi external request, deploy "v3 con OCR ok" (vedi documentazione PDF) |
| 25/05/2026 | Documentazione completa (manuale utente + tecnica) |
| 12/09/2026 | Diagnosi OCR da foto cartacea (nomi inventati) → causa: riduzione immagine lato API |
| 12/09/2026 | Backend v3 (versione 10) su tutti i deployment attivi; `backend/Code.gs` aggiunto al repo |
| 12/09/2026 | Frontend: pre-elaborazione immagine (pagina intera + 4 strisce ad alta risoluzione, contrasto), dedup, costo aggiornato |
| 12/09/2026 | Test end-to-end con distinta sintetica: 20/20 |
| 12/09/2026 | Creati PROGRESS.md e CLAUDE.md |
| 12/09/2026 | v3.2 frontend: rose a 4 colonne (N° · Cognome e nome · Data nascita · ✕/M/✓), riga in sola lettura con modifica esplicita; colonna Ruolo rimossa dalla UI (campo mantenuto nel modello) |
| 12/09/2026 | v3.2: "Carica file" apre l'elenco della cartella Drive "Distinte" (backend `driveList`/`driveOcr`), PDF letti direttamente dal backend; ripiego "Sfoglia dal dispositivo" |
| 13/09/2026 | Backend v4.1 (versione 12): `teamName` dall'intestazione, non dalla riga della gara |
| 13/09/2026 | Backend v4.2 (versione 13): `num` dalla cella "N° del Ruolo", mai il contatore di riga stampato nel margine |
| 13/09/2026 | Frontend v3.3: il nome squadra letto dall'OCR sovrascrive sempre il campo |
| 13/09/2026 | Frontend v3.3: safe-area iOS — l'indicatore Home non copre più "Termina partita" |
| 13/09/2026 | Frontend v3.4: risolto il blocco del cronometro dopo ogni evento; aggiunti conto alla rovescia e minuti di recupero |
| 13/09/2026 | Frontend v3.5: messaggi d'errore OCR leggibili (credito esaurito, rate limit, chiave, rete) |
| 13/09/2026 | Frontend v3.6: dashboard statistiche (stagione + singola partita) e report via email |
| 13/09/2026 | Backend v5: action `sendReport`, scope `script.send_mail` (da autorizzare prima di pubblicare) |
| 09/10/2026 | Frontend v3.35: nuova grafica con i colori e il logo Fiammamonza, stessa identità di presenze e convocazioni ma restando **scura** (blu del club, filo rosso sotto la barra, font Barlow / Barlow Condensed); pulsante principale bianco al posto dell'arancione; bersagli di tocco ≥ 44 px (X/M della rosa, spunta del recupero, modifica/elimina eventi, scelte dei moduli) e etichette sotto gli 11 px portate a 11 px; grigi secondari più chiari; nuovo file `logo.png` (anche icona per la schermata Home). Solo CSS e intestazione: nessun cambio di logica, backend o colori dei grafici. Verificato su iPad simulato (Home, Setup, Partita, Dashboard) |
| 03/10/2026 | Frontend v3.34: silos "Giallo Fiamma" / "Giallo avversarie" (prima "Ammonizioni …"), come il pulsante GIALLO. Solo frontend |
| 03/10/2026 | Frontend v3.33: schermata partita con 4 silos sotto i pulsanti (sostituzioni e ammonizioni, Fiamma / avversarie) e colonna destra solo per goal, espulsioni e rigori parati; costante `OUR_TEAM_NAME`. Solo frontend |
| 03/10/2026 | Backend v5.9: `doPost` tollerante per la scorciatoia del Watch (`voice` con spazi/maiuscole, chiavi ripulite, corpo a modulo) e messaggio diagnostico "Richiesta non riconosciuta. Ricevuto: …" al posto di "Payload mancante". Pubblicato sui 3 deployment; scorciatoia dall'iPhone → evento sull'iPad OK |
| 03/10/2026 | Frontend v3.32 + backend v5.8 (branch `comandi-vocali`): comandi vocali da Apple Watch — action `voice`/`voicePoll`/`voiceAck` con token `VOICE_TOKEN`, foglio "Comandi" come coda, parser con test (29 frasi, matrice di Max: squadra per nome, Fiamma per cognome), iPad in ascolto ogni 4 s nella schermata partita, riquadro di conferma con Annulla, "annulla" dettato, badge di stato, impostazioni token; guida `COMANDI_VOCALI.md`; `BACKEND_MIN_VERSION` = 5.8. Backend v5.8 pubblicato da Max sui 3 deployment (test dall'editor 29/29) |
| 27/09/2026 | Frontend v3.31 + backend v5.7: campo `row` (numero di riga prestampato); con la cella "N° del Ruolo" vuota, su conferma, il numero di maglia è il prestampato (lo scritto a mano vince); `BACKEND_MIN_VERSION` = 5.7. **Backend da pubblicare sui 3 deployment** |
| 27/09/2026 | Frontend v3.30 + backend v5.6: OCR scarta le righe barrate (`excluded`), legge le righe aggiunte a penna (stampatello/corsivo), parsing della risposta tollerante (commenti, virgole finali, troncamento) così il caricamento non si blocca; `BACKEND_MIN_VERSION` = 5.6. **Backend da pubblicare sui 3 deployment** |
| 26/09/2026 | Frontend v3.29: rimosso il referto testuale (`exportMatchPdf`); il PDF del riepilogo partita è il report grafico (Vista totale) con condivisione Mail/WhatsApp. Solo frontend |
| 26/09/2026 | Frontend v3.28: riconoscimento della nostra squadra tollerante alle diverse grafie del nome (parole significative + foglio ATLETE): in trasferta non si prendono più le calciatrici avversarie in minuti, tabelle e analisi. Solo frontend |
| 26/09/2026 | Frontend v3.27: Report grafico a sezioni (stagione o partita; 8 opzioni combinabili) con la grafica della dashboard (html2canvas, caricata al primo uso), condivisione Mail/WhatsApp; Esporta PDF della Dashboard usa lo stesso motore. Solo frontend |
| 26/09/2026 | Frontend v3.26: pulsante "Esporta PDF (Mail / WhatsApp)" in fondo alla Dashboard (vista scelta: KPI, Cosa emerge, classifiche, tabella calciatrici) con condivisione di sistema. Solo frontend |
| 23/09/2026 | Frontend v3.25: riquadro "Cosa emerge" (Analisi gol subiti) espandibile a tutto schermo con testo a 24 px. Solo frontend |
| 23/09/2026 | Frontend v3.24: "Minuti giocati" abbina le calciatrici della distinta al foglio ATLETE anche con nomi scritti diversamente (`sameAthlete`), usa il nome del foglio e somma i minuti. Solo frontend |
| 23/09/2026 | Frontend v3.23 + backend v5.5: grafico Dashboard "Minuti giocati" mostra tutte le tesserate del foglio ATLETE, anche a 0' (action `atlete`, cache `mystatistics_atlete`, `barChartHtml` con `includeZero`); `BACKEND_MIN_VERSION` = 5.5. Da pubblicare sui 3 deployment |
| 21/09/2026 | Frontend v3.20: dashboard "Chi era in campo quando subiamo" mostra un ovale con il nome di ogni calciatrice presente (tolti "Base", nomi barrati, entrate/uscite). Solo frontend |
| 21/09/2026 | Frontend v3.19 + backend v5.4: pulsante "Rigore parato" (squadra, atleta, minuto/tempo) con statistiche in riepilogo, dashboard, Excel e PDF; Sheets scrive il tipo "Rigore parato" nel foglio Eventi. **Backend da pubblicare sui 3 deployment** |
| 21/09/2026 | Frontend v3.18: dashboard, nuova sezione "Analisi gol subiti" (split 1°/2° tempo, fasce da 15', gol ravvicinati, formazione in campo a ogni gol dedotta dai cambi; vista stagione e singola partita). Solo frontend |
| 20/09/2026 | Frontend v3.17: messaggi d'errore OCR più chiari con dettaglio tecnico, visibili 30 s (il ritaglio della pagina per "Scatta foto" è stato scritto e poi rimosso: non dimostrato necessario) |
| 20/09/2026 | Backend v5.3: OCR legge i numeri di maglia scritti a mano nella cella "N° del Ruolo" (prima scartati come cella vuota/contatore di riga); resta ignorato il contatore stampato nel margine. Da pubblicare sui 3 deployment |
| 20/09/2026 | Frontend v3.16: una nuova scansione OCR senza numero non cancella quello già presente; il numero letto è sempre intero o vuoto; `BACKEND_MIN_VERSION` = 5.3 |
| 20/09/2026 | Frontend v3.15: tag ruolo (GK) rimosso da menu atleta, riepilogo e modale "➕ Atleta" (campo `role` mantenuto nel modello e negli export) |
| 20/09/2026 | Frontend v3.14: correggere nome/numero di un'atleta aggiorna formazione ed eventi (`relinkPlayerRefs`); nuova correzione di un'atleta in rosa dalla modale "➕ Atleta" a partita in corso |
| 20/09/2026 | Frontend v3.13: `APP_VERSION`, versione in Home e Impostazioni, pulsante "Verifica versioni" (app online vs in esecuzione + versione del backend) |
| 20/09/2026 | Backend v5.2: `BACKEND_VERSION`, il ping GET restituisce `version` (nessun nuovo scope). Pubblicato come versione 16 sul deployment "Senza titolo", verificato dall'iPad; gli altri 2 deployment ancora da allineare (vedi "Da verificare") |
| 20/09/2026 | Frontend v3.12: Screen Wake Lock (schermo sempre acceso da setup a fine partita) + badge di stato; cronometro ripristinato alla riapertura (`timer.runningSince`) |
| 12/09/2026 | Backend v4 deployato (versione 11) sui 3 deployment attivi; scope `drive.readonly` aggiunto a `appsscript.json`; test end-to-end su PDF Drive: 20/20 |
| 12/09/2026 | Mockup restyling UX pubblicato (5 artboard, 2 direzioni per il match live); palette di stato validata per daltonismo → colore sempre con icona + etichetta |

## Restyling UX — in corso (12/09/2026)
Max ha chiesto "migliorie ovunque nel look & feel". Mockup pubblicato come canvas
Claude ("My Statistics Restyling") con 5 artboard 1180×820 (iPad landscape):
- **Match live**, in DUE direzioni alternative da scegliere:
  - A "Notturno da bordo campo": blu notte #0B1730, rosso Fiamma Monza #E0202F
    come unico accento di comando, tipografia condensata (Barlow Condensed),
    5 pulsanti azione a superficie piena colorata
  - B "Referto di carta": fondo avorio #F4F1EA, struttura da documento federale,
    colore solo come codifica sul bordo inferiore dei pulsanti
- **Home**: card rossa con la prossima gara, 4 KPI di stagione, storico con
  stato di sincronizzazione visibile per partita
- **Setup**: indicatore di passo 1-2-3, "Scatta foto" con precedenza visiva,
  nomi OCR incerti bordati di giallo con etichetta DA VERIFICARE
- **Referto**: tabella statistiche con tabular-nums, marcatrici, cronologia,
  4 export con gerarchia (Sincronizza Sheets come azione primaria)

Palette di stato (gol/ammonizione/espulsione/cambio): verde #2ED573,
giallo #FFD23F, rosso #FF4757, azzurro #4DA3FF. Verificata con il validatore
colore: sotto protanopia verde e giallo hanno ΔE 7.1 (sotto la soglia 8), quindi
**ogni colore deve sempre viaggiare con icona + etichetta testuale** — mai colore
da solo. Nei mockup è già così.

Nessuna modifica al codice finché Max non scegle la direzione.

## Roadmap / backlog
- [ ] (v3.55, pubblicata il 13/12/2026) Provare dall'iPad il cartellino al Mister avversario
- [ ] (v6.8 pubblicata il 12/12/2026) Controllare dall'iPad che una foto arrivi in "Distinte definitive"
- [ ] v3.54 su iPad: fotografare una distinta con "Scatta foto", poi 📋 Distinte → Stampa (anche dall'app sulla schermata Home) e Condividi
- [ ] **v3.52 + backend v6.6**: backend pubblicato (02/12/2026); app online (02/12/2026); manca la prova su iPad (Wi-Fi spento, 2-3 comandi dal Watch, oltre 2 minuti, riaccendere e recuperare)
- [x] **Comandi vocali, fase 1** (parser + foglio "Comandi" + endpoint) e **fase 2** (ascolto e conferma sull'iPad) — v3.32 + backend v5.8, provati con il backend simulato
- [ ] **Comandi vocali, fase 3**: pubblicare il backend v5.8, creare `VOICE_TOKEN`, scorciatoia sul Watch Ultra (Tasto Azione) e prova in allenamento con la checklist di `COMANDI_VOCALI.md`; poi unire `comandi-vocali` in `main`
- [ ] **Comandi vocali, fase 4**: rivedere le righe `errore` del foglio "Comandi" dopo le prime partite e aggiungere sinonimi / trascrizioni frequenti a `VOICE_WORDS`
- [ ] **Analisi gol subiti (v3.18)**: verificare sull'iPad con le partite vere man mano che si accumulano; valutare il confronto con i gol segnati (es. gol subiti subito dopo aver segnato)
- [ ] **Restyling UX**: scelta direzione A o B da parte di Max, poi implementazione in `index.html` (solo CSS + markup, nessuna modifica alla logica)
- [ ] Dalla documentazione (2.10): statistiche stagionali aggregate, check-list pre-partita, confronto formazioni, sharing veloce PDF via WhatsApp/email dal Summary, multi-stagione, modalità coach
- [ ] Valutare: selezione automatica del ritaglio colonne anche per foto orizzontali; anteprima delle strisce prima dell'invio

## Da verificare
- [ ] **Sull'iPad (v3.42)**: aprire una partita conclusa → ✏️ modifica → ➕ Atleta: titolo "Correggi numero di maglia", scegliere un'atleta, cambiare il numero, "Torna al riepilogo" → sincronizzazione automatica e controllo su Sheets (foglio Statistiche ed Eventi con il numero nuovo, nessuna riga doppia)
- [x] Backend v5.8 (03/10/2026, mattina, da Max): Script Property `VOICE_TOKEN` creata; `Code.gs` v5.8 incollato e salvato; `testParserComandi()` → 29/29 OK; `testComandoVocale()` → "✅ Giallo Fiamma GARGARO", foglio "Comandi" creato (pending 1, la riga di prova scade da sola); nuova versione pubblicata su TUTTI e 3 i deployment (dichiarato da Max)
- [x] Frontend v3.32 su `main` e online su GitHub Pages (03/10/2026, verificato leggendo `APP_VERSION` dal sito live)
- [x] Comandi vocali, prova senza Watch sull'iPad (03/10/2026, Max, partita di prova): frase scritta a mano nel foglio "Comandi" (`goal fiamma bignotti`) → goal "3 BIGNOTTI CHIARA" registrato, riga `applicato`, badge "Watch in ascolto"; Annulla dal riquadro → evento tolto, riga `annullato`; cognome inesistente → riquadro rosso, nessun evento, riga `errore`. Manca: scorciatoia sul Watch e prova in allenamento
- [ ] **A carico di Max (comandi vocali, v5.8)**: Verifica versioni → "Backend: v5.8"; token + "Ricevi i comandi" nelle Impostazioni dell'iPad → "Prova token" ✅; scorciatoia "Statistiche" sul Watch; checklist di `COMANDI_VOCALI.md` (frasi scritte a mano nel foglio prima, Watch poi)
- [x] Backend v5.7 pubblicato e **provato da Max sull'iPad** (27/09/2026 sera) con la distinta Desenzano: numeri prestampati e riga barrata OK. Nota: il primo tentativo girava ancora con l'app in cache (numeri e barrata ignorati); dopo aver ricaricato la nuova versione tutto funziona. Dopo ogni push, chiudere e riaprire l'app e controllare Verifica versioni prima di provare. Prova prevista: backend v5.7 su TUTTI e 3 i deployment; poi con app v3.31, rosa Ospiti svuotata, ricaricare la distinta Desenzano: alla domanda sui numeri prestampati rispondere Sì → 18 atlete, numeri 1–11, 13, 14, 16, 17, 19 dai prestampati, 18 (Schivalocchi) e 15 (Pasini) scritti a mano, FRACCARO scartata
- [x] (superato dalla v5.7, provata) pubblicare il backend v5.6 (incollare `backend/Code.gs`, salvare, nuova versione su TUTTI e 3 i deployment); poi Verifica versioni → "Backend: v5.6" e ricaricare la distinta Desenzano del 27/09/2026: FRACCARO CAMILLA deve comparire solo in "🚫 barrate scartate", CAREDDU GIULIA deve essere in rosa
- [ ] Sull'iPad (app v3.27): Home → 📄 Report → Tutta la stagione / una partita → sezioni → "📤 Condividi" via Mail e via WhatsApp; controllare impaginazione, tempi di generazione e peso del PDF con tutte le partite vere; provare anche "📤 Esporta PDF" in fondo alla Dashboard
- [ ] **A carico di Max**: pubblicare il backend v5.5 (fatto il 23/09/2026: codice incollato nell'editor, `testAtlete()` legge 22 nomi corretti; manca: nuova versione su TUTTI e 3 i deployment); sull'iPad Verifica versioni → "Backend: v5.5" e in Dashboard (con app v3.24) → Minuti giocati devono comparire anche le tesserate a 0'
- [ ] **A carico di Max**: pubblicare il backend v5.4 (incollare `backend/Code.gs` nell'editor, salvare, nuova versione su TUTTI e 3 i deployment); poi Impostazioni → Verifica versioni → "Backend: v5.4" e, dopo una partita con un rigore parato, Sincronizza su Sheets e controllare la riga "Rigore parato" nel foglio Eventi
- [x] Backend v5.3 pubblicato (20/09/2026) come nuovo deployment "v5.3 - OCR numeri di maglia a mano"; sull'iPad Impostazioni → Verifica versioni → "App v3.17 · Backend v5.3" e i numeri di maglia arrivano da Scatta foto e da Libreria foto
- [x] Prova OCR reale (20/09/2026, sera, iPad con app **v3.13** e backend v5.3 su "Senza titolo"): i numeri di maglia scritti a mano arrivano correttamente sia da **"Scatta foto"** sia da **"Libreria foto"**. Prima della v5.3 la stessa distinta arrivava con 18 nomi e date corrette ma tutti i numeri vuoti (10062 token, ~$0,04)
- [ ] "📷 Scatta foto" ora funziona con app v3.13, senza alcun ritaglio della pagina: l'errore della mattina non è stato riprodotto e la sua causa resta non confermata (il ritaglio scritto per la v3.17 è stato scartato, vedi sezione v3.17). Se ricapita, copiare il messaggio esatto (dalla v3.17 resta 30 s a video)
- [x] Backend v5.2 pubblicato come **versione 16** (20/09/2026 13:16). Prima di incollare, la copia dell'editor è stata confrontata con `backend/Code.gs` v5.1: codice identico (416 righe senza commenti), differenze solo nei commenti
- [x] iPad (20/09/2026): Impostazioni → Verifica versioni → "✅ App: v3.13 (ultima pubblicata)" e "✅ Backend: v5.2" per l'URL salvato sull'iPad
- [x] I due deployment "v5 (13/09/2026)…" portati da Max alla versione 17 (v5.3) la sera del 20/09/2026 (dichiarato da Max, non verificato da qui: per controllare, aprire l'URL di ciascun deployment nel browser e leggere `"version":"5.3"`). Ora i 3 deployment attivi dovrebbero rispondere v5.3
- [ ] **A carico di Max, sull'iPad (prima della partita)**: Impostazioni → Schermo e luminosità → **Blocco automatico = Mai** (rete di sicurezza se il Wake Lock non è supportato) e disattivare **Blocco/Sblocco cover** (nome esatto da confermare sul dispositivo): senza, chiudere la Smart Folio spegne lo schermo comunque. Ricordarsi di ripristinare a fine uso.
- [ ] Prova sul campo v3.12: aprire una partita, controllare che il badge in match-screen dica "🔆 Schermo sempre acceso" (se dice "⚠️ Schermo non protetto" la versione di iPadOS non supporta il Wake Lock nelle web app da Home Screen — credo serva iPadOS 18.4+, da confermare); avviare il cronometro, bloccare l'iPad 1-2 min, sbloccare e verificare che il tempo sia corretto
- [x] Backend v4 nell'editor, salvato (12/09/2026 22:10)
- [x] `testDriveDistinte()` eseguita e accesso a Drive autorizzato (22:13)
- [x] Versione 11 pubblicata sui 3 deployment attivi (22:16)
- [x] Test end-to-end `driveList` + `driveOcr` su PDF reale: 20/20 (22:20)
- [x] Frontend v3.2 pushato e online (rose a 4 colonne + pulsante Drive)
- [x] Backend v4.1 (versione 12) e v4.2 (versione 13) sui 3 deployment, testate
- [x] Frontend v3.6 pushato e online (dashboard statistiche + report, verificato via fetch sul sito live 13/09/2026 mattina)
- [x] `testInvioEmail()` eseguita: errore "Specified permissions are not sufficient... userinfo.email" — causa: `Session.getEffectiveUser()` richiede uno scope non dichiarato in `appsscript.json`. Fix v5.1: la funzione ora invia a un indirizzo fisso (`massimo.vassalli643@gmail.com`) invece di leggere l'utente effettivo — non serve più quello scope (13/09/2026 07:42)
- [x] `testInvioEmail()` rieseguita dopo il fix: email inviata correttamente, nessuna nuova autorizzazione richiesta (il permesso `script.send_mail` era già concesso) — quota residua 99/giorno (13/09/2026 07:42)
- [x] Backend v5.1 (versione 14) pubblicato su tutti e 3 i deployment attivi (13/09/2026 07:43-07:47)
- [ ] **A carico di Max**: ricaricare il credito API su console.anthropic.com → Settings → Billing (l'OCR è fermo finché non lo fai)
- [ ] Test reale: dalla Dashboard aprire Report per una partita, scegliere PDF o Excel, inviare a se stessi via email e verificare l'allegato ricevuto
- [ ] Prova sul campo: far girare il cronometro, registrare un goal, verificare che il tempo non si fermi; inserire 3' di recupero e controllare il conto alla rovescia
- [ ] Test reale sull'iPad con la distinta cartacea: confrontare i nomi con la distinta
- [ ] Se un nome esce con `?`: è voluto (carattere ambiguo) — correggere inline, non è un errore dell'app
