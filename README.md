# NuAnda Vigil

**Seguridad web para profesionales.** NuAnda Vigil es una herramienta para profesionales de la seguridad web. Su trabajo es defender un sitio, pero para descubrir sus vulnerabilidades tiene que hacer también lo que haría un atacante: buscar los puntos débiles y ponerlos a prueba.

[Página del programa: demo de 72 horas y licencias para profesionales](https://nuanda.es/software/nuanda-vigil/) · En catalán: [README.ca.md](README.ca.md) · En italiano: [README.it.md](README.it.md)

> En este repositorio está la documentación de NuAnda Vigil: qué hace, preguntas frecuentes y avisos de errores. Aquí no se descarga el programa.

![NuAnda Vigil](https://nuanda.es/img/nuanda-vigil-portada-16.webp)

## Qué es un escáner de vulnerabilidades web

Un **escáner de vulnerabilidades web** revisa un sitio en busca de fallos que alguien podría aprovechar: una extensión sin actualizar, un archivo que no debería estar a la vista, una contraseña débil o una configuración insegura. La mayoría de los ataques no buscan una empresa concreta, sino sitios con un fallo ya conocido.

NuAnda Vigil hace esa revisión en todos tus sitios y la repite. Trabaja desde tu ordenador, con acceso SFTP o FTP a los archivos, no cambia nada sin tu permiso y reúne el resultado en una sola ventana.

![Lista de sitios en NuAnda Vigil con el estado de los archivos, las vulnerabilidades, los ataques y los vencimientos](https://nuanda.es/img/nuanda-vigil-sitios-16.webp)

Cada sitio tiene un color. Rojo es algo grave, naranja es algo por corregir y verde es que no se ha encontrado nada. Si falta conectar algo, también te lo dice.

## Vulnerabilidades ordenadas por prioridad

El programa reconoce WordPress, Joomla, Drupal, PrestaShop, Magento, TYPO3, Moodle y otros gestores. Lee las versiones instaladas y las compara con catálogos públicos como OSV, NVD y WPVulnerability.

![Escáner de vulnerabilidades web de NuAnda Vigil: problemas de un sitio con su gravedad, dónde están y cómo se corrigen](https://nuanda.es/img/nuanda-vigil-vulnerabilidades-16.webp)

Cada problema indica su gravedad, dónde está, si se ha verificado o es solo posible, y cómo se corrige. Cuando lo arreglas, vuelves a comprobarlo con un clic. Y si algo es normal en tu sitio, lo apartas para que no moleste.

## Archivos vigilados y código peligroso

La primera vez, NuAnda Vigil guarda una huella de cada archivo. Después te avisa de lo que se ha añadido, modificado o borrado. Cuando eres tú quien trabaja en el sitio, pulsas «Estoy trabajando yo» y los cambios se apuntan sin alarmas.

- **Comparación con el original**: ves qué líneas han cambiado respecto al archivo oficial de WordPress, Joomla, Drupal o PrestaShop. No sirve para extensiones de pago.
- **Restaurar el original**: puedes recuperar un archivo oficial de Joomla o WordPress. Te pide confirmación, guarda una copia y se puede deshacer.
- **Código oculto**: sigue los datos del visitante dentro del código PHP para descubrir por dónde podrían entrar.
- **Base de datos**: revisa los administradores, el código escondido en los contenidos y los permisos del usuario.

Ningún motor lo encuentra todo. Si un sitio ya ha sido atacado, los resultados ayudan a limpiarlo, pero no sustituyen la revisión de una persona.

## Ataques recibidos: qué intentan y por dónde

Cuando el proveedor deja leer los registros, el programa los analiza y agrupa los intentos: contraseñas en ráfaga, SQL injection, búsqueda de archivos ocultos o visitas a programas conocidos por sus fallos.

![Ataques recibidos en un sitio web, agrupados por punto de entrada, en NuAnda Vigil](https://nuanda.es/img/nuanda-vigil-ataques-16.webp)

Para cada punto ves si es débil y qué conviene hacer. En los servidores que usan .htaccess puedes activar un bloqueo de las direcciones que insisten y quitarlo cuando quieras.

## Pruebas activas, solo con permiso demostrado

Una revisión pasiva dice que una puerta parece abierta. Una prueba activa lo comprueba: envía al sitio peticiones parecidas a las de un ataque y observa la respuesta. NuAnda Vigil prueba cinco tipos de fallo: SQL injection, XSS reflejado, acceso a archivos del servidor, SSRF y redirecciones abiertas.

1. **Añades un registro DNS** al dominio para demostrar que es tuyo. La prueba vale 180 días.
2. **Confirmas** que tienes autorización.
3. **El programa envía solo peticiones de lectura**, con pausas, y se detiene si el sitio se defiende o va lento.

Las pruebas no envían formularios ni tocan carritos o páginas de administración. Aun así, ningún control automático tiene riesgo cero: haz antes una copia.

## Qué necesita para vigilar un sitio

- **El ordenador encendido y NuAnda Vigil abierto.** El programa trabaja en tu equipo, no en un servidor nuestro: si cierras la ventana, no revisa los sitios ni te avisa hasta que vuelves a abrirlo.
- **Un acceso SFTP o FTP** para revisar los archivos. Sin él funciona solo la revisión desde fuera.
- **Los registros del servidor**, si quieres ver los ataques. No todos los proveedores los ofrecen.

Las contraseñas se guardan cifradas en tu ordenador. Los archivos, los resultados y los nombres de tus dominios no se envían a NuAnda: el servidor de licencias solo recibe cuántos dominios usas. En la demo recibe también tu correo, el dominio que pruebas y huellas del ordenador, de su placa base y de su disco, para enviarte el código y permitir una sola prueba. Algunas comprobaciones consultan servicios públicos de DNS y de reputación, que reciben el nombre del dominio; de las contraseñas se envía solo un fragmento de su huella. NuAnda Vigil no incorpora inteligencia artificial. Si quieres, puedes conectar un asistente de IA externo: lee los resultados de los sitios que elijas, pero no recibe contraseñas, contenido de archivos ni direcciones de visitantes, y no puede cambiar nada en tus webs.

## Un programa que cambia con los ataques

Los ataques cambian, y el programa tiene que cambiar con ellos. Lo desarrollamos de forma continua, y las actualizaciones del programa y de los catálogos de vulnerabilidades están incluidas en la licencia.

Cada versión nueva explica sus cambios en el apartado de novedades de esta página.

## Cuándo conviene un trabajo hecho por nosotros

Si no tienes a nadie que pueda leer los resultados, el programa no es la mejor opción. En ese caso puedes pedirnos una auditoría de seguridad web, con informe y corrección de los fallos, o el servicio de ciberseguridad para empresas.

Y si ya usas NuAnda Nexus, puedes importar tus sitios a NuAnda Vigil sin escribirlos otra vez.

Si solo buscas las medidas básicas para tu web, empieza por cómo proteger una página web.

## Qué hace

- **Vulnerabilidades conocidas.** Compara las versiones de tu gestor, sus extensiones, sus librerías y PHP con catálogos públicos de fallos, que se actualizan cada día.
- **Archivos bajo vigilancia.** Detecta los archivos añadidos, modificados o borrados, y los compara con los originales de WordPress, Joomla, Drupal y PrestaShop.
- **Código peligroso.** Busca puertas traseras y código oculto en los archivos PHP, también cuando está escrito para que no se vea.
- **Revisión desde fuera.** Comprueba archivos expuestos, puertos, cookies, cabeceras, certificado, subdominios, DNS y la configuración del correo.
- **Ataques recibidos.** Lee los registros del servidor y te enseña qué intentan, por dónde y desde qué direcciones.
- **Copias e informes.** Guarda copias de los archivos y de la base de datos, y prepara un informe en PDF para cada sitio o cliente.

## Para quién es

Para agencias, estudios web, administradores de sistemas y consultores de seguridad que mantienen varios sitios y responden de ellos. No es un programa para curiosear: hay que saber leer los resultados y trabajar siempre con autorización.

## Sistemas

Windows, macOS

## Instalación

**Windows.** El instalador no lleva certificado de firma de código: si Windows SmartScreen lo detiene, pulsa «Más información» › «Ejecutar de todas formas».

**Mac.** El instalador no lleva certificado de Apple: si macOS lo bloquea la primera vez, ve a Ajustes del Sistema › Privacidad y seguridad y pulsa «Abrir igualmente».

## Preguntas frecuentes

**¿Por qué tengo que pedir acceso para comprarlo?**  
Porque no solo defiende: para encontrar los fallos también actúa como un atacante. Está pensado para profesionales, y revisamos cada solicitud una por una.

**¿Hay una versión gratuita o de prueba?**  
Sí, una demo de 72 horas para un solo sitio, con dos análisis. No pedimos tarjeta y no se renueva. Es una revisión parcial: para ver todos los problemas, las correcciones y los informes hace falta una licencia.

**¿Puedo analizar el sitio de otra empresa?**  
Solo si su titular te ha autorizado por escrito. Hacerlo sin permiso puede ser delito.

**¿Encuentra todas las vulnerabilidades?**  
No, y ningún programa lo hace. Encuentra fallos conocidos, configuraciones inseguras y código sospechoso. Un resultado limpio reduce el riesgo, pero no lo elimina.

**¿Funciona con WordPress y con Joomla?**  
Sí, son los dos gestores que revisa con más detalle. También reconoce Drupal, PrestaShop, Magento, TYPO3, Moodle y otros, y revisa sitios hechos a medida.

**¿Vigila los sitios las 24 horas?**  
Solo mientras el ordenador está encendido y el programa está abierto. Los periodos sin controles aparecen como no comprobados.

**¿Modifica mis archivos?**  
Solo cuando lo decides tú: si activas el bloqueo de ataques, si instalas el puente para leer la base de datos, si restauras un archivo original o si apruebas la actualización de un plugin o de un tema. En todos los casos puedes volver atrás.

**¿Qué pasa cuando caduca la licencia?**  
Se detienen los análisis nuevos. Los resultados, el historial y los informes que ya tienes siguen disponibles.

**¿Puedo cambiar de plan o de ordenador?**  
Sí. Al pasar a un plan superior pagas solo la diferencia proporcional, y puedes liberar un ordenador para usar la licencia en otro.

**¿Funciona en Mac?**  
Sí. Hay un instalador para Windows y otro para Mac.

**¿Qué hago si Windows o Mac muestran un aviso al instalarlo?**  
Los instaladores no llevan certificado de Microsoft ni de Apple. En Windows, pulsa «Más información» y «Ejecutar de todas formas». En Mac, ve a Ajustes del Sistema › Privacidad y seguridad y pulsa «Abrir igualmente».

**¿En qué idiomas está?**  
En español, catalán, italiano e inglés.

## Novedades

**Versión actual: 0.18.0.** Todas las versiones: [CHANGELOG.md](CHANGELOG.md).

### 0.18.0

- Junto a cada aviso está la solución: el enlace oficial y, cuando es posible, la actualización con un clic. Funciona con plugins y temas de WordPress y con bibliotecas JavaScript como jQuery.
- Lee en los registros del servidor el tráfico, los errores y los picos de solicitudes.
- Informes DMARC del correo: los lee y los resume.
- Prueba de las copias de seguridad: Vigil las vuelve a abrir y las lee enteras.
- Problemas asignados a cada técnico, con su estado.
- Informes por tema en PDF, Excel, CSV, JSON y HTML, con tus colores.

### 0.17.0

- Motores de búsqueda: detecta spam en otros idiomas, cambios en robots.txt y en el sitemap, y páginas ocultas a Google.
- API del sitio: avisa si deja a la vista de cualquiera datos personales, contraseñas cifradas o mensajes de error.
- Servidor: revisa las reglas del cortafuegos, el espacio, la memoria y la carga.
- Bases de datos: ahora también SQLite, procedimientos almacenados, tablas dañadas y cambios bruscos de usuarios o contenidos.
- La copia de seguridad continúa aunque el antivirus elimine un archivo infectado, y te dice cuál falta.

### 0.16.0

- Demo de 72 horas para un sitio, con dos análisis. Sin tarjeta y sin renovación.
- Probado en nuestro laboratorio con instalaciones reales de Joomla 3, 4, 5 y 6: en los sitios limpios no marcó ningún archivo por error.
- Reconoce los archivos de una actualización oficial de Joomla y los agrupa, para que los apruebes todos juntos.
- Más controles en la base de datos de Joomla: superusuarios ocultos, permisos y grupos.
- Encuentra copias olvidadas del archivo de configuración con la contraseña dentro.
- Colores nuevos: tema oscuro en negro y naranja y tema claro renovado, elegidos para que los textos y los gráficos se lean bien.

## ¿Has encontrado un error o quieres una función?

Abre un aviso en [Issues](../../issues) indicando versión del programa, sistema y qué ha pasado. No pongas contraseñas ni datos de acceso. Úsalo solo en tus sitios o con la autorización escrita de su titular. No publiques en Issues dominios, direcciones IP ni resultados de un análisis.

---

© NuAnda SEO Consulting S.L. · [nuanda.es](https://nuanda.es)
