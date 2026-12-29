# Novetats de NuAnda Vigil

## 0.20.0

- Els fitxers que VirusTotal no coneix es poden enviar per a una nova anàlisi (amb clau Premium; sense clau, Vigil prepara el fitxer i obre la pàgina de càrrega).
- Nou control dels xifratges obsolets del servidor.
- Els fitxers anteriors es desen a l’ordinador.
- Menys falses alarmes.

## 0.19.0

- Bloqueig amb PIN: Vigil es bloca sol després del temps que tu triïs.
- Centre d’avisos amb el resultat de cada enviament. Tu decideixes a partir de quina gravetat els vols rebre, també a les teves eines mitjançant un webhook signat.
- Treballa amb un client cada vegada, sense barrejar-ne les dades amb les dels altres.
- Preferits, etiquetes i pàgina d’inici a la teva mida.
- Finestres de manteniment, setmanals o d’una sola vegada.
- Els controls interromputs continuen on eren, també en llocs web molt grans. A més, pots desar una còpia xifrada de la configuració i recuperar-la.

## 0.18.0

- Al costat de cada avís hi ha la solució: l’enllaç oficial i, quan és possible, l’actualització amb un clic. Funciona amb connectors i temes de WordPress i amb biblioteques JavaScript com jQuery.
- Llegeix als registres del servidor el trànsit, els errors i els pics de peticions.
- Informes DMARC del correu: els llegeix i els resumeix.
- Prova de les còpies de seguretat: Vigil les torna a obrir i les llegeix senceres.
- Problemes assignats a cada tècnic, amb el seu estat.
- Informes per tema en PDF, Excel, CSV, JSON i HTML, amb els teus colors.

## 0.17.0

- Motors de cerca: detecta spam en altres idiomes, canvis a robots.txt i al sitemap, i pàgines amagades a Google.
- API del lloc: avisa si deixa a la vista de tothom dades personals, contrasenyes xifrades o missatges d’error.
- Servidor: revisa les regles del tallafoc, l’espai, la memòria i la càrrega.
- Bases de dades: ara també SQLite, procediments emmagatzemats, taules malmeses i canvis bruscos d’usuaris o continguts.
- La còpia de seguretat continua encara que l’antivirus elimini un fitxer infectat, i et diu quin falta.

## 0.16.0

- Demo de 72 hores per a un web, amb dues anàlisis. Sense targeta i sense renovació.
- Provat al nostre laboratori amb instal·lacions reals de Joomla 3, 4, 5 i 6: als webs nets no va marcar cap fitxer per error.
- Reconeix els fitxers d’una actualització oficial de Joomla i els agrupa, perquè els aprovis tots junts.
- Més controls a la base de dades de Joomla: superusuaris ocults, permisos i grups.
- Troba còpies oblidades del fitxer de configuració amb la contrasenya a dins.
- Colors nous: tema fosc en negre i taronja i tema clar renovat, triats perquè els textos i els gràfics es llegeixin bé.

## 0.15.0

- Colors nous en el tema clar i en el fosc, triats perquè els textos i els gràfics es llegeixin bé.
- Corregida la línia d’estat d’«Avui» quan la finestra és estreta.

## 0.14.0

- Informe mensual per correu: cada client rep en el seu idioma un PDF amb el teu logotip, gràfics, problemes resolts i atacs del mes anterior. Ve desactivat i s’envia des de la teva bústia mentre Vigil és obert. Si hi ha un problema urgent, espera la teva aprovació.
- «Avui»: tot el que cal fer als teus llocs, en una sola llista i començant pel més urgent.
- Guia per a un lloc atacat, en 10 passos, amb un informe de l’atac en PDF al final.
- Correu opcional al matí amb les tasques del dia.

## 0.13.0

- Nou aspecte: menú a dalt, llista de llocs a l’esquerra i gràfics amb la nota, els problemes i els atacs.
- Tema clar o fosc, amb un sol botó.
- Taules que es poden ordenar, amb el detall a sota o al costat.
- Connexió opcional amb un assistent d’IA extern (MCP), desactivada d’entrada: tries els llocs i els permisos, i veus les últimes 100 peticions.

## 0.12.1

- Troba contrasenyes i claus oblidades al codi, a més d'errors de seguretat, amb el fitxer i la línia.
- Actualitza extensions i temes gratuïts de WordPress: veus què canvia, ho aproves i pots tornar enrere.
- Llegeix les pàgines amb un navegador real i comprova cada dia que les zones privades no es vegin sense iniciar sessió.
- Eines per a auditories: projectes, proves recollides, passos per reproduir cada error, comparació de respostes, tokens JWT i enviament xifrat.
- Controls propis, també en YAML i només de lectura.
- Cerca subdominis i espais al núvol oberts, i consulta la reputació d'un fitxer.
- Revisa una carpeta abans de publicar-la, també des de CI/CD, i ofereix una API local.
- Nou menú de configuració: quins avisos vols rebre, hores de silenci i freqüència dels controls.
- Més ràpid amb molts webs i menys falses alarmes a WordPress i Joomla.
- Revisa les pàgines tal com les veu un visitant: hi busca codi o contingut brossa amagats i mostra els serveis d'altres webs que carreguen.
- Desa la puntuació de cada web perquè vegis com canvia amb el temps, cerca en els resultats i exporta el registre en CSV.
- L'informe en PDF pot portar el teu logotip.
- Amb l'accés SFTP pot revisar el servidor per dins, només de lectura: sistema, actualitzacions, ports, contenidors Docker i la configuració d'SSH, nginx, Apache i PHP. Ve desactivat.
- Avisa si al servidor apareixen usuaris, claus SSH, tasques programades o programes d'inici nous.
- Revisa fins a tres webs alhora.
- En obrir-se, Vigil demana la clau d'activació.
- Pots restaurar el fitxer original de Joomla o WordPress: demana confirmació, en desa una còpia i es pot desfer.
- Revisa també els subdominis i la signatura del domini (DNSSEC).
- Quan tanques la finestra, el programa es tanca. Tancat, no revisa els webs ni avisa.
