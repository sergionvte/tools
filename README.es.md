# Herramientas

[English](README.md) · Español

Las herramientas que hice y para qué sirve cada una. Cada herramienta vive en su propio repositorio, con su documentación completa.

| Herramienta | Para qué sirve | Funciona en | Idiomas | Obtener |
|---|---|---|---|---|
| [**Meri**](#meri) | YouTube, X e Instagram sin distracciones | Safari para Mac | Español, inglés | [Descargar](https://github.com/sergionvte/Mediafari/releases/latest) |
| [**Brisa**](#brisa) | Lo que le faltaba a tu Mac, en un solo lugar | macOS 26 o posterior | Español, inglés | [Descargar](https://github.com/sergionvte/Brisa/releases/latest/download/Brisa.dmg) |
| [**Tapiz**](#tapiz) | Fondos de pantalla a la medida exacta | Cualquier navegador | Español, inglés | [Abrir](https://sergionvte.github.io/tapiz/) |
| [**Silueta**](#silueta) | Fotos de perfil con otro fondo | Cualquier navegador | Español, inglés | [Abrir](https://sergionvte.github.io/silueta/) |
| [**Avatar-pic**](#avatar-pic) | Avatares a tinta en blanco y negro | Cualquier navegador | Español, inglés | [Abrir](https://sergionvte.github.io/avatar-pic/) |
| [**Mock**](#mock) | Carruseles para recomendar apps de iPhone | Cualquier navegador | Español | [Abrir](https://sergionvte.github.io/mock/) |
| [**apigen**](#apigen) | APIs seguras a partir de un archivo YAML | Python 3.12 o posterior | Español; las APIs generadas, en español o inglés | [Ver el código](https://github.com/sergionvte/api-template) |

Todas tienen algo en común: **tus datos se quedan contigo**. Ninguna de las apps tiene cuentas, anuncios ni analíticas.

## Para Mac

### Meri

**[Descargar la última versión](https://github.com/sergionvte/Mediafari/releases/latest)**

<img src="https://raw.githubusercontent.com/sergionvte/Mediafari/main/docs/imagenes/ventana.png" width="280" alt="Ventana de Meri con los ajustes de reproducción">

Una extensión de Safari que quita lo que estorba en YouTube, X e Instagram y agrega lo que falta. Cada opción se activa o desactiva por separado.

- **YouTube:** oculta Shorts, chat, comentarios y más; salta anuncios y patrocinios; mantiene el audio y los títulos originales; fija la calidad, y recuerda la velocidad de cada canal.
- **X e Instagram:** oculta anuncios, tendencias, Reels y sugerencias, y agrega botones para descargar los videos y verlos en PiP.
- **En los tres:** cualquier tipografía de Google Fonts y un selector para ocultar lo que señales.

**Conviene saber:** la versión para descargar no está notarizada por Apple y Safari la desactiva cada vez que se cierra. Para el día a día, instálala desde el código, que necesita Xcode. Los videos de YouTube no se pueden descargar.

[Repositorio](https://github.com/sergionvte/Mediafari/blob/main/README.es.md) · [Instalación](https://github.com/sergionvte/Mediafari/blob/main/README.es.md#instalación) · [Cambios](https://github.com/sergionvte/Mediafari/blob/main/CHANGELOG.md)

### Brisa

**[Descargar la última versión](https://github.com/sergionvte/Brisa/releases/latest/download/Brisa.dmg)**

<img src="https://raw.githubusercontent.com/sergionvte/Brisa/main/docs/imagenes/inicio.png" width="640" alt="Pantalla de inicio de Brisa con el espacio que se puede liberar y lo que va a pasar">

El scroll como te gusta, atajos en los bordes del trackpad y tus notas siempre a la mano, sin instalar una app para cada cosa. Cada utilidad se enciende y se ajusta por su cuenta. Y cuando haga falta, también limpia y ordena. Casi no gasta: con la ventana cerrada usa alrededor del 0.03 % de un núcleo del procesador y entre 45 y 66 MB de memoria.

Siempre muestra lo que va a pasar antes de hacerlo, solo se conecta a internet cuando le pides que busque actualizaciones o instale una, y no pide la contraseña de administrador.

- **Bordes del trackpad:** desliza un dedo por un borde, toca dos veces una esquina o entra desde un borde, y pasa lo que elijas: volumen, brillo, música, pestañas, ventanas, pegar algo copiado, un temporizador y más. Puede ser distinto en cada app.
- **Mouse y ventanas:** cambio de ventana con miniaturas, como Alt + Tab, gestos del trackpad con el mouse, clic central y desplazamiento invertido.
- **En el borde de la pantalla:** notas con el formato de la app Notas, que se pueden sincronizar con el iPhone a través de ella; un bolsillo para tener archivos a la mano mientras los mueves, y el historial del portapapeles, que pega lo que elijas y se borra al salir.
- **Mac:** mantenerla despierta, esconder íconos de la barra de menús tras una flecha y bloquear el teclado para limpiarlo.
- **Limpiar:** cachés, archivos temporales, registros, restos de Xcode y carpetas de desarrollo como `node_modules`. Lo que las apps vuelven a crear se borra al momento: el espacio queda libre en dos clics. Cada grupo dice si se puede recuperar antes de que lo marques.
- **Organizar:** ordena archivos por tipo o proyectos por tecnología, y se puede deshacer. Descargas, Escritorio y Documentos también se ordenan desde la barra de menús.
- **Apps:** muestra cuáles gastan más memoria y las desinstala junto con sus restos.

**Conviene saber:** es gratis para uso personal y de código disponible: se puede leer y modificar, pero [no para uso comercial](https://github.com/sergionvte/Brisa/blob/main/LICENSE.md). La versión para descargar no está notarizada por Apple, así que macOS puede bloquearla en otras Mac. Algunas utilidades necesitan el permiso de Accesibilidad, las miniaturas de las ventanas, el de Grabación de pantalla, sincronizar las notas, permiso para usar la app Notas, y esconder íconos de la barra te pide elegir una carpeta de ajustes de macOS.

[Página web](https://sergionvte.github.io/Brisa/es/) · [Repositorio](https://github.com/sergionvte/Brisa/blob/main/README.es.md) · [Instalación](https://github.com/sergionvte/Brisa/blob/main/README.es.md#instalación) · [Cambios](https://github.com/sergionvte/Brisa/blob/main/CHANGELOG.md)

## En el navegador

No tienes que instalar nada. Funcionan en la computadora y en el teléfono, y lo que haces se queda en tu navegador.

### Tapiz

<img src="https://raw.githubusercontent.com/sergionvte/tapiz/main/cover.webp" width="640" alt="Seis fondos de Tapiz de distintos estilos">

Dibuja fondos de pantalla a la resolución exacta de tu teléfono, tableta, Mac o monitor.

- Cinco estilos: patrones, formas por capas, abstractos, degradados y tipografía.
- 35 paletas con versión oscura y clara, o tus propios colores, y texto con 20 tipografías.
- Guarda en PNG o WebP, o como fondo dinámico que cambia con el modo claro y oscuro de la Mac.

**Conviene saber:** Safari no puede guardar en WebP. Los favoritos no se sincronizan entre dispositivos.

[Abrir Tapiz](https://sergionvte.github.io/tapiz/) · [Repositorio](https://github.com/sergionvte/tapiz/blob/main/README.es.md)

### Silueta

<img src="https://raw.githubusercontent.com/sergionvte/silueta/main/cover.webp" width="640" alt="Una silueta recortada sobre un fondo geométrico">

Recorta a una persona, mascota u objeto de una foto y le pone fondo, marco, contorno y sombra. La foto nunca sale de tu dispositivo.

- Recorte automático, con un pincel para retocarlo.
- 17 estilos rápidos que se ven con tu propia foto, y fondos de Tapiz.
- 8 formas de marco, con la opción de que la cabeza sobresalga.
- PNG o JPG de hasta 2048 px.

**Conviene saber:** la primera vez descarga un modelo de 40 a 80 MB.

[Abrir Silueta](https://sergionvte.github.io/silueta/) · [Repositorio](https://github.com/sergionvte/silueta/blob/main/README.es.md)

### Avatar-pic

<img src="https://raw.githubusercontent.com/sergionvte/avatar-pic/main/docs/imagenes/avatares.png" width="640" alt="Ocho avatares a tinta en blanco y negro">

Dibuja avatares con líneas gruesas de tinta, pieza a pieza o al azar.

- Caras, peinados, barbas, lentes, sombreros y ropa, con 9 tipos de trazo.
- Un modo pixel art con piezas dibujadas a mano.
- Candados para conservar lo que te gusta mientras el azar cambia el resto.
- PNG de hasta 2048 px, con fondo transparente opcional, o SVG.

**Conviene saber:** el pixel art tiene menos piezas que el estilo a tinta.

[Abrir Avatar-pic](https://sergionvte.github.io/avatar-pic/) · [Repositorio](https://github.com/sergionvte/avatar-pic/blob/main/README.es.md)

### Mock

<img src="https://raw.githubusercontent.com/sergionvte/mock/main/docs/imagenes/plantillas.png" width="640" alt="Las dos plantillas de carrusel de Mock, con un iPhone en cada una">

Crea carruseles de Instagram y TikTok para recomendar apps de iPhone, con tus capturas en un iPhone 16 dibujado a escala.

- Llena los datos de la app desde la App Store.
- Dos plantillas y cuatro formatos, con flechas, círculos y anotaciones.
- Exporta imágenes de 1080 px: a Fotos en el iPhone, o en un .zip en la computadora.

**Conviene saber:** solo está en español.

[Abrir Mock](https://sergionvte.github.io/mock/) · [Repositorio](https://github.com/sergionvte/mock/blob/main/README.es.md)

## Para programar

### apigen

Convierte un archivo YAML en una API completa con FastAPI: modelos, rutas, migración de la base de datos, permisos, pruebas y documentación.

- Protegida desde el principio contra el OWASP API Top 10, con controles para SOC 2 e ISO 27701.
- Incluye inicio de sesión, cuentas, correo, tareas en segundo plano y límite de peticiones.
- Exportación y borrado de datos personales, y cifrado de los campos sensibles.

**Conviene saber:** los comandos y la documentación interna están en español.

[Repositorio](https://github.com/sergionvte/api-template/blob/main/README.es.md) · [Primeros pasos](https://github.com/sergionvte/api-template/blob/main/README.es.md#primeros-pasos)
