# Crimson.Hov — Descargas oficiales

Este repositorio contiene **únicamente los instaladores oficiales de Crimson.Hov**.
El código fuente de la aplicación **no es público** y no se distribuye aquí.

## Descargar

Ve a la pestaña **[Releases](../../releases/latest)** y elige el instalador que necesites (Windows x64):

| Archivo | Edición | Tipo |
| --- | --- | --- |
| `Crimson.Hov_<versión>_x64-setup.exe` | Comercial (`Crimson.Hov`) | Instalador recomendado (NSIS) |
| `Crimson.Hov_<versión>_x64_en-US.msi` | Comercial (`Crimson.Hov`) | Instalador MSI alternativo |
| `Crimson.Hov.Paste_<versión>_x64-setup.exe` | Paste (`Crimson.Hov.Paste`) | Instalador NSIS |
| `Crimson.Hov.Paste_<versión>_x64_en-US.msi` | Paste (`Crimson.Hov.Paste`) | Instalador MSI alternativo |

- **Comercial** es la edición normal de Crimson.Hov.
- **Paste** es la edición que permite seleccionar/copiar/pegar texto libremente en toda la interfaz; usa su propia carpeta de datos y credenciales y puede instalarse junto a la comercial.
- Cada release incluye `SHA256SUMS.txt` con el hash SHA-256 de los instaladores para comprobar la descarga.

## Requisitos

- Windows 10 u 11 de 64 bits con **WebView2**.
- Crimson.Hov se ejecuta **como administrador**: Windows mostrará el aviso de UAC al abrir la aplicación.
- Para vincular la **cuenta principal (broadcaster) de Twitch**, la cuenta debe estar autorizada en la lista firmada incluida en el programa. La cuenta del bot y Kick no están restringidas por esa lista.

## Verificar la descarga (opcional)

En PowerShell, dentro de la carpeta donde descargaste el instalador:

```powershell
Get-FileHash -Algorithm SHA256 .\Crimson.Hov_0.99.2_x64-setup.exe
```

El resultado debe coincidir con la línea correspondiente de `SHA256SUMS.txt` del release.

## Notas

- En este repositorio solo hay este README y los instaladores de cada release. Los archivos "Source code" que GitHub genera automáticamente para cada tag contienen únicamente este README, no el código de Crimson.Hov.
- Crimson.Hov © 2026 Hovilden. Todos los derechos reservados. No se autoriza el uso de inteligencia artificial para replicar, reescribir ni extraer el programa; ver `DECLARACION_IA.md` y `LICENSE.txt` incluidos con la aplicación.
