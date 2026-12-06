# MANUAL ABREVIADO DE RUTEA

## ¿Qué es Rutea?

Se trata de un **programa de visualización de mapas online por medio de servicios WMS/WMTS, teselas XYZ, y edición de tracks**, con opciones de renderizado en **2D y 3D**.

Rutea utiliza y aprovecha el componente de visualización web de cada sistema: WebView2 en Windows, WebKitGTK en Linux y WKWebView en macOS. Esto permite que la aplicación sea ligera, al no incluir un navegador completo dentro del instalador. Está empaquetado con Neutralino 6.10.0 y se ejecuta en una ventana propia, como una aplicación de escritorio.

Puede instalarse o ser ejecutado en portable.

| Uso | Mejor opción |
|---|---|
| Guardar colecciones/tracks de forma fiable a largo plazo | Versión instalada (MSI en Windows, DEB en Linux, DMG en macOS) |
| Uso rápido sin instalar, en un equipo puntual | Portable, dejando siempre la carpeta en la misma ruta y abriéndola con Chrome/Edge. |

## ¿Qué hace?

- **Visionado** de **mapas** por medio de servicios de **teselas XYZ, WMS** y **WMTS**, tanto en 2D como en 3D. Tiene una fuente de mapas diversos precargados que puede ser ampliada por otros mapas que estime el usuario. **No incluye una función de descarga masiva de mapas para uso sin conexión.** El uso de cada fuente cartográfica está sujeto a las condiciones de su proveedor.
- **Visionado/análisis/creación/edición de tracks** en formato .gpx/.kml.
- **Exportación** de tracks creados a dichos formatos.
- Construcción de **proyectos de tracks**, admitiendo ser dibujados o procedentes de otros tracks, para guardarlos como tales.
- Construcción/almacenamiento de **colecciones de tracks**.
- Uso del **servicio de enrutamiento BRouter** para construir rutas, y las bibliotecas **Leaflet** para tratamiento de mapas y **MapLibre** para renderizar en 3D y otras menos conocidas.
- **Buscador** de lugares para “no gastar la rueda del ratón” acercándonos.
- **Incorporación** *ad libitum* de **capas WMS/WMTS**.
- Activación/desactivación de la **capa heatmap de Strava**.
- En 3D, visionado de **etiquetas** de **cumbres** de **OpenStreetMap**.
- Integración con **PeakFinder** para visualizar el horizonte de cumbres.

Uso intuitivo, con curva de aprendizaje ligera, creo, de la edición de tracks.

Espero que sea una herramienta útil para ser usada por quienes aman el aire libre y quieran planificar sus salidas o proyectos.

