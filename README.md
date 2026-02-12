# Echo Campus – Sitio web y metadatos App Store

Este repositorio contiene:

- **Sitio web** para Support URL y Marketing URL de la app Echo Campus (App Store).
- **Metadatos** listos para copiar en App Store Connect.

## Contenido

| Archivo | Uso |
|--------|-----|
| `index.html` | Página principal: sobre la app, soporte, enlace a privacidad. |
| `privacy.html` | Política de privacidad. |
| `APP_STORE_METADATA.md` | Textos para App Store Connect: descripción, keywords, promotional text, copyright, notas para App Review. |

## URLs en App Store Connect

Después de activar **GitHub Pages** en este repo:

- **Support URL:** `https://321david123.github.io/Echo-Campus/`
- **Marketing URL:** `https://321david123.github.io/Echo-Campus/` (opcional)

## Cómo activar GitHub Pages

1. En GitHub: **Settings** → **Pages**.
2. **Source:** Deploy from a branch.
3. **Branch:** `main` (o `master`) → **/ (root)** → Save.
4. En unos minutos la URL estará activa.

## Cómo subir este contenido al repo

Si creaste el repo vacío y tienes estos archivos en tu máquina (por ejemplo en `Desktop/ECHO/Echo-Campus/`):

```bash
cd /Users/davidmartinez/Desktop/ECHO/Echo-Campus
git init
git remote add origin https://github.com/321david123/Echo-Campus.git
git add .
git commit -m "Add support site and App Store metadata"
git branch -M main
git push -u origin main
```

Si ya clonaste el repo en otra carpeta, copia `index.html`, `privacy.html`, `APP_STORE_METADATA.md` y este `README.md` dentro, luego:

```bash
git add .
git commit -m "Add support site and App Store metadata"
git push
```

---

Echo Campus – Tu campus, tu comunidad.
