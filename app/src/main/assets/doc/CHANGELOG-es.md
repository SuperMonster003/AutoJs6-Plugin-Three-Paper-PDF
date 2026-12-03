******

### Historial De Versiones

******

# v1.1.2

###### 2026/12/03

* `Corrección` Cuando el complemento sigue a AutoJs6 y el modo nocturno de AutoJs6 está configurado para seguir al sistema, el primer arranque en frío después de que el sistema cambiara entre claro y oscuro todavía mostraba la pantalla de inicio con el modo anterior y luego saltaba a la apariencia correcta. Ahora la pantalla de inicio cambia con el sistema (Android 12 y posteriores)
* `Mejora` Se reemplazaron los enlaces a autojs6.com por sus direcciones en GitHub (el dominio caduca en marzo de 2027)

# v1.1.1

###### 2026/12/01

* `Corrección` Cuando la apariencia del complemento no coincidía con la del sistema (por ejemplo, un sistema claro con el complemento siguiendo un AutoJs6 oscuro), la pantalla de inicio de un arranque en frío se mostraba primero con el modo del sistema y luego saltaba a la apariencia del complemento. Ahora el complemento comunica su apariencia al sistema, así que en Android 12 y posteriores, desde el segundo inicio después de instalarlo, la pantalla de inicio la usa desde el principio (en Android 11 y anteriores la pantalla de inicio sigue al sistema)

# v1.1.0

###### 2026/11/22

