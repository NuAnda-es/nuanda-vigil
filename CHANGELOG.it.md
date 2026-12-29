# Novità di NuAnda Vigil

## 0.20.0

- I file che VirusTotal non conosce si possono inviare per una nuova scansione (con chiave Premium; senza chiave Vigil prepara il file e apre la pagina di caricamento).
- Nuovo controllo delle cifrature superate del server.
- I file di prima si salvano sul computer.
- Meno falsi allarmi.

## 0.19.0

- Blocco con PIN: Vigil si blocca da solo dopo il tempo che scegli tu.
- Centro notifiche con l’esito di ogni avviso. Decidi tu da quale gravità riceverli, anche nei tuoi strumenti tramite un webhook firmato.
- Lavori con un cliente per volta, senza mescolare i suoi dati con quelli degli altri.
- Preferiti, etichette e pagina iniziale su misura.
- Finestre di manutenzione, settimanali o una volta sola.
- I controlli interrotti riprendono da dove erano, anche nei siti molto grandi. Inoltre puoi salvare una copia cifrata delle configurazioni e ripristinarla.

## 0.18.0

- Accanto a ogni avviso c’è la soluzione: il collegamento ufficiale e, dove è possibile, l’aggiornamento con un clic. Funziona con plugin e temi di WordPress e con librerie JavaScript come jQuery.
- Legge nei registri del server il traffico, gli errori e i picchi di richieste.
- Rapporti DMARC della posta: li legge e li riassume.
- Prova delle copie di sicurezza: Vigil le riapre e le rilegge per intero.
- Problemi assegnati a ogni tecnico, con il loro stato.
- Rapporti per tema in PDF, Excel, CSV, JSON e HTML, con i tuoi colori.

## 0.17.0

- Motori di ricerca: rileva spam in altre lingue, modifiche a robots.txt e alla sitemap e pagine nascoste a Google.
- API del sito: avvisa se lascia alla vista di chiunque dati personali, password cifrate o messaggi di errore.
- Server: controlla le regole del firewall, lo spazio, la memoria e il carico.
- Database: ora anche SQLite, stored procedure, tabelle danneggiate e variazioni improvvise di utenti o contenuti.
- La copia di sicurezza prosegue anche se l’antivirus elimina un file infetto, e ti dice quale manca.

## 0.16.0

- Demo di 72 ore per un sito, con due scansioni. Niente carta e nessun rinnovo.
- Provato nel nostro laboratorio con installazioni vere di Joomla 3, 4, 5 e 6: sui siti puliti non ha segnalato nessun file per errore.
- Riconosce i file di un aggiornamento ufficiale di Joomla e li raggruppa, così li approvi tutti insieme.
- Più controlli nel database di Joomla: super utenti nascosti, permessi e gruppi.
- Trova le copie dimenticate del file di configurazione con la password dentro.
- Colori nuovi: tema scuro in nero e arancione e tema chiaro rinnovato, scelti perché testi e grafici si leggano bene.

## 0.15.0

- Colori nuovi per il tema chiaro e il tema scuro, scelti perché testi e grafici si leggano bene.
- Corretta la riga di stato di «Oggi» quando la finestra è stretta.

## 0.14.0

- Rapporto mensile via email: ogni cliente riceve nella sua lingua un PDF con il tuo logo, grafici, problemi risolti e attacchi del mese precedente. È spento in partenza e parte dalla tua casella mentre Vigil è aperto. Se c’è un problema urgente, aspetta il tuo sì.
- «Oggi»: tutte le cose da fare sui tuoi siti, in un solo elenco e a partire dalla più urgente.
- Guida per un sito attaccato, in 10 passi, con un rapporto dell’attacco in PDF alla fine.
- Email facoltativa del mattino con le cose da fare.

## 0.13.0

- Nuovo aspetto: menu in alto, elenco dei siti a sinistra e grafici con il voto, i problemi e gli attacchi.
- Tema chiaro o scuro, con un solo pulsante.
- Tabelle ordinabili, con il dettaglio sotto o di fianco.
- Collegamento facoltativo con un assistente IA esterno (MCP), spento in partenza: scegli i siti e i permessi, e vedi le ultime 100 richieste.

## 0.12.1

- Trova password e chiavi dimenticate nel codice, oltre a errori di sicurezza, con il file e la riga.
- Aggiorna plugin e temi gratuiti di WordPress: vedi che cosa cambia, approvi e puoi tornare indietro.
- Legge le pagine con un browser vero e controlla ogni giorno che le aree riservate non si vedano senza accesso.
- Strumenti per le verifiche: progetti, prove raccolte, passi per riprodurre ogni problema, confronto delle risposte, token JWT e invio cifrato.
- Controlli scritti da te, anche in YAML e in sola lettura.
- Cerca sottodomini e spazi cloud aperti, e consulta la reputazione di un file.
- Controlla una cartella prima di pubblicarla, anche da CI/CD, e offre un'API locale.
- Nuovo menu Impostazioni: quali avvisi ricevere, ore di silenzio e frequenza dei controlli.
- Più veloce con tanti siti e meno falsi allarmi su WordPress e Joomla.
- Controlla le pagine come le vede un visitatore: cerca codice o spam nascosti e mostra i servizi di altri siti che caricano.
- Salva il punteggio di ogni sito per vedere come cambia nel tempo, cerca nei risultati ed esporta il registro in CSV.
- Il report in PDF può avere il tuo logo.
- Con l'accesso SFTP può controllare il server dall'interno, in sola lettura: sistema, aggiornamenti, porte, container Docker e configurazione di SSH, nginx, Apache e PHP. È spento per impostazione predefinita.
- Avvisa se sul server compaiono nuovi utenti, chiavi SSH, attività pianificate o programmi ad avvio automatico.
- Controlla fino a tre siti insieme.
- All'apertura Vigil chiede il codice di attivazione.
- Puoi ripristinare il file originale di Joomla o WordPress: il programma chiede conferma, salva una copia e l'operazione si può annullare.
- Controlla anche i sottodomini e la firma del dominio (DNSSEC).
- Chiudendo la finestra, il programma si chiude. Da chiuso non controlla i siti e non avvisa.
