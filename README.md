# Smart Radio Simulador

Simulador de la **Radio Chamos**: una radio de internet con ESP32 que escanea emisoras por país
(Venezuela, Colombia, Ecuador...) y suena por un bafle o minicomponente viejo.

Con este simulador pruebas la radio **antes de armarla**: la pantalla de 4 líneas, los 4 botones
(anterior, siguiente, escanear, país), el volumen, el escaneo automático, el menú de WiFi
(la red `RadioChamos`) y los casos de fallo (sin internet, WiFi caído, emisora que no suena).

Copia el comportamiento del programa `radio_chamos.ino` (C++ para el Arduino IDE).

## Usarlo en la web

1. Entra a **Settings > Pages**.
2. En **Branch** elige `main` y la carpeta `/ (root)`, y guarda.
3. En un par de minutos queda en `https://TU-USUARIO.github.io/smart-radio-simulador/`.

En la web (https), el navegador solo deja sonar emisoras seguras (https), así que el simulador prueba
las emisoras http por https y algunas no suenan. En la APK y en la placa suenan todas.
Para ver cómo se comporta la pantalla sin internet, abre la página con `#demo` al final de la dirección.

## Sacar la APK

1. Pestaña **Actions**, elige **Compilar APK** y toca **Run workflow**.
2. Al terminar (unos minutos), entra a esa ejecución y baja el archivo desde **Artifacts**.
   El `...-PRUEBA.apk` sirve para instalar y probar.

### APK final firmada (opcional)

Crea una clave una sola vez, por ejemplo en Termux:

```
pkg install openjdk-17
keytool -genkeypair -v -keystore clave.jks -alias simulador -keyalg RSA -keysize 2048 -validity 10000
base64 -w0 clave.jks
```

En **Settings > Secrets and variables > Actions** crea estos secretos:
`KEYSTORE_BASE64` (lo que imprimió el último comando), `KEYSTORE_PASSWORD`, `KEY_ALIAS` y `KEY_PASSWORD`.
Guarda `clave.jks` en un lugar seguro y **nunca la subas al repositorio**: sin ella no podrás actualizar la app.

## Qué simula y qué no

- Simula la lógica del programa: filtro de emisoras (solo MP3 y http en una placa sin PSRAM),
  escaneo, tiempos de espera, menú de WiFi y borrado de la red guardada.
- No simula el sonido de la placa (PCM5102A), la pantalla real ni el consumo de memoria del ESP32.
- Las emisoras vienen de [Radio Browser](https://www.radio-browser.info/), un directorio libre y comunitario.
