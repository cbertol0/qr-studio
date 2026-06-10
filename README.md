# QR·STUDIO

Generador de códigos QR personalizable — sin servidor, sin vencimiento, sin rastreo.

![QR Studio](.github/preview.png)

## ✦ Características

- **Sin vencimiento** — el QR es la imagen en sí, no un enlace de redirección
- **100% local** — el código se genera en tu navegador, ningún dato sale a internet
- **Alta resolución** — exportá PNG de hasta 4096×4096 px para impresión
- **Múltiples tipos de contenido**: URL, texto libre, email (con asunto y cuerpo), Wi-Fi
- **Personalización completa**: colores, nivel de corrección de errores, margen
- **Descarga directa** o copiar al portapapeles
- **Atajo de teclado**: Ctrl/Cmd+S para descargar

## ↗ Demo en vivo

[cbertol0.github.io/qr-studio](https://cbertol0.github.io/qr-studio) *(reemplazá con tu URL real)*

## 🚀 Instalación en GitHub Pages

1. **Clonar o forkear** este repositorio
2. Ir a **Settings → Pages**
3. En *Source*, seleccionar **main branch / root (/)** y guardar
4. El sitio queda en `https://<tu-usuario>.github.io/<nombre-del-repo>`

No requiere build ni dependencias — todo el procesamiento es del lado del cliente.

## 🗂 Estructura

```
qr-studio/
└── index.html   ← todo el sitio (HTML + CSS + JS en un solo archivo)
```

## 📦 Dependencia externa

La única librería externa es **qrcode.js v1.5.3** cargada desde jsDelivr CDN:

```
https://cdn.jsdelivr.net/npm/qrcode@1.5.3/build/qrcode.min.js
```

Para uso completamente offline, podés descargar ese archivo y servirlo localmente.

## 🖨 Recomendaciones para impresión

| Uso | Tamaño mínimo recomendado | Nivel EC |
|---|---|---|
| Folletos / flyers A5-A4 | 1024 px | M |
| Carteles / banners | 2048 px | Q |
| Con logo superpuesto | 2048-4096 px | H |

El quiet zone (margen blanco) es obligatorio para que los lectores detecten el QR correctamente. Usá al menos el margen "Normal".

## 📄 Licencia

[Creative Commons BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)  
© Claudio Bertolin — Rosario, Argentina
