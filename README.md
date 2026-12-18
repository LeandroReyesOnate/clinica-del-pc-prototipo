# Clínica del PC - Prototipo

Prototipo web desarrollado con **React + Vite + Tailwind CSS**. Incluye registro e inicio de sesión de clientes con persistencia en `localStorage` y bloqueo automático tras 5 intentos fallidos (con aviso y teléfono de soporte `+56988622549`).

## Ejecutar en tu computador

```bash
npm install
npm run dev
```

## Publicar en GitHub Pages

1. Sube **todos** estos archivos a la raíz de tu repositorio en GitHub (sin `node_modules/`), incluyendo `.github/workflows/deploy.yml`.
2. En tu repositorio de GitHub, ve a **Settings → Pages**.
3. En **Build and deployment → Source**, elige **GitHub Actions**.
4. Cada push a `main` o `master` compilará automáticamente la carpeta `dist/` y la publicará como página web.
5. Si quieres ejecutarlo manualmente, ve a la pestaña **Actions → Deploy Vite app to GitHub Pages → Run workflow**.

## Datos de prueba

- **Órdenes precargadas:** `21044735-0` (María González, Orden #1024) y `19123456-7` (Juan Pérez, Orden #1025).
- **Portal de Clientes:** primero regístrate en la pestaña **Registrarse** con Nombre, RUT y Correo.
- **Acceso Técnico:** `l.reyes1` / `1234`.
- **Acceso Admin/Docente:** `pesce` o `usuario` / `1234`.
- **Reiniciar cuentas/bloqueos en navegador (F12 → Consola):**
  ```js
  localStorage.removeItem('clinica_clientes_registrados')
  ```
