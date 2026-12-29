# Novedades de NuAnda Vigil

## 0.20.0

- Los archivos que VirusTotal no conoce se pueden enviar para un nuevo análisis (con clave Premium; sin clave, Vigil prepara el archivo y abre la página de subida).
- Nuevo control de los cifrados obsoletos del servidor.
- Los archivos anteriores se guardan en el ordenador.
- Menos falsas alarmas.

## 0.19.0

- Bloqueo con PIN: Vigil se bloquea solo después del tiempo que tú elijas.
- Centro de avisos con el resultado de cada envío. Tú decides a partir de qué gravedad quieres recibirlos, también en tus propias herramientas mediante un webhook firmado.
- Trabaja con un cliente cada vez, sin mezclar sus datos con los de los demás.
- Favoritos, etiquetas y página de inicio a tu medida.
- Ventanas de mantenimiento, semanales o de una sola vez.
- Los controles interrumpidos siguen donde estaban, también en sitios muy grandes. Además, puedes guardar una copia cifrada de la configuración y recuperarla.

## 0.18.0

- Junto a cada aviso está la solución: el enlace oficial y, cuando es posible, la actualización con un clic. Funciona con plugins y temas de WordPress y con bibliotecas JavaScript como jQuery.
- Lee en los registros del servidor el tráfico, los errores y los picos de solicitudes.
- Informes DMARC del correo: los lee y los resume.
- Prueba de las copias de seguridad: Vigil las vuelve a abrir y las lee enteras.
- Problemas asignados a cada técnico, con su estado.
- Informes por tema en PDF, Excel, CSV, JSON y HTML, con tus colores.

## 0.17.0

- Motores de búsqueda: detecta spam en otros idiomas, cambios en robots.txt y en el sitemap, y páginas ocultas a Google.
- API del sitio: avisa si deja a la vista de cualquiera datos personales, contraseñas cifradas o mensajes de error.
- Servidor: revisa las reglas del cortafuegos, el espacio, la memoria y la carga.
- Bases de datos: ahora también SQLite, procedimientos almacenados, tablas dañadas y cambios bruscos de usuarios o contenidos.
- La copia de seguridad continúa aunque el antivirus elimine un archivo infectado, y te dice cuál falta.

## 0.16.0

- Demo de 72 horas para un sitio, con dos análisis. Sin tarjeta y sin renovación.
- Probado en nuestro laboratorio con instalaciones reales de Joomla 3, 4, 5 y 6: en los sitios limpios no marcó ningún archivo por error.
- Reconoce los archivos de una actualización oficial de Joomla y los agrupa, para que los apruebes todos juntos.
- Más controles en la base de datos de Joomla: superusuarios ocultos, permisos y grupos.
- Encuentra copias olvidadas del archivo de configuración con la contraseña dentro.
- Colores nuevos: tema oscuro en negro y naranja y tema claro renovado, elegidos para que los textos y los gráficos se lean bien.

## 0.15.0

- Colores nuevos en el tema claro y en el oscuro, elegidos para que los textos y los gráficos se lean bien.
- Corregida la línea de estado de «Hoy» cuando la ventana es estrecha.

## 0.14.0

- Informe mensual por correo: cada cliente recibe en su idioma un PDF con tu logotipo, gráficos, problemas resueltos y ataques del mes anterior. Viene desactivado y se envía desde tu buzón mientras Vigil está abierto. Si hay un problema urgente, espera tu aprobación.
- «Hoy»: todo lo que hay que hacer en tus sitios, en una sola lista y empezando por lo más urgente.
- Guía para un sitio atacado, en 10 pasos, con un informe del ataque en PDF al terminar.
- Correo opcional por la mañana con las tareas del día.

## 0.13.0

- Nuevo aspecto: menú arriba, lista de sitios a la izquierda y gráficos con la nota, los problemas y los ataques.
- Tema claro u oscuro, con un solo botón.
- Tablas que se pueden ordenar, con el detalle debajo o al lado.
- Conexión opcional con un asistente de IA externo (MCP), desactivada de partida: eliges los sitios y los permisos, y ves las últimas 100 peticiones.

## 0.12.1

- Encuentra contraseñas y claves olvidadas en el código, además de errores de seguridad, con el archivo y la línea.
- Actualiza plugins y temas gratuitos de WordPress: ves qué cambia, lo apruebas y puedes volver atrás.
- Lee las páginas con un navegador real y comprueba cada día que las zonas privadas no se vean sin iniciar sesión.
- Herramientas para auditorías: proyectos, pruebas recogidas, pasos para reproducir cada fallo, comparación de respuestas, tokens JWT y envío cifrado.
- Controles propios, también en YAML y solo de lectura.
- Busca subdominios y espacios en la nube abiertos, y consulta la reputación de un archivo.
- Revisa una carpeta antes de publicarla, también desde CI/CD, y ofrece una API local.
- Nuevo menú de ajustes: qué avisos recibir, horas de silencio y frecuencia de los controles.
- Más rápido con muchos sitios y menos falsas alarmas en WordPress y Joomla.
- Revisa las páginas como las ve un visitante: busca código o spam ocultos y muestra los servicios de otros sitios que cargan.
- Guarda la puntuación de cada sitio para ver cómo cambia con el tiempo, busca en los resultados y exporta el registro en CSV.
- El informe en PDF puede llevar tu logotipo.
- Con el acceso SFTP puede revisar el servidor por dentro, solo en lectura: sistema, actualizaciones, puertos, contenedores Docker y la configuración de SSH, nginx, Apache y PHP. Viene apagado.
- Avisa si en el servidor aparecen usuarios, claves SSH, tareas programadas o arranques automáticos nuevos.
- Revisa hasta tres sitios a la vez.
- Al abrirse, Vigil pide la clave de activación.
- Puedes restaurar el archivo original de Joomla o WordPress: pide confirmación, guarda una copia y se puede deshacer.
- Revisa también los subdominios y la firma del dominio (DNSSEC).
- Al cerrar la ventana, el programa se cierra. Cerrado, no revisa los sitios ni avisa.
