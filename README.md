# Playwright + POM + CI (Workshop)

Este repositorio demuestra buenas prácticas con Playwright usando el patrón Page Object Model (POM) y un pipeline CI con GitHub Actions.

Getting started

1. Instalar dependencias:

```bash
npm install
```

2. Instalar navegadores de Playwright:

```bash
npm run install-browsers
```

3. Ejecutar tests (local):

```bash
npm test
```

4. Ejecutar tests en modo CI (output compacto):

```bash
npm run test:ci
```

Repositorio incluye:
- `pages/` POM classes (`LoginPage`, `ProductsPage`).
- `tests/` tests usando las páginas.
- `.github/workflows/ci.yml` workflow para ejecutar tests y subir el reporte HTML como artifact.

Buenas prácticas implementadas:
- Tests independientes y reproducibles.
- POM para centralizar selectores y acciones.
- CI ejecuta en `ubuntu-latest` y sube reporte HTML.
