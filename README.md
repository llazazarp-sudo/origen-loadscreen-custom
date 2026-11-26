# Origen Loading Screen + Qbox HUD — FOCUS2

**Free community customization · Adaptación comunitaria gratuita**

[Download the complete resource / Descargar recurso completo](https://github.com/llazazarp-sudo/origen-loadscreen-custom/releases/download/v0.1.0/origen_loadscreen.zip) · [Releases](https://github.com/llazazarp-sudo/origen-loadscreen-custom/releases)

> Download **origen_loadscreen.zip** from Releases. The automatic **Source code** archive contains repository documentation, not the installable resource. The release ZIP includes the resource's plain-text source and assets.
>
> Descarga **origen_loadscreen.zip** desde Releases. El archivo automático **Source code** contiene la documentación del repositorio, no el recurso instalable. El ZIP de la versión incluye el código fuente y los archivos del recurso.

## English

A community customization of Origen Loading Screen with a configurable background gallery and an integrated Qbox HUD. This release keeps the FOCUS2 loading/focus fixes and the audio-with-images correction.

### Features
- Fixed background, image slideshow, or original video mode.
- Original audio player stays active while image backgrounds are displayed.
- In-game background selection with `/fondos`, with local/KVP preferences.
- HUD for health, armour, hunger, thirst, voice, ID, location and vehicles.
- HUD settings with `/hud`, using ox_lib.
- One resource: `origen_loadscreen`.

### Installation
1. Back up your current resource/configuration.
2. Extract the `origen_loadscreen` folder into your server's resources directory.
3. Start `ox_lib` and `qbx_core` before this resource.
4. Start the resource once, either directly or through your existing resource group:

```cfg
ensure origen_loadscreen
```

Configure your own name, logo and media in `config.js`; HUD options are in `hud_config.lua`. The public package uses neutral branding. Do not run previous copies of the same custom HUD alongside it. If another HUD is enabled, configure overlaps instead of disabling unrelated gameplay resources blindly.

If audio is muted, click the audio button on the loading screen. Browser autoplay restrictions may require a click.

### Scope and testing
This is **not** an inventory replacement or a global ox_lib reskin. Weapon ammunition/reload UI is not included. Dependencies are installed separately. Interface/media flows and focus handling were tested locally with browser and simulated FiveM natives; compatibility with every server setup is not guaranteed.

### Optional support
The download is free. No payment or donation is required.

[Buy me a coffee](https://paypal.me/ECebollero)

---

## Español

Adaptación comunitaria de Origen Loading Screen con galería de fondos configurable y HUD integrado para Qbox. Mantiene las correcciones de carga/foco de FOCUS2 y la corrección de audio con imágenes.

### Funciones
- Fondo fijo, rotación de imágenes o modo vídeo original.
- El reproductor de audio sigue activo mientras se muestran imágenes.
- Selección de fondos con `/fondos` y preferencias locales/KVP.
- HUD de vida, chaleco, hambre, sed, voz, ID, ubicación y vehículo.
- Ajustes con `/hud`, utilizando ox_lib.
- Un único recurso: `origen_loadscreen`.

### Instalación
1. Guarda una copia de tu recurso/configuración actual.
2. Extrae `origen_loadscreen` dentro de la carpeta de recursos del servidor.
3. Inicia `ox_lib` y `qbx_core` antes de este recurso.
4. Arráncalo una sola vez, con la línea de arriba o mediante tu grupo de recursos existente.

Configura tu nombre, logo y medios en `config.js`; los ajustes del HUD están en `hud_config.lua`. El paquete público utiliza textos y un logo genéricos. No ejecutes copias antiguas del mismo HUD a la vez. Si tienes otro HUD, revisa los solapamientos; no desactives recursos de juego ajenos a ciegas.

Si el audio está silenciado, pulsa el botón de sonido durante la carga. El navegador puede necesitar un clic para permitir su reproducción.

### Alcance y pruebas
**No** sustituye el inventario ni cambia todas las interfaces de ox_lib. No incluye indicador de munición/recarga. Las dependencias se instalan aparte. Se probaron flujos de interfaz/audio y gestión del foco en navegador y con natives simulados; no se garantiza compatibilidad con todas las configuraciones.

### Apoyo opcional
La descarga es gratuita. No hace falta pagar ni donar para utilizarla.

[Invítame un café](https://paypal.me/ECebollero)

## Credits / Créditos

- Base loading screen: **Origen Network**. Original credits are retained.
- Qbox and ox_lib are separate projects/dependencies with their own terms.
- GTA VI background imagery and other third-party media retain their respective owners' rights; they are not claimed as original artwork of this customization.
- Unofficial community customization; not an official Origen, Rockstar Games or Cfx.re product.

See [UPSTREAM_NOTICES.md](UPSTREAM_NOTICES.md). This project does not apply a new blanket license to upstream code or third-party media.
