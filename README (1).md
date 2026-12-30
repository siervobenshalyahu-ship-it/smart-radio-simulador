# Chamos Smart Radio

Aplicación de radio para Android (y página web) con las emisoras de internet de Venezuela, Colombia y el mundo.

- **Escanear emisoras** como en una radio de las de antes: salta de emisora en emisora y te quedas con la que te guste.
- **Países**, **búsqueda por nombre** (en el país o en todo el mundo) y **favoritas** con la estrella.
- **Agregar una emisora que no sale:** pega su nombre y la dirección de su transmisión, y queda primera en la lista.
- **Sigue sonando con la pantalla apagada** (en la aplicación).
- **Radio FM del teléfono, sin internet:** el botón azul abre la aplicación de radio FM que trae tu celular.
  Solo funciona en teléfonos que traen el chip de radio, y desde la aplicación (no desde la página web).

## Archivos

- `index.html`: la aplicación. También es la página web (con Pages).
- `simulador.html`: el simulador de la radio con ESP32 (para armarla después).
- `.github/workflows/compilar-apk.yml`: compila la APK en los servidores de GitHub.

## Sacar la APK

1. Pestaña **Actions**, elige **Compilar APK** y toca **Run workflow**.
2. Al terminar (unos minutos), entra a esa ejecución y baja el archivo desde **Artifacts**.
   El `...-PRUEBA.apk` sirve para instalar y probar. La primera vez que la abras en Android 13 o más nuevo,
   acepta el permiso de avisos: así la radio puede seguir sonando con la pantalla apagada.

### APK final firmada (opcional)

Crea una clave una sola vez, por ejemplo en Termux:

```
pkg install openjdk-17
keytool -genkeypair -v -keystore clave.jks -alias radio -keyalg RSA -keysize 2048 -validity 10000
base64 -w0 clave.jks
```

En **Settings > Secrets and variables > Actions** crea estos secretos:
`KEYSTORE_BASE64` (lo que imprimió el último comando), `KEYSTORE_PASSWORD`, `KEY_ALIAS` y `KEY_PASSWORD`.
Guarda `clave.jks` en un lugar seguro y **nunca la subas al repositorio**: sin ella no podrás actualizar la app.

## Página web

En **Settings > Pages** elige `main` y `/ (root)`. La radio queda en `https://TU-USUARIO.github.io/smart-radio-simulador/`
y el simulador en `.../simulador.html`. En la web el navegador solo deja sonar emisoras seguras (https), así que salen menos.

## Sobre la radio FM

Android no tiene una forma estándar para que una aplicación controle el chip de radio FM: lo controla la aplicación que
instala el fabricante. Por eso Chamos Smart Radio no activa el chip por su cuenta: te muestra las aplicaciones de tu teléfono
cuyo nombre menciona "FM" o "radio" y abre la que elijas.

Las emisoras de internet vienen de [Radio Browser](https://www.radio-browser.info/), un directorio libre y comunitario.