* `Aviso` Los nuevos métodos de script y la acción "Crear PDF con búsqueda de texto" del gestor de archivos requieren AutoJs6 6.8.1 o posterior, y usarlos en scripts de Node.js o Bun requiere además Node.js Runtime 2.2.0 o Bun Runtime 0.23.0 o posterior; las nuevas herramientas de la caja de herramientas no dependen de AutoJs6
* `Función` pdf.forms y pdf.fillForm leen los campos de formulario (campos de texto, casillas de verificación, botones de opción, cuadros combinados, cuadros de lista) y los rellenan por nombre de campo, con la opción de acoplarlos como contenido normal de la página; pdf.info añade el número de campos de formulario
* `Función` pdf.watermark y pdf.stamp añaden marcas de agua de texto o de imagen, números de página, encabezados y pies de página, con posición, rotación, opacidad, mosaico y las páginas a las que se aplican
* `Función` pdf.makeSearchable escribe una capa de texto invisible en las páginas escaneadas mediante un complemento de OCR y crea PDF cuyo texto se puede buscar y copiar; pdf.addTextLayer escribe los resultados que reconozca el propio script
* `Función` pdf.compress vuelve a codificar las imágenes incrustadas y comprime los flujos, puede eliminar los metadatos, y ofrece los ajustes predefinidos low / medium / high o una resolución y una calidad personalizadas; el resultado indica el tamaño antes y después
* `Función` pdf.setInfo cambia propiedades del documento como el título, el autor, el asunto, las palabras clave y el creador, y pdf.setOutline reescribe o elimina el esquema con la estructura que devuelve pdf.outline
* `Función` Cada método nuevo tiene una forma Async y un método del mismo nombre en PdfDocument, y funciona también en Node.js, Bun y las aplicaciones empaquetadas por AutoJs6; los resultados de los métodos que escriben archivos también incluyen warningCodes, para que los scripts traten los avisos por código
* `Función` La caja de herramientas añade 5 herramientas, "Añadir marca de agua al PDF" (con vista previa de una página), "Añadir números de página", "Comprimir PDF", "Rellenar formulario" y "Propiedades del documento", 13 en total; la marca de agua, los números de página y la compresión aceptan también valores personalizados además de los ajustes predefinidos
* `Función` La vista previa de una página de las herramientas de marca de agua y números de página pasa a cualquier página del documento; el número de página y el total de páginas de la vista previa siguen la página mostrada, igual que en el resultado, y una página fuera de las elegidas se muestra tal cual con una nota
* `Función` La pantalla de resultados de las herramientas y de las acciones del gestor de archivos puede escribir el proceso como un script de Rhino, Node.js o Bun, con "Copiar script", "Guardar como .js" y "Abrir en AutoJs6"; las contraseñas quedan como null en el script para que las rellene usted
* `Función` El menú PDF del gestor de archivos de AutoJs6 añade "Comprimir PDF" y "Añadir marca de agua al PDF", que guardan el resultado junto al archivo original, y "Crear PDF con búsqueda de texto" mediante un complemento de OCR
* `Función` El visor lee a pantalla completa: al tocar la página para ocultar las barras también se ocultan el número de página, la barra de estado y la barra de navegación (desliza desde el borde de la pantalla para mostrar las barras del sistema un momento), y otro toque las recupera; la nueva sección "Visor" de los ajustes desactiva por separado "Ocultar el número de página en pantalla completa" y "Ocultar las barras del sistema en pantalla completa"
* `Corrección` Problema por el que algunos guiones (como los de "3-Paper" y "A-B") de los PDF generados por pdf.fromText se convertían en caracteres nulos al extraer texto o buscar con algunas fuentes del sistema (como en ColorOS 15)
* `Corrección` Problema por el que la barra superior del visor tapaba la parte superior de la primera página al abrir un documento, y la barra de miniaturas el final de la última página; ahora las páginas dejan libres las barras en los dos extremos del documento y ya no se mueven al ocultar o mostrar las barras
* `Corrección` Problema por el que, con la apariencia siguiendo a AutoJs6 y un idioma o modo nocturno del sistema distintos de los de AutoJs6, las pantallas se mostraban a veces un instante con el idioma y el modo nocturno del sistema (por ejemplo, un destello negro) al abrir el complemento o tras cambiar la apariencia en los ajustes
* `Corrección` Problema por el que, tras cambiar el idioma, el modo nocturno o el color de tema en los ajustes, el cuadro de diálogo de selección permanecía a veces unos dos segundos sobre la pantalla actualizada
* `Corrección` Problema por el que una herramienta de la caja de herramientas volvía como una pantalla de opciones vacía, sin los archivos elegidos ni el resultado, cuando el sistema cerraba el complemento mientras usted estaba en otra aplicación (por ejemplo, viendo el archivo generado); ahora se restauran la pantalla de resultados y los archivos elegidos, un archivo cifrado vuelve a pedir su contraseña, y las acciones del gestor de archivos también restauran su pantalla de resultados
* `Mejora` La página Historial de versiones ahora se expande y contrae por versión: una versión contraída muestra su fecha y el número de entradas por categoría, una expandida nombra cada categoría una sola vez; todas las versiones se pueden expandir o contraer a la vez y la más reciente se abre expandida; la página lleva el nombre del complemento como subtítulo
* `Mejora` Las indicaciones de procesamiento de la pantalla de resultados de las herramientas ahora se muestran en el idioma de la interfaz en lugar de solo en inglés
* `Mejora` Se reescribieron las instrucciones del centro de complementos en cinco partes: primeros pasos, funciones principales, uso en scripts, requisitos y preguntas frecuentes
* `Mejora` Volver desde la pantalla de resultado o de error de una herramienta, con la flecha de la barra superior o la tecla atrás del sistema, ahora lleva a las opciones con los archivos elegidos y todo lo escrito conservado, para volver a ejecutar tras un cambio; el nuevo resultado recibe un número en lugar de reemplazar el anterior, y volver desde las opciones cierra la herramienta
* `Mejora` Elegir archivos es más rápido: el explorador de archivos muestra "Recientes" arriba (los archivos recientes de la pantalla de inicio, que ahora incluyen los PDF procesados con cualquier herramienta) para elegir con un toque; empieza en la carpeta del último archivo elegido, compartida por todas las herramientas y por "Abrir un PDF" de la pantalla de inicio (las imágenes recuerdan su propia carpeta)

# v1.0.0

###### 2026/11/14

