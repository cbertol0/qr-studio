# QR.STUDIO

Generador de codigos QR personalizable, local y sin vencimiento.

QR.STUDIO permite crear codigos QR para URL, texto libre, email y redes Wi-Fi directamente en el navegador. No usa servidor, no guarda datos y no genera enlaces intermedios: el QR descargado es una imagen estatica que no vence.

## Caracteristicas

- Generacion 100% local en el navegador.
- Codigos QR sin vencimiento ni redirecciones.
- Tipos de contenido: URL, texto, email y Wi-Fi.
- Exportacion PNG en alta resolucion, hasta 4096 x 4096 px.
- Exportacion SVG vectorial, ideal para imprenta.
- Logo propio en el centro del QR (PNG, JPG, SVG o WebP), con correccion H automatica.
- Combinaciones de color rapidas.
- Avisos de escaneabilidad: poco contraste, QR invertido, sin margen, demasiado contenido.
- Validacion de URL y email.
- Wi-Fi con opcion de red oculta.
- Copia de imagen al portapapeles (1024 px) cuando el navegador lo permite.
- Hoja A4 para imprimir: titulo en Raleway, QR al 30-50% del alto de la hoja, leyenda "Con puntaje" / "Sin puntaje" (o texto propio) con icono, y dos logos al pie.
- Exportacion de la hoja A4 en PDF (300 dpi) e impresion directa.
- Correccion de errores configurable: L, M, Q y H.
- Margen configurable para quiet zone.
- Colores personalizables para QR y fondo.
- Estilos decorativos mediante `qr-code-styling`:
  - puntos clasicos, redondeados, dots, classy, classy redondeado y extra redondeado;
  - esquinas cuadradas, redondeadas o circulares;
  - centro de esquinas cuadrado o circular;
  - degradado lineal o radial.
- Atajo `Ctrl+S` / `Cmd+S` para descargar.

## Demo

Cuando GitHub Pages este activo, el sitio queda disponible en:

```text
https://cbertol0.github.io/qr-studio/
```

## Instalacion en GitHub Pages

1. Subi los archivos del proyecto al branch `main`.
2. En GitHub, entra a **Settings > Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**.
4. En **Branch**, elegi `main` y carpeta `/ (root)`.
5. Guarda los cambios.

No requiere build, npm, backend ni base de datos.

## Archivos necesarios

La version actual necesita estos archivos en la raiz del repositorio:

```text
qr-studio/
|-- index.html
|-- qr-code-styling.js
|-- jspdf.umd.min.js
`-- README.md
```

`qr-code-styling.js` y `jspdf.umd.min.js` (jsPDF 2.5.1, para el PDF de la hoja A4) estan incluidos localmente para que el generador no dependa de un CDN externo.

## Dependencia principal

El renderizado avanzado de QR usa:

```text
qr-code-styling 1.9.2
https://github.com/kozakdenys/qr-code-styling
```

La libreria se distribuye en este repo como archivo local:

```text
./qr-code-styling.js
```

## Recomendaciones para impresion

| Uso | Tamano minimo recomendado | Nivel EC |
|---|---:|---|
| Folletos / flyers A5-A4 | 1024 px | M |
| Carteles / banners | 2048 px | Q |
| QR con estilos decorativos marcados | 2048 px | Q |
| QR con alto contraste o uso critico | 2048-4096 px | H |

Mantene suficiente contraste entre el QR y el fondo. El margen o quiet zone es importante para que los lectores detecten el codigo correctamente.

## Notas de escaneabilidad

Los estilos decorativos pueden reducir la tolerancia de algunos lectores si se combinan con bajo contraste, poco margen o demasiado contenido. Para piezas impresas, conviene probar el QR con varios telefonos antes de mandar a imprimir.

## Licencia

[Creative Commons BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)

Copyright Claudio Bertolin - Rosario, Argentina
