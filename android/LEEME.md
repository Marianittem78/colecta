# Colecta — proyecto Android (Trusted Web Activity)

Proyecto Bubblewrap que empaqueta `https://marianittem78.github.io/colecta/`
como app Android (`io.github.marianittem78.colecta`) y se distribuye por
sideload como `Colecta.apk`.

## Origen de este proyecto

El proyecto original no estaba en ningún repositorio, aunque sí existía en una
carpeta local fuera de control de versiones. Esta copia fue **reconstruida a
partir del APK 1.0.3 distribuido**, combinando dos fuentes:

- `manifest.webmanifest` del sitio, de donde Bubblewrap deriva nombre, colores,
  íconos, `start_url`, `display`, orientación y `share_target`.
- El `AndroidManifest.xml` y `resources.arsc` del propio APK, de donde se
  recuperaron los valores específicos de Android (`packageId`, colores de barras,
  `fallbackType`, `splashScreenFadeOutDuration`, `enableNotifications`, etc.).

La reconstrucción se validó comparando el APK generado contra el 1.0.3: todos los
recursos TWA (`launchUrl`, `hostName`, `assetStatements`, `shareTarget`,
`providerAuthority`, colores, splash) coinciden exactamente, y los PNG de
`ic_launcher`, `ic_maskable` y `splash` son byte a byte idénticos.

Después se comparó además contra el `twa-manifest.json` del proyecto original:
coincide campo por campo, salvo los tres cambios buscados (`appVersionCode`,
`appVersion`, `minSdkVersion`).

## Requisitos

- JDK 17 (Bubblewrap exige exactamente 17, no 21).
- Android SDK con `build-tools;36.1.0` y `platforms;android-36`.
- `local.properties` con `sdk.dir=<ruta-del-sdk>` (no se commitea).

## Compilar

```bash
./gradlew assembleRelease
```

Produce `app/build/outputs/apk/release/app-release-unsigned.apk`, **sin firmar**.
El proyecto no tiene `signingConfigs`: la firma es un paso aparte, a propósito.

## Firmar (paso crítico)

Hay que firmar con **la misma clave de siempre**. Si cambia la firma se rompe la
verificación de Digital Asset Links y la app deja de abrir en modo TWA: empieza a
mostrar la barra de Chrome.

La huella que está publicada en
`https://marianittem78.github.io/.well-known/assetlinks.json` es:

```
6E:C9:7A:CB:07:05:2E:C9:5B:1D:1F:8E:3A:26:BA:DA:2B:74:A1:01:04:E2:46:2F:9B:75:4D:D7:E7:83:5A:9A
```

El certificado es `CN=Colecta, OU=App, O=Colecta, C=AR`, válido hasta 2081.

```bash
zipalign -v -p 4 \
  app/build/outputs/apk/release/app-release-unsigned.apk \
  Colecta-aligned.apk
```

```bash
apksigner sign --ks <tu-keystore> --ks-key-alias <tu-alias> --out Colecta.apk Colecta-aligned.apk
```

Y después **verificar que la huella no cambió**, antes de publicar nada:

```bash
apksigner verify --print-certs Colecta.apk | grep -i SHA-256
```

Ese valor tiene que ser idéntico al de `assetlinks.json` de arriba.

### Sobre el alias y el keystore

El alias de la clave es **`colecta`**, confirmado contra el `twa-manifest.json`
del proyecto original. (También se podía deducir del APK: contiene
`META-INF/COLECTA.RSA`, y jarsigner nombra ese archivo según el alias.)

`signingKey.path` dice `./signing.keystore`, una ruta relativa **a propósito**: el
keystore vive en una carpeta local fuera del repositorio, y este repositorio es
público, así que la ruta real no se registra acá. Apuntá `path` al archivo real
antes de usar `bubblewrap build`, o pasá el keystore por línea de comandos a
`apksigner`.

El keystore no está acá y no debe commitearse: `.gitignore` ya excluye
`*.keystore`, `*.jks` y `keystore.properties`.

### Sobre los esquemas de firma

El APK 1.0.3 estaba firmado con v1 (JAR) + v2 + v3. Como ahora `minSdkVersion` es
24, `apksigner` omite v1 por defecto, y eso es correcto: v1 sólo hace falta para
Android anterior a 7.0. La verificación de Digital Asset Links usa el certificado
de firma, que v2/v3 expone igual.

## Publicar

1. Reemplazar `Colecta.apk` en la raíz del repo `Marianittem78/Marianittem78.github.io`.
2. Actualizar el número de versión en `descargar.html` de ese repo
   (`<span id="version">…</span>`).
3. Reemplazar `descargas/Colecta.apk` en este repo, para que las dos copias
   queden iguales.
4. Verificar en un dispositivo que la app abre **sin la barra de Chrome**. Eso es
   lo que confirma que assetlinks sigue validando.

## Versión actual

`versionCode 5`, `versionName 1.0.4`, `minSdkVersion 24`.

El salto de `androidbrowserhelper` 2.6.2 → 2.8.0 subió el mínimo de Android 5.0
(API 21) a Android 7.0 (API 24): la 2.7.0 lo llevó a 23 y la 2.7.4 a 24. Los
dispositivos con Android 5.x y 6.x ya no pueden instalar el APK.

La versión de `androidbrowserhelper` no se edita a mano: la inyecta la plantilla
de Bubblewrap (`FeatureManager`), así que depende de la versión del CLI con la que
se regenere el proyecto. Este proyecto se generó con `@bubblewrap/cli` 1.28.1,
que fija 2.8.0.