* `Aviso` El módulo pdf de los scripts de AutoJs6 y las entradas del gestor de archivos requieren AutoJs6 6.8.1 (compilación interna 6641) o posterior; las versiones anteriores de AutoJs6 muestran el complemento como incompatible en el centro de complementos, y la caja de herramientas y el visor siguen funcionando por sí solos
* `Aviso` Usarlo en scripts de Node.js o Bun requiere Node.js Runtime 2.2.0 o Bun Runtime 0.23.0 o posterior
* `Función` Los scripts de AutoJs6 disponen del módulo pdf (también disponible como $pdf): leer la información, el texto, el esquema y las imágenes de los PDF, buscar texto, renderizar páginas como imágenes, combinar, dividir, extraer, eliminar, reordenar y girar páginas, generar PDF a partir de imágenes, texto o HTML, y cifrar y descifrar; cada método tiene una forma bloqueante y una forma Async que puede informar del progreso y cancelarse
* `Función` La opción ocr de pdf.text reconoce las páginas escaneadas sin capa de texto con un complemento OCR instalado (ML Kit OCR, Paddle OCR o Rapid OCR)
* `Función` pdf.view abre un PDF en el visor del complemento; los scripts reciben los eventos de cambio de página y de cierre, y pueden ir a una página o cerrar el visor
* `Función` Los scripts de Node.js y Bun también pueden usar el módulo pdf; sus métodos devuelven Promises, y las llamadas se pueden interrumpir con signal o timeoutMs
* `Función` Las aplicaciones empaquetadas por AutoJs6 6.8.1 o posterior también pueden usar el módulo pdf, y el permiso necesario se añade al empaquetar; los documentos y las sesiones del visor que abren solo responden a la aplicación que los creó
* `Función` Visor: desplazamiento continuo, zoom con dos dedos, miniaturas, esquema, resaltado de búsqueda, ir a una página, introducción de contraseña y modo nocturno; se abre desde el lanzador, y otras aplicaciones pueden entregarle archivos PDF con "Abrir con" o compartiendo
* `Función` Gestor de archivos de AutoJs6: al tocar un PDF se abre en el visor del complemento, y los PDF de hasta 512 MiB dentro de archivos comprimidos también se abren directamente; el menú ofrece combinar, dividir, convertir a imágenes, extraer texto, cifrar y quitar la contraseña
* `Función` Pantalla de inicio: las herramientas, el progreso de las tareas, los archivos recientes y la concesión del acceso a todos los archivos (solo la necesita la caja de herramientas)
* `Función` Los archivos recientes recuerdan los archivos abiertos con el selector de archivos del sistema (hasta 20), que se siguen abriendo directamente tras reiniciar; un archivo eliminado o al que ya no se puede acceder se notifica y se quita de la lista
* `Función` La caja de herramientas ofrece 8 herramientas: combinar, dividir (por rangos de páginas o cada n páginas), PDF a imágenes (resolución, formato, páginas), imágenes a PDF (tamaño de página, orientación, márgenes), cifrar, quitar la contraseña, extraer texto (guardado como TXT), y girar, eliminar y reordenar páginas con miniaturas; el procesamiento es el mismo que el de las entradas del gestor de archivos
* `Función` Las tareas de la caja de herramientas se ejecutan una tras otra en un servicio en primer plano y continúan al salir de la pantalla de la herramienta; la notificación muestra el progreso y permite cancelar, y los resultados se pueden abrir en el visor o compartir
* `Función` Un explorador de archivos integrado permite seleccionar varios archivos y crear carpetas; el selector de archivos del sistema también está disponible
* `Función` Pantalla de ajustes: carpeta de salida predeterminada (Documents/3-Paper PDF), resolución predeterminada de PDF a imágenes, idioma, modo nocturno, color de tema, icono del lanzador, estado de los permisos, historial de versiones y búsqueda de actualizaciones
* `Función` Búsqueda de actualizaciones: manual en la pantalla de ajustes, o automática al abrir la pantalla de inicio (como máximo una vez cada 12 horas); la información de versiones procede del índice oficial de complementos
* `Función` Iconos claros y oscuros para el lanzador y el centro de complementos; el lanzador usa por defecto el icono adaptable automático (sigue el tema claro u oscuro del sistema), y los estilos adaptable claro, adaptable oscuro y fondo transparente ya están incluidos, para elegirlos en la pantalla de ajustes
* `Función` Un único APK para todas las ABI: el procesamiento de PDF no contiene bibliotecas nativas; la única biblioteca nativa procede de Jetpack Compose y está alineada a páginas de memoria de 16 KB
* `Función` README, instrucciones del centro de complementos y registros de cambios en 10 idiomas, generados a partir de fuentes JSON
* `Dependencia` Se añade PDFBox-Android 2.0.27.0 (texto, esquema, imágenes, operaciones de páginas y cifrado)
* `Dependencia` Se añade Jetpack Compose BOM 2026.09.00 (pantallas del complemento)
* `Dependencia` Se añade Navigation Compose 2.10.2
* `Dependencia` Se añade Material Color Utilities (MaterialKolor) 4.1.1 (color de tema de las pantallas del complemento)
* `Dependencia` Se añade AndroidX Core KTX 1.18.0
