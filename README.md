# ANATOGROK · Plataforma de Simuladores

Sitio estático (HTML + CSS + JS en un solo `index.html`) con 4 botones que abren cada simulador en una ventana:

- SIMULADOR EC1 → https://anatomicec1.blogspot.com
- SIMULADOR EC2 → https://anatomicec2.blogspot.com
- SIMULADOR EC3 → https://anatomicec3.blogspot.com
- SIMULADOR EC4 → https://anatomicec4.blogspot.com

## Subir a GitHub

```bash
git init
git add .
git commit -m "ANATOGROK plataforma"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/anatogrok.git
git push -u origin main
```

## Conectar con Vercel

1. En https://vercel.com → **Add New… → Project** → importa el repositorio.
2. Framework Preset: **Other**. No necesita Build Command ni Output Directory.
3. **Deploy**. Cada `git push` actualizará el sitio automáticamente.

## Editar enlaces

Los enlaces están en el arreglo `SIMS` dentro de `index.html`.
