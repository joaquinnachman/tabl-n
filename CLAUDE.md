# Tablón — repo de descargas

Repo **público**. Solo tiene los APK y `version.json`, que es lo que consulta la app para actualizarse. **Acá no hay código**: está en el repo privado `joaquinnachman/tabl-n-codigo`, con su `CLAUDE.md` (cómo se compila, firma y publica) y su `PENDIENTES.md`. Leer eso antes de tocar nada.

Hablarle a Joaquín en español rioplatense, simple y sin tecnicismos.

## Qué hay

- `Tablon.apk`: copia de la última versión. Es el link fijo que se comparte.
- `apk/Tablon-X.Y.Z.apk`: una por versión, siempre con nombre nuevo.
- `version.json`: lo que lee la app. **Tocarlo es publicar**: con un `code` mayor, a todos les aparece la actualización.

## Compilar y firmar

No se hace acá. El APK se arma y firma en `tabl-n-codigo`. Huella SHA-256 del certificado, que tiene que ser siempre la misma:
`6ebd8014f1c2e9eba56dde02017779a257833d67006656a32d91aa5da5025945`

## Publicar

1. Verificar la huella del APK nuevo: `apksigner verify --print-certs Tablon-X.Y.Z.apk`.
2. Copiarlo a `apk/Tablon-X.Y.Z.apk` y a `Tablon.apk`.
3. Actualizar `version.json`: `code`, `name`, `force`, `url`, `page`, `size`, `sha256` y `notes`. Dejar `pmver` como está.
4. Commit y push a `main`. A los minutos, comprobar que `version.json` y los dos APK bajen bien y con el SHA-256 correcto.

## Reglas

- Nunca subir código, claves ni contraseñas.
- Nunca pisar un APK ya publicado: el CDN lo guarda y el SHA-256 no coincide.
- `code` siempre mayor que el anterior.
