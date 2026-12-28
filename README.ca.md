# NuAnda Vigil

**Seguretat web per a professionals.** NuAnda Vigil defensa els webs que portes i, per trobar-ne els punts febles, també actua com un atacant. És un escàner de vulnerabilitats web pensat per a qui es dedica a la seguretat o manté els webs dels seus clients.

[Pàgina del programa: demo de 72 hores i llicències per a professionals](https://nuanda2.com/programari/nuanda-vigil) · En castellà: [README.md](README.md) · En italià: [README.it.md](README.it.md)

> En aquest repositori hi ha la documentació de NuAnda Vigil: què fa, preguntes freqüents i avisos d'errors. Aquí no es descarrega el programa.

![NuAnda Vigil](https://nuanda2.com/img/nuanda-vigil-16-ca.webp)

## Què fa un escàner de vulnerabilitats web

Un **escàner de vulnerabilitats web** busca en un web els errors que algú podria aprofitar: una extensió sense actualitzar, una còpia de seguretat que qualsevol pot baixar, una contrasenya fluixa. Els atacs automàtics no trien l'empresa. Trien l'error, i proven sort en milers de webs alhora.

NuAnda Vigil fa aquesta feina en tots els webs que portes i la repeteix. S'hi connecta des del teu ordinador per SFTP o FTP, només per llegir els fitxers, i ho reuneix tot en una finestra.

![Llista de webs a NuAnda Vigil amb l'estat dels fitxers, les vulnerabilitats, els atacs i els venciments](https://nuanda2.com/img/nuanda-vigil-sitios-16-ca.webp)

Cada web té un color. El vermell avisa d'un problema greu, el taronja d'un problema per resoldre i el verd vol dir que no s'ha trobat res. Si falta connectar alguna cosa, també ho veus.

## Primer, el que és més greu

El programa reconeix WordPress, Joomla, Drupal, PrestaShop, Magento, TYPO3, Moodle i altres gestors. Llegeix les versions que hi ha instal·lades i les busca en catàlegs públics com ara OSV, NVD i WPVulnerability.

![Escàner de vulnerabilitats web NuAnda Vigil: problemes d'un web amb la gravetat, el lloc on són i com es resolen](https://nuanda2.com/img/nuanda-vigil-vulnerabilidades-16-ca.webp)

De cada problema saps la gravetat, on és, si està verificat o només és possible, i com es resol. Quan l'has arreglat, el tornes a comprovar amb un clic. I si una cosa és normal en aquell web, l'apartes i no et torna a molestar.

## Saber qui ha tocat un fitxer, i què hi ha canviat

El primer dia, NuAnda Vigil desa una empremta de cada fitxer. A partir d'aquí t'avisa del que s'hi afegeix, es modifica o s'esborra. Quan ets tu qui hi treballa, prems «Hi estic treballant» i els canvis queden apuntats sense alarmes.

- **Comparació amb l'original.** Veus quines línies són diferents de les del fitxer oficial de WordPress, Joomla, Drupal o PrestaShop. Amb les extensions de pagament no es pot fer.
- **Restauració.** Pots recuperar un fitxer oficial de Joomla o WordPress. Et demana confirmació, en desa una còpia i ho pots desfer.
- **Codi amagat.** Segueix les dades que escriu el visitant dins del codi PHP, per descobrir per on podrien entrar.
- **Base de dades.** Revisa els administradors, el codi amagat als continguts i els permisos de l'usuari.

Cap motor ho troba tot. Si un web ja ha estat atacat, els resultats ajuden a netejar-lo, però no substitueixen la revisió d'una persona.

## Què proven els atacants al teu web

Si el proveïdor deixa llegir els registres, el programa agrupa els intents: ràfegues de contrasenyes, injecció SQL, cerca de fitxers ocults o visites a programes coneguts pels seus errors.

![Atacs rebuts en un web, agrupats per punt d'entrada, a NuAnda Vigil](https://nuanda2.com/img/nuanda-vigil-ataques-16-ca.webp)

De cada punt saps si és feble i què convé fer-hi. Als servidors que fan servir .htaccess pots activar un bloqueig de les adreces que insisteixen, i treure'l quan vulguis.

## Proves actives, només amb permís demostrat

Una revisió passiva diu que una porta sembla oberta. Una prova activa ho comprova: envia al web peticions semblants a les d'un atac i en mira la resposta. NuAnda Vigil prova cinc tipus d'error: injecció SQL, XSS reflectit, accés a fitxers del servidor, SSRF i redireccions obertes.

1. **Afegeixes un registre DNS** al domini per demostrar que és teu. Val per a 180 dies.
2. **Confirmes** que tens autorització.
3. **El programa envia només peticions de lectura**, amb pauses, i s'atura si el web es defensa o va lent.

Les proves no envien formularis ni toquen cistelles o pàgines d'administració. Tot i això, cap control automàtic té risc zero: fes abans una còpia.

## L'autorització, sempre per escrit

Si portes el web d'un client, demana-li el permís per escrit abans de començar. N'hi ha prou amb un document que digui quins dominis es revisen, quines proves s'hi fan, en quines dates i qui ho autoritza. El Codi penal castiga l'accés sense permís a un sistema aliè (article 197 bis), i la bona intenció no substitueix l'autorització.

Avisa també el proveïdor d'allotjament si les seves condicions ho demanen: una prova activa pot fer saltar les seves proteccions.

## Què necessita per vigilar un web

- **L'ordinador engegat i NuAnda Vigil obert.** Treballa al teu equip, no en un servidor nostre. Si tanques la finestra, no revisa ni avisa fins que el tornes a obrir.
- **Un accés SFTP o FTP** per revisar els fitxers. Sense aquest accés només funciona la revisió des de fora.
- **Els registres del servidor**, si vols veure els atacs. No tots els proveïdors els donen.

Les contrasenyes es desen xifrades al teu ordinador. Els fitxers, els resultats i els noms dels teus dominis no s'envien a NuAnda: el servidor de llicències només rep quants dominis fas servir. A la demo també rep el teu correu, el domini que proves i empremtes de l'ordinador, de la placa base i del disc, per enviar-te el codi i permetre una sola prova. Algunes comprovacions consulten serveis públics de DNS i de reputació, que reben el nom del domini; de les contrasenyes només se n'envia un fragment de l'empremta. NuAnda Vigil no incorpora intel·ligència artificial. Si vols, pots connectar-hi un assistent d’IA extern: llegeix els resultats dels llocs que triïs, però no rep contrasenyes, contingut de fitxers ni adreces de visitants, i no pot canviar res als teus webs.

## Si prefereixes que ho fem nosaltres

Si a l'empresa no hi ha ningú que pugui interpretar els resultats, el programa no és la millor opció. Pots demanar-nos una auditoria de seguretat web, amb informe i correcció dels errors, o el servei de ciberseguretat per a empreses.

I si ja treballes amb NuAnda Nexus, pots importar els teus webs a NuAnda Vigil sense tornar-los a escriure. Els atacs canvien i el programa també: les actualitzacions estan incloses en la llicència.

Si només busques les mesures bàsiques per al teu web, comença per com protegir una pàgina web.

## Què fa

- **Vulnerabilitats conegudes.** Compara les versions del gestor, les extensions, les biblioteques i PHP amb catàlegs públics que s'actualitzen cada dia.
- **Fitxers vigilats.** Et diu quins fitxers han aparegut, han canviat o ja no hi són, i els compara amb els originals de WordPress, Joomla, Drupal i PrestaShop.
- **Codi perillós.** Busca portes del darrere i codi amagat als fitxers PHP, també quan està escrit perquè no es vegi.
- **Revisió des de fora.** Fitxers exposats, ports, galetes, capçaleres, certificat, subdominis, DNS i configuració del correu.
- **Atacs rebuts.** Llegeix els registres del servidor i t'ensenya què proven, per on i des de quines adreces.
- **Còpies i informes.** Desa còpies dels fitxers i de la base de dades, i prepara un informe en PDF per a cada web o client.

## Per a qui és

Per a agències, estudis web, administradors de sistemes i consultors de seguretat que responen de més d'un web. Cal saber interpretar els resultats i treballar sempre amb autorització: no és un programa per fer proves per curiositat.

## Sistemes

Windows, macOS

## Instal·lació

**Windows.** L'instal·lador no porta certificat de signatura de codi: si Windows SmartScreen l'atura, prem «Més informació» › «Executa igualment».

**Mac.** L'instal·lador no porta certificat d'Apple: si macOS el bloqueja la primera vegada, ves a Configuració del Sistema › Privadesa i seguretat i prem «Obre igualment».

## Preguntes freqüents

**Per què he de demanar accés per comprar-lo?**  
Perquè no només defensa: per trobar els errors també actua com un atacant. És per a professionals, i mirem les sol·licituds una per una.

**Hi ha una versió gratuïta o de prova?**  
Sí, una demo de 72 hores per a un sol web, amb dues anàlisis. No demanem cap targeta i no es renova. És una revisió parcial: per veure tots els problemes, les correccions i els informes cal una llicència.

**Puc analitzar el web d'una altra empresa?**  
Només si el titular t'ho ha autoritzat per escrit. Fer-ho sense permís pot ser delicte.

**Troba totes les vulnerabilitats?**  
No, i cap programa ho fa. Troba errors coneguts, configuracions insegures i codi sospitós. Un resultat net redueix el risc, però no l'elimina.

**Funciona amb WordPress i amb Joomla?**  
Sí, són els dos gestors que revisa amb més detall. També reconeix Drupal, PrestaShop, Magento, TYPO3, Moodle i altres, i revisa webs fets a mida.

**Vigila els webs les 24 hores?**  
Només mentre l'ordinador està engegat i el programa obert. Els períodes sense controls surten com a no comprovats.

**Modifica els fitxers del web?**  
Només quan ho decideixes tu: si actives el bloqueig d'atacs, si instal·les el pont per llegir la base de dades, si restaures un fitxer original o si aproves l'actualització d'una extensió o d'un tema. En tots els casos pots tornar enrere.

**Què passa quan caduca la llicència?**  
S'aturen les anàlisis noves. Els resultats, l'historial i els informes que ja tens continuen disponibles.

**Puc canviar de pla o d'ordinador?**  
Sí. Si passes a un pla superior pagues només la diferència proporcional, i pots alliberar un ordinador per fer servir la llicència en un altre.

**Què faig si Windows o Mac mostren un avís en instal·lar-lo?**  
Els instal·ladors no porten certificat de Microsoft ni d'Apple. A Windows, prem «Més informació» i «Executa igualment» (o el mateix en l'idioma del teu sistema). Al Mac, ves a Configuració del Sistema › Privacitat i seguretat i obre'l igualment.

**En quins idiomes està?**  
En català, castellà, italià i anglès.

## Novetats

**Versió actual: 0.18.0.** Totes les versions: [CHANGELOG.ca.md](CHANGELOG.ca.md).

### 0.18.0

- Al costat de cada avís hi ha la solució: l’enllaç oficial i, quan és possible, l’actualització amb un clic. Funciona amb connectors i temes de WordPress i amb biblioteques JavaScript com jQuery.
- Llegeix als registres del servidor el trànsit, els errors i els pics de peticions.
- Informes DMARC del correu: els llegeix i els resumeix.
- Prova de les còpies de seguretat: Vigil les torna a obrir i les llegeix senceres.
- Problemes assignats a cada tècnic, amb el seu estat.
- Informes per tema en PDF, Excel, CSV, JSON i HTML, amb els teus colors.

### 0.17.0

- Motors de cerca: detecta spam en altres idiomes, canvis a robots.txt i al sitemap, i pàgines amagades a Google.
- API del lloc: avisa si deixa a la vista de tothom dades personals, contrasenyes xifrades o missatges d’error.
- Servidor: revisa les regles del tallafoc, l’espai, la memòria i la càrrega.
- Bases de dades: ara també SQLite, procediments emmagatzemats, taules malmeses i canvis bruscos d’usuaris o continguts.
- La còpia de seguretat continua encara que l’antivirus elimini un fitxer infectat, i et diu quin falta.

### 0.16.0

- Demo de 72 hores per a un web, amb dues anàlisis. Sense targeta i sense renovació.
- Provat al nostre laboratori amb instal·lacions reals de Joomla 3, 4, 5 i 6: als webs nets no va marcar cap fitxer per error.
- Reconeix els fitxers d’una actualització oficial de Joomla i els agrupa, perquè els aprovis tots junts.
- Més controls a la base de dades de Joomla: superusuaris ocults, permisos i grups.
- Troba còpies oblidades del fitxer de configuració amb la contrasenya a dins.
- Colors nous: tema fosc en negre i taronja i tema clar renovat, triats perquè els textos i els gràfics es llegeixin bé.

## Has trobat un error o vols una funció?

Obre un avís a [Issues](../../issues) indicant la versió del programa, el sistema i què ha passat. No hi posis contrasenyes ni dades d'accés. Fes-lo servir només als teus webs o amb l'autorització escrita del titular. No publiquis a Issues dominis, adreces IP ni resultats d'una anàlisi.

---

© NuAnda SEO Consulting S.L. · [nuanda2.com](https://nuanda2.com)
