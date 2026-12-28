# NuAnda Vigil

**Sicurezza web per professionisti.** NuAnda Vigil è un vulnerability scanner per siti web destinato ai professionisti. Serve a difendere un sito, ma per trovarne i punti deboli deve fare anche ciò che farebbe un attaccante: cercarli e metterli alla prova.

[Pagina del programma: demo di 72 ore e licenze per professionisti](https://nuanda2.com/it/software/nuanda-vigil) · In spagnolo: [README.md](README.md) · In catalano: [README.ca.md](README.ca.md)

> In questo repository c'è la documentazione di NuAnda Vigil: cosa fa, domande frequenti e segnalazioni di errori. Qui non si scarica il programma.

![NuAnda Vigil](https://nuanda2.com/img/nuanda-vigil-16-it.webp)

## Che cos'è un vulnerability scanner per siti web

Un **vulnerability scanner per siti web**, o scanner di vulnerabilità, cerca in un sito le falle che qualcuno potrebbe sfruttare: un plugin non aggiornato, un backup scaricabile da chiunque, una password debole, una configurazione sbagliata. La maggior parte degli attacchi è automatica: non cerca un'azienda precisa, cerca un sito con una falla già nota.

NuAnda Vigil fa questo controllo su tutti i tuoi siti e lo ripete. Lavora dal tuo computer, si collega in SFTP o FTP, non cambia niente senza il tuo permesso e raccoglie i risultati in un'unica finestra.

![Elenco dei siti in NuAnda Vigil con lo stato di file, vulnerabilità, attacchi e scadenze](https://nuanda2.com/img/nuanda-vigil-sitios-16-it.webp)

Ogni sito ha un colore: rosso per un problema grave, arancione per qualcosa da correggere, verde se non è stato trovato nulla. Se manca un collegamento, il programma te lo dice.

## Vulnerabilità in ordine di gravità

Il programma riconosce WordPress, Joomla, Drupal, PrestaShop, Magento, TYPO3, Moodle e altri CMS. Legge le versioni installate e le confronta con cataloghi pubblici come OSV, NVD e WPVulnerability.

![Vulnerability scanner per siti web NuAnda Vigil: problemi di un sito con gravità, posizione e correzione](https://nuanda2.com/img/nuanda-vigil-vulnerabilidades-16-it.webp)

Per ogni problema vedi la gravità, dove si trova, se è verificato o solo possibile e come si corregge. Dopo la correzione lo ricontrolli con un clic. Se invece per quel sito è normale, lo metti da parte e non disturba più.

## Vulnerability assessment e penetration test: dove si colloca Vigil

Il vulnerability assessment individua e classifica i punti deboli. Il penetration test prova a sfruttarli, entro limiti concordati, per capire fin dove arriverebbe un attaccante.

NuAnda Vigil serve soprattutto al primo: automatizza la ricerca e la ripete nel tempo. Le sue prove attive verificano se alcune falle esistono davvero, ma non sostituiscono un penetration test condotto da una persona, che collega indizi diversi e ragiona sulla logica del sito.

## File controllati e codice nascosto

Al primo controllo NuAnda Vigil salva un'impronta di ogni file. Da quel momento avvisa quando un file viene aggiunto, modificato o cancellato. Se sei tu a lavorare sul sito, premi «Sto lavorando io» e le modifiche vengono annotate senza allarmi.

- **Confronto con l'originale**: vedi quali righe sono diverse dal file ufficiale di WordPress, Joomla, Drupal o PrestaShop. Non vale per le estensioni a pagamento.
- **Ripristino**: puoi recuperare un file ufficiale di Joomla o WordPress. Il programma chiede conferma, salva una copia e l'operazione si può annullare.
- **Codice nascosto**: segue i dati inseriti dal visitatore dentro il codice PHP, per scoprire da dove potrebbero passare.
- **Database**: controlla gli amministratori, il codice nascosto nei contenuti e i permessi dell'utente.

Nessun motore trova tutto. Se un sito è già stato violato, i risultati aiutano a ripulirlo, ma non sostituiscono il controllo di una persona.

## Gli attacchi ricevuti, letti dai log

Se il provider permette di leggere i log, il programma raggruppa i tentativi: raffiche di password, SQL injection, ricerca di file nascosti, visite a programmi noti per le loro falle.

![Attacchi ricevuti da un sito web, raggruppati per punto di ingresso, in NuAnda Vigil](https://nuanda2.com/img/nuanda-vigil-ataques-16-it.webp)

Per ogni punto sai se è debole e che cosa conviene fare. Sui server che usano .htaccess puoi attivare un blocco degli indirizzi che insistono e toglierlo quando vuoi.

## Prove attive, solo con autorizzazione dimostrata

Un controllo passivo dice che una porta sembra aperta. Una prova attiva lo verifica: invia al sito richieste simili a quelle di un attacco e osserva la risposta. NuAnda Vigil prova cinque tipi di falla: SQL injection, XSS riflesso, accesso ai file del server, SSRF e open redirect.

1. **Aggiungi un record DNS** al dominio per dimostrare che è tuo. Vale 180 giorni.
2. **Confermi** di avere l'autorizzazione.
3. **Il programma invia solo richieste di lettura**, con pause, e si ferma se il sito si difende o rallenta.

Le prove non inviano moduli e non toccano carrelli o pagine di amministrazione. Nessun controllo automatico è però a rischio zero: prima fai un backup.

In Italia l'accesso abusivo a un sistema informatico è punito dall'articolo 615-ter del codice penale, e le buone intenzioni non bastano. Prima di lavorare sul sito di un cliente fatti firmare un'autorizzazione con i domini, il tipo di prove, le date e il nome di chi autorizza.

## Che cosa serve per controllare un sito

- **Il computer acceso e NuAnda Vigil aperto.** Il programma lavora sul tuo computer, non su un nostro server: se chiudi la finestra, non controlla i siti e non avvisa finché non lo riapri.
- **Un accesso SFTP o FTP** per controllare i file. Senza, funziona solo il controllo dall'esterno.
- **I log del server**, se vuoi vedere gli attacchi. Non tutti i provider li mettono a disposizione.

Le password sono salvate cifrate sul tuo computer. File, risultati e nomi dei tuoi domini non vengono inviati a NuAnda: il server delle licenze riceve solo il numero di domini in uso. Nella demo riceve anche la tua email, il dominio che provi e alcune impronte del computer, della scheda madre e del disco, per mandarti il codice e consentire una sola prova. Alcuni controlli consultano servizi pubblici di DNS e di reputazione, che ricevono il nome del dominio; delle password viene inviato solo un frammento dell'impronta. NuAnda Vigil non contiene intelligenza artificiale. Se vuoi, puoi collegare un assistente IA esterno: legge i risultati dei siti che scegli, ma non riceve password, contenuto dei file né indirizzi dei visitatori, e non può cambiare niente sui tuoi siti.

## Quando conviene affidarsi a noi

Se in azienda nessuno sa leggere i risultati, il programma non è la scelta giusta. Puoi chiederci un'analisi della sicurezza del sito web, con report e correzione delle falle, oppure il servizio di sicurezza informatica per aziende.

Se invece usi già NuAnda Nexus, puoi importare i tuoi siti in NuAnda Vigil senza riscriverli. Gli attacchi cambiano e il programma con loro: gli aggiornamenti sono compresi nella licenza.

Se cerchi solo le misure di base per il tuo sito, comincia da come proteggere un sito web.

## Cosa fa

- **Vulnerabilità note.** Confronta le versioni di CMS, estensioni, librerie e PHP con cataloghi pubblici aggiornati ogni giorno.
- **File sotto controllo.** Segnala i file aggiunti, modificati o cancellati e li confronta con gli originali di WordPress, Joomla, Drupal e PrestaShop.
- **Codice pericoloso.** Cerca backdoor e codice nascosto nei file PHP, anche quando è scritto apposta per non farsi notare.
- **Controllo dall'esterno.** File esposti, porte, cookie, header, certificato, sottodomini, DNS e configurazione della posta.
- **Attacchi ricevuti.** Legge i log del server e mostra che cosa tentano, da dove passano e da quali indirizzi arrivano.
- **Backup e report.** Salva copie dei file e del database e prepara un report in PDF per ogni sito o cliente.

## Per chi è

Per web agency, sistemisti e consulenti di sicurezza che seguono più siti e ne rispondono. Bisogna saper leggere i risultati e lavorare sempre con un'autorizzazione: non è un programma per provare per curiosità.

## Sistemi

Windows, macOS

## Installazione

**Windows.** L'installatore non ha un certificato di firma del codice: se Windows SmartScreen lo ferma, premi «Ulteriori informazioni» › «Esegui comunque».

**Mac.** L'installatore non ha un certificato Apple: se macOS lo blocca la prima volta, vai in Impostazioni di Sistema › Privacy e sicurezza e premi «Apri comunque».

## Domande frequenti

**Perché devo fare una richiesta per comprarlo?**  
Perché non si limita a difendere: per trovare le falle agisce anche come un attaccante. È pensato per i professionisti, e valutiamo le richieste una per una.

**Esiste una versione gratuita o di prova?**  
Sì, una demo di 72 ore per un solo sito, con due scansioni. Non chiediamo carte e non si rinnova. È un controllo parziale: per vedere tutti i problemi, le correzioni e i report serve una licenza.

**Posso analizzare il sito di un'altra azienda?**  
Solo se il titolare ti ha autorizzato per iscritto. Farlo senza permesso può essere reato.

**Sostituisce un penetration test?**  
No. Automatizza la ricerca delle falle note e verifica alcuni tipi di vulnerabilità. Un penetration test richiede il lavoro di una persona.

**Trova tutte le vulnerabilità?**  
No, e nessun programma ci riesce. Trova falle note, configurazioni insicure e codice sospetto. Un risultato pulito riduce il rischio, ma non lo elimina.

**Funziona con WordPress e Joomla?**  
Sì, sono i due CMS che controlla più a fondo. Riconosce anche Drupal, PrestaShop, Magento, TYPO3, Moodle e altri, e controlla i siti realizzati su misura.

**Controlla i siti 24 ore su 24?**  
Solo quando il computer è acceso e il programma è aperto. I periodi senza controlli risultano come non verificati.

**Modifica i file del sito?**  
Solo se lo decidi tu: quando attivi il blocco degli attacchi, quando installi il ponte per leggere il database, quando ripristini un file originale o quando approvi l'aggiornamento di un plugin o di un tema. In tutti i casi puoi tornare indietro.

**Che cosa succede quando scade la licenza?**  
Si fermano le nuove analisi. I risultati, lo storico e i report che hai già restano disponibili.

**Posso cambiare piano o computer?**  
Sì. Se passi a un piano superiore paghi solo la differenza in proporzione, e puoi liberare un computer per usare la licenza su un altro.

**Che cosa faccio se Windows o Mac mostrano un avviso durante l'installazione?**  
Gli installatori non hanno un certificato di Microsoft o di Apple. Su Windows premi «Ulteriori informazioni» e poi «Esegui comunque». Su Mac vai in Impostazioni di Sistema › Privacy e sicurezza e premi «Apri comunque».

**In quali lingue è disponibile?**  
In italiano, spagnolo, catalano e inglese.

## Novità

**Versione attuale: 0.18.0.** Tutte le versioni: [CHANGELOG.it.md](CHANGELOG.it.md).

### 0.18.0

- Accanto a ogni avviso c’è la soluzione: il collegamento ufficiale e, dove è possibile, l’aggiornamento con un clic. Funziona con plugin e temi di WordPress e con librerie JavaScript come jQuery.
- Legge nei registri del server il traffico, gli errori e i picchi di richieste.
- Rapporti DMARC della posta: li legge e li riassume.
- Prova delle copie di sicurezza: Vigil le riapre e le rilegge per intero.
- Problemi assegnati a ogni tecnico, con il loro stato.
- Rapporti per tema in PDF, Excel, CSV, JSON e HTML, con i tuoi colori.

### 0.17.0

- Motori di ricerca: rileva spam in altre lingue, modifiche a robots.txt e alla sitemap e pagine nascoste a Google.
- API del sito: avvisa se lascia alla vista di chiunque dati personali, password cifrate o messaggi di errore.
- Server: controlla le regole del firewall, lo spazio, la memoria e il carico.
- Database: ora anche SQLite, stored procedure, tabelle danneggiate e variazioni improvvise di utenti o contenuti.
- La copia di sicurezza prosegue anche se l’antivirus elimina un file infetto, e ti dice quale manca.

### 0.16.0

- Demo di 72 ore per un sito, con due scansioni. Niente carta e nessun rinnovo.
- Provato nel nostro laboratorio con installazioni vere di Joomla 3, 4, 5 e 6: sui siti puliti non ha segnalato nessun file per errore.
- Riconosce i file di un aggiornamento ufficiale di Joomla e li raggruppa, così li approvi tutti insieme.
- Più controlli nel database di Joomla: super utenti nascosti, permessi e gruppi.
- Trova le copie dimenticate del file di configurazione con la password dentro.
- Colori nuovi: tema scuro in nero e arancione e tema chiaro rinnovato, scelti perché testi e grafici si leggano bene.

## Hai trovato un errore o vuoi una funzione?

Apri una segnalazione in [Issues](../../issues) indicando versione del programma, sistema e cosa è successo. Non inserire password né dati di accesso. Usalo solo sui tuoi siti o con l’autorizzazione scritta del titolare. Non pubblicare nelle Issues domini, indirizzi IP né risultati di un’analisi.

---

© NuAnda SEO Consulting S.L. · [nuanda2.com/it/](https://nuanda2.com/it/)