En la instalación en Windows, si SmartScreen está activado, saldrá un cuadro de aviso indicando “Windows protegió su PC”. Esto ocurre porque detecta que el software no está firmado (no confundir con virus; el software que se va a ejecutar en Windows se firma digitalmente, lo cual requiere un pago anual por ello). Basta con seguir adelante. Si alguien alberga alguna duda, puede subir el instalador a [virusscan.jotti.org](https://virusscan.jotti.org/)

## Requisitos mínimos / Instalación

**Windows:** Windows 10, versión 1709 o posterior / x64 y WebView2 Runtime. Instalación con el .msi y aceptar.

**Linux:** basados en Ubuntu 20.04 LTS - Debian 11 o posterior / amd64 y WebKitGTK. Seguir el instalador .deb.

Si se emplea Flatpak: (obviamente, hay que instalar Flatpak previamente)

1. Colocamos el archivo `rutea_1.0.0_x86_64.flatpak` en una carpeta, con el nombre que queramos.
2. Abrimos en terminal y escribimos este comando:

```bash
flatpak install --user ./rutea_1.0.0_x86_64.flatpak
flatpak run app.rutea.visor
```

(o desde el menú correspondiente)

**Portable:** hay que tener en cuenta qué navegador se emplea, para optimizar su uso (aconsejable basados en Chromium).

1. Extraer todo en carpeta.
2. Abrir el archivo `Rutea.html`
3. Podemos trabajar como queramos. Si creamos colecciones en portable, podemos exportarlas a un archivo .zip para luego tenerlas a mano.

La **persistencia fiable** de los tracks/colecciones ocurre cuando Rutea corre con un **origen estable**, por ejemplo, con instalación. En el **portable abierto como file://**, lo seguro para no perder nada es **exportar manualmente a archivos .zip colecciones o tracks**.

## ¿Cómo se usa?

Lo que viene a continuación es una mini guía, no una descripción completamente detallada (tal vez la haga más adelante).

Vamos de lo más sencillo a lo más complejo:

### 1. Selección de mapas y capas

No hay más que ir al icono ![](img/image1.png), *Capas y fuentes de mapas*, y seleccionar el mapa que queramos. Asimismo, es posible superponer diversas capas (“Sombreado del relieve”, “WebMarkedTrails”, “Strava-mapa de calor público”) al mapa seleccionado.

### 2. Capas WMS/WMTS

El usuario puede añadir los servicios WMS/WMTS que quiera para visualizar mapas georreferenciados en la web. Ejemplo con Topo Catalunya:

- Tipo de servicio: WMS
- URL: `https://geoserveis.icgc.cat/servei/catalunya/mapa-base/wms`
- Nombre de capa: topografic (por ejemplo)
- Etiqueta selector: Topo Catalunya (ICGC)

### 3. Buscador

Permite llevar a cabo una búsqueda general, de waypoint y tracks cargados en el mapa y en el equipo. No tiene mayor problema.

### 4. Cargar archivos

Abrimos *Archivos gpx/kml*, en Track (gpx/kml) elegimos el track o tracks que queramos cargar. Nos preguntará si queremos “Archivar en colecciones”. Aquí podemos decir si sí, cosa que aún no hemos visto, y damos a Guardar; si decimos no, lo guardamos tal cual sin pertenecer a una colección.

Tras esta acción, el track seleccionado pasará a estar en el *Árbol de tracks,* que es una zona de trabajo con el/los tracks que están ahí.

### 5. Crear Colecciones

En Archivos > Colecciones podemos crear tracks agrupados por la temática que queramos (por ejemplo, Alpes, Pirineos… como los quieras llamar). Las colecciones sirven para tener ordenados tus tracks y si, lo deseas, trabajar con ellos. Para ello, si tienes varios tracks en una colección, la despliegas, haces ![](img/image2.png) click en el track a trabajar y este pasa al *Árbol de tracks*. Es en este árbol donde puedes editarlo como quieras.

Para ello, 1. lo seleccionas en el Árbol o 2. colocas en el track en el mapa el cursor hasta que se destaque: clickas y se abren dos ventanas, una de su gráfico y otra que indica qué hacer con él. En esta última puedes elegir colores del track por pendiente, altitud, velocidad, o empezar a editar el track: 1. en modo simple, en esa propia ventana o 2. en modo profundo.

Gráfico y ventana de edición simple:

![](img/image3.png)

Gráfico de edición profunda

![](img/image4.png)

Que permite

![](img/image5.png)

O ver

![](img/image6.png)

O simplificar puntos

![](img/image7.png)

Para acabar la edición del track, damos a “Terminar edición”

![](img/image8.png)

Aquí está nuestro track editado, resaltado por pendiente

![](img/image9.png)

O en 3D, si queremos. El track en BTT por debajo del Eiger.

![](img/image10.png)

Desde el icono ![](img/image11.png) podemos manipular las diversas opciones para verlo en 3D. Este icono solo aparece si se selecciona el modo 3D.

Opción de cumbres OSM

![](img/image12.png)

Opción de panorama de cumbres con PeakFinder

![](img/image13.png)

### 6. Crear Proyectos

Como su propio nombre indica, sirve para ir creando proyectos con lo que nos haga falta: tracks enteros, tracks dibujados, trozos de tracks…

Lo primero es crear un Proyecto activo dando al botón “Nuevo”, ponerle un nombre y empezar a llevar tracks y/o dibujos de tracks. Todos estos elementos deben añadirse a *Tracks del proyecto* para que formen parte del mismo. Con ellos cargados, clickamos en uno y lo podemos editar.

Track cargado

![](img/image14.png)

Track activado para la edición

![](img/image15.png)

Si no acabamos de editar en el día un proyecto, podremos exportarlo a .json y seguiremos otro día con la labor.

![](img/image16.png)

Lo recuperamos importándolo de donde lo habíamos guardado.

Con ![](img/image17.png) podemos hacer clicks sobre pistas y senderos y dejar que BRouter haga su trabajo de rutear hasta el siguiente punto. Podemos elegir el modo de trazo y preferenciar un tipo de trazado.

Si hemos dibujado varios tracks, los tenemos separados y los queremos unir, en primer lugar, vamos alternando entre el Creador de tracks y el icono de Proyectos, y vamos añadiendo los tracks dibujados al proyecto activo. Podemos repetir este proceso hasta tener varios tracks y haberlos añadido al proyecto vigente.

Para unir los tracks dibujados, vamos al Creador y simplemente botoneamos el “Unir tracks”. Aparece la ventana ![](img/image18.png) clickamos los que queremos unir, y listo.

![](img/image19.png)

Para seleccionar puntos de tracks, en el Árbol de tracks seleccionamos nuestro objetivo ![](img/image20.png) Vamos a

![](img/image21.png)

Doble click izquierdo, recorremos el track con el ratón, click de final, se seleccionan los puntos y botón “Copiar” o Ctrl+C y pegar en el sitio oportuno.

![](img/image22.png)

Y así se tiene la posibilidad de ir creando tracks mediante copiados y pegados.

Acabamos ya esta mini guía que aborda lo que se puede hacer con Rutea, para no extendernos en exceso. Iréis aprendiendo otros trucos, atajos, etc. con el uso. A disfrutar por el monte.

## Análisis de archivos en virusscan.jotti.org

- `rutea_1.0.0_portable.zip` — https://virusscan.jotti.org/es-ES/filescanjob/dx8b56sdrb
- `Rutea-1.0.0.msi` — https://virusscan.jotti.org/es-ES/filescanjob/vwsmhik598
