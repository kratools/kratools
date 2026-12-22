# KRATOOLS - Página Oficial para GitHub Pages

Sitio web estático de la marca **KRATOOLS** (herramientas forjadas peruanas) para cumplir con el inciso g) de bases de licitación SEACE: ficha técnica comercial elaborada por el fabricante + link/QR de página oficial para verificación.

---

## 📋 Estructura del proyecto

```
kratools-site/
├── index.html          # Página principal
├── style.css           # Estilos CSS
├── fichas/             # Carpeta para PDFs de fichas técnicas
│   ├── KR-MC-680.pdf
│   ├── KR-CP-30P.pdf
│   ├── KR-CD-30.pdf
│   └── KR-HB-90.pdf
└── README.md           # Este archivo
```

---

## 🚀 Pasos para subir a GitHub Pages

### 1. Crear repositorio en GitHub
1. Entra a [github.com](https://github.com) e inicia sesión
2. Click en **"New repository"** (botón verde)
3. Nombre: `kratools` (o el que prefieras)
4. **Público** (obligatorio para GitHub Pages gratis)
5. **NO** marques "Add a README file" (ya tienes uno)
6. Click **"Create repository"**

### 2. Subir los archivos (opción A: línea de comandos)
```bash
# En la carpeta kratools-site
cd kratools-site

# Inicializar git
git init
git add .
git commit -m "Initial commit: KRATOOLS sitio oficial"

# Conectar con tu repositorio (cambia TU-USUARIO por tu usuario de GitHub)
git branch -M main
git remote add origin https://github.com/TU-USUARIO/kratools.git
git push -u origin main
```

### 3. Subir los archivos (opción B: arrastrar en web)
1. En tu repositorio vacío, click **"uploading an existing file"**
2. Arrastra **todos los archivos** (index.html, style.css, carpeta fichas/, README.md)
3. Commit: "Initial commit"
4. Click **"Commit changes"**

### 4. Activar GitHub Pages
1. En tu repositorio, ve a **Settings** (pestaña arriba a la derecha)
2. Menú lateral: **Pages** (bajo "Code and automation")
3. **Source**: "Deploy from a branch"
4. **Branch**: `main` / `/ (root)`
5. Click **Save**
6. Espera 1-2 minutos → te dará la URL: `https://TU-USUARIO.github.io/kratools/`

### 5. Verificar que funciona
- Entra a tu URL: `https://TU-USUARIO.github.io/kratools/`
- Debe cargar la página con logo KRATOOLS, info legal, 4 productos y sección documentos
- Click en "Ver Ficha Técnica PDF" → debe abrir el PDF (si ya subiste los PDFs)

---

## 📄 Generar las fichas técnicas PDF

**El fabricante CASCO debe elaborar las 4 fichas técnicas** (requisito de bases: "elaborada por el fabricante").

Cada ficha debe contener:
- Datos del fabricante: CASCO - Taller de forja, Las Malvinas, Lima, Perú
- Especificaciones exactas de la tabla de cada producto
- Logo/marca KRATOOLS
- Fecha y firma/responsable de CASCO

**Nombres de archivo exactos (respetar mayúsculas):**
- `KR-MC-680.pdf`
- `KR-CP-30P.pdf`
- `KR-CD-30.pdf`
- `KR-HB-90.pdf`

**Subir a la carpeta `fichas/`:**
1. En GitHub, entra a la carpeta `fichas` (o créala: "Add file" → "Create new file" → nombre `fichas/.gitkeep`)
2. "Add file" → "Upload files"
3. Arrastra los 4 PDFs
4. Commit

---

## 📱 Generar códigos QR para cada ficha

### Opción 1: Generador online (rápido)
1. Entra a: [qr-code-generator.com](https://www.qr-code-generator.com/) o [goqr.me](https://goqr.me/)
2. Tipo: **URL**
3. Pega el link directo al PDF en tu GitHub Pages:
   ```
   https://TU-USUARIO.github.io/kratools/fichas/KR-MC-680.pdf
   ```
   (cambia `TU-USUARIO` por tu usuario real)
4. Genera y descarga PNG/SVG
5. Repite para los 4 modelos

### Opción 2: Línea de comandos (si tienes Python)
```bash
pip install qrcode[pil]

# Generar los 4 QR
qrcode "https://TU-USUARIO.github.io/kratools/fichas/KR-MC-680.pdf" --output KR-MC-680-qr.png
qrcode "https://TU-USUARIO.github.io/kratools/fichas/KR-CP-30P.pdf" --output KR-CP-30P-qr.png
qrcode "https://TU-USUARIO.github.io/kratools/fichas/KR-CD-30.pdf" --output KR-CD-30-qr.png
qrcode "https://TU-USUARIO.github.io/kratools/fichas/KR-HB-90.pdf" --output KR-HB-90-qr.png
```

### Opción 3: Google Charts API (sin instalar nada)
En el navegador, abre estas URLs y guarda la imagen:
```
https://chart.googleapis.com/chart?chs=200x200&cht=qr&chl=https://TU-USUARIO.github.io/kratools/fichas/KR-MC-680.pdf
https://chart.googleapis.com/chart?chs=200x200&cht=qr&chl=https://TU-USUARIO.github.io/kratools/fichas/KR-CP-30P.pdf
https://chart.googleapis.com/chart?chs=200x200&cht=qr&chl=https://TU-USUARIO.github.io/kratools/fichas/KR-CD-30.pdf
https://chart.googleapis.com/chart?chs=200x200&cht=qr&chl=https://TU-USUARIO.github.io/kratools/fichas/KR-HB-90.pdf
```

---

## ✏️ Poner los QR en la página

**Opción A: Editar el HTML (recomendado para permanencia)**
1. Abre `index.html`
2. Busca cada `<div class="qr-placeholder">[QR AQUÍ]</div>`
3. Reemplaza por:
   ```html
   <img src="qr/KR-MC-680-qr.png" alt="QR Ficha KR-MC-680" class="qr-image">
   ```
4. Crea carpeta `qr/` en la raíz y sube las 4 imágenes PNG
5. Sube cambios a GitHub (`git add . && git commit -m "Add QR codes" && git push`)

**Opción B: Solo imprimir y pegar físicamente**
- Imprime los 4 QR en etiquetas adhesivas
- Pégalos en la casilla "[QR AQUÍ]" de cada ficha impresa
- La página web ya tiene el link de verificación escrito debajo

---

## ✅ Checklist final para licitación

- [ ] Repositorio creado y público
- [ ] GitHub Pages activado (URL funcionando)
- [ ] 4 PDFs subidos a `/fichas/` con nombres exactos
- [ ] Links "Ver Ficha Técnica PDF" abren los PDFs correctamente
- [ ] Links de verificación (debajo de [QR AQUÍ]) abren los PDFs
- [ ] Información legal completada (Razón Social, RUC, Dirección, Celular, Correo)
- [ ] QR generados (opcional: insertados en HTML o impresos)
- [ ] Página responsive verificada en celular
- [ ] URL final: `https://TU-USUARIO.github.io/kratools/`

---

## ⚠️ Recordatorios legales importantes

> **NO modificar estos textos en la página:**
> - "KRATOOLS es marca peruana. Sus productos son fabricados por maquila en Lima por CASCO, taller de forja en Las Malvinas, por encargo de KRATOOLS. Las fichas técnicas comerciales son elaboradas por el fabricante CASCO."
> - Titular: KRATOOLS (no fabricante)
> - Fabricante: CASCO - Taller de forja en Las Malvinas, Lima, Perú
> - Normas: "No aplica" en los 4 productos

---

## 🔧 Personalización rápida

| Qué cambiar | Dónde |
|-------------|-------|
| Razón Social, RUC, Dirección, Celular, Correo | `index.html` → busca `[Razón Social]`, `[RUC]`, etc. |
| Usuario de GitHub en links | `index.html` → busca `tu-usuario` (4 ocurrencias en QR links + 4 en botones PDF) |
| Colores (negro/rojo/gris) | `style.css` → variables en `:root` |
| Logo/texto principal | `index.html` → `<h1 class="logo">KRATOOLS</h1>` |

---

## 📞 Soporte

Si algo no funciona:
1. Revisa que GitHub Pages esté **verde** en Settings → Pages
2. Verifica que los PDFs estén en la carpeta `fichas/` (no en raíz)
3. Los links son **case-sensitive**: `KR-MC-680.pdf` ≠ `kr-mc-680.pdf`
4. Limpia caché del navegador (Ctrl+Shift+R)

---

**Desarrollado para cumplimiento de bases SEACE - Inciso g)**
*KRATOOLS - Marca peruana, forjada en Lima por CASCO*