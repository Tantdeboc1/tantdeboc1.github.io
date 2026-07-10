# tantdeboc1.github.io

Sitio de usuario de GitHub Pages. Existe para UNA cosa: servir los
**Digital Asset Links** en la raíz del dominio, que es lo que Google Play
usa para verificar que la app Android (TWA) y la web
[HanyuPath](https://tantdeboc1.github.io/aprende-chino/) son del mismo dueño.

```
https://tantdeboc1.github.io/.well-known/assetlinks.json
```

La app vive en su propio repo (`aprende-chino`); este repo no se toca salvo
para actualizar `assetlinks.json`.

## Cómo rellenar assetlinks.json

El archivo tiene dos marcadores pendientes:

1. **`PENDIENTE_PACKAGE_ID`** → el id del paquete Android que elijas al
   generar el TWA con PWABuilder (p. ej. `io.github.tantdeboc1.hanyupath`).
2. **`PENDIENTE_HUELLA_SHA256_DE_PLAY`** → la huella SHA-256 del certificado
   con el que **Google Play firma** la app. OJO: con Play App Signing NO es
   la clave que genera PWABuilder, sino la de Google. Se copia de:
   **Play Console → tu app → Configuración → Integridad de la app →
   Certificado de la clave de firma de apps → Huella SHA-256**
   (disponible tras subir el primer .aab, aunque sea a pista interna).

   Formato: hex con dos puntos, p. ej.
   `AA:BB:CC:...` — se pega tal cual dentro de las comillas.

Si quieres que la app instalada en local (firmada con tu clave de subida)
también verifique, añade una segunda huella al array
`sha256_cert_fingerprints` con la SHA-256 de la clave de subida.

## Notas

- `.nojekyll` es obligatorio: sin él, GitHub Pages (Jekyll) ignora las
  carpetas que empiezan por punto y `/.well-known/` no se serviría.
- `index.html` solo redirige la raíz del dominio a la app.
- Verificación rápida tras cada cambio:
  <https://tantdeboc1.github.io/.well-known/assetlinks.json> debe responder
  el JSON, y la herramienta oficial de Google
  ([Statement List Generator/Tester](https://developers.google.com/digital-asset-links/tools/generator))
  debe dar verde con el package id y la huella.
