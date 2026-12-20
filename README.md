<p align="center">
  <img src="logo.png" alt="Organizador de ROMs" width="160">
</p>

# Organizador de ROMs · iBied 🔥

App para consolas Android que ordena las ROMs de tu carpeta de descargas en las subcarpetas de `Roms`.

## Qué hace
Ordena **tus propias copias originales** en la subcarpeta de `Roms` que corresponde a cada consola. Si una carpeta no existe, la crea con el nombre correcto (`n3ds`, `switch`, `psp`, `ps2`, `psx`…); si ya la tienes, usa la tuya.

Primero escanea y te enseña la lista: **tú revisas y marcas** lo que quieres mover. Lo que no tiene claro (por ejemplo un `.nup`, que puede ser de Switch 1 o 2) lo pregunta o lo deja sin marcar.

**Comprimidos:** los juegos en `.zip`, `.rar`, `.7z` o `.tar` (también en partes, como `juego.7z.001` o `juego.part1.7z`) se descomprimen en su carpeta y el original se conserva, salvo que marques borrarlo. Los zips de arcade se dejan como están. Los que tienen contraseña no se pueden descomprimir.

**Juegos de PC:** detecta las carpetas completas de cada juego y las mueve (o descomprime) a `Roms/pc`.

**Ports de Android:** los APK de juegos (y `xapk`, `apks`, `apkm`) van a `ports android`, siempre sin marcar para que decidas. Si vienen en un comprimido (también `.rar` en varias partes) con sus datos, se descomprimen allí en su carpeta. Los APK que no son juegos no aparecen.

**Switch:** los updates y DLC de Switch 1 van aparte, en `switch/updates-dlc`.

**Crear carpetas:** crea la estructura de `Roms` en la memoria interna o en la microSD. Tú eliges en un menú qué consolas quieres.

## Novedades de la v1.9
- **Ports en comprimido:** un `.zip`, `.rar` o `.7z` (también en varias partes) con un APK y sus datos se descomprime en `ports android`, en su carpeta. Antes se movía sin descomprimir.
- **Partes que faltan:** si falta una parte o alguna está a medio bajar, la app lo dice («falta juego.part3.rar») y no lo mueve.
- **Juegos ya montados:** las carpetas con estructura de juego (`romfs`, `PS3_GAME`, `*_Data`…) se tratan enteras; ya no se sacan sus archivos sueltos.
- **Menos falsos positivos:** ignora carpetas de otras apps en Descargas (como `DroidDeckPorts`) y los APK que no son juegos.
- Arreglado descomprimir juegos en carpeta en Android 15 y 16.
## Novedades de la v1.8
- **Reglas propias:** escribe en la app líneas del tipo `.xyz = pc` o `zelda = switch` y mandan sobre la detección automática (para archivos sueltos).
- **«Qué ha hecho la app»:** botón *Registro* con tarjetas claras: qué se movió y adónde, y qué no y por qué. Se puede compartir si algo falla.
- **Avisos opcionales:** cuando hay juegos nuevos en Descargas, una notificación te lo dice. No mueve nada sin que lo pidas.
- **Compartir y «Abrir con»:** manda un archivo a la app desde otra y lo copia a Descargas y lo clasifica.
- **Deshacer:** el último movimiento se puede deshacer aunque hayas cerrado la app.
- Reconoce los `.md` de Mega Drive y comprueba el espacio libre al copiar entre la memoria interna y la microSD.

## Aviso
Aquí **no se comparten juegos ni archivos sensibles**: solo el APK para organizar tus copias.

## Instalación
1. Descarga [OrganizadorRoms.apk](https://github.com/iBied/organizador-roms/releases/latest/download/OrganizadorRoms.apk).
2. Instálalo y permite el acceso a todos los archivos.

A partir de ahí la app avisa sola cuando hay una versión nueva.

▶ [Suscríbete a iBied en YouTube](https://www.youtube.com/@iBied?sub_confirmation=1)
