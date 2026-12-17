# Cómo publicar tu web gratis (GitHub Pages)

Costo: $0. No necesitas hosting ni dominio.

## 1. Crear la web (solo la primera vez, ~5 minutos)
1. Crea una cuenta gratis en https://github.com (si no tienes).
2. Arriba a la derecha: **+ → New repository**.
   - Nombre: `mis-trabajos` (o el que quieras).
   - Marca **Public** (GitHub Pages gratis requiere repositorio público).
   - Clic en **Create repository**.
3. En la página del repositorio, clic en **uploading an existing file**.
4. Descomprime `web-word.zip` y arrastra **todo su contenido** (index.html, la carpeta `lib`, la carpeta `documentos` y `.nojekyll`). Clic en **Commit changes**.
5. Ve a **Settings → Pages**. En *Source* elige **Deploy from a branch**, rama **main**, carpeta **/(root)** y **Save**.
6. Espera 1–2 minutos. Tu web queda en:
   `https://TU-USUARIO.github.io/mis-trabajos/`

## 2. Subir un trabajo (cada vez)
1. En el repositorio, entra a la carpeta **documentos**.
2. **Add file → Upload files**, arrastra tu `.docx` y **Commit changes**.
3. Abre tu web: el archivo aparece en la lista. Clic en **Copiar enlace para el profesor**.
   El enlace se ve así: `https://TU-USUARIO.github.io/mis-trabajos/?doc=MiTrabajo.docx`
4. Envíale ese enlace al profesor. Él verá el documento en su navegador (y podrá descargarlo), sin instalar nada ni crear cuenta.

## Consejos
- Usa nombres sin espacios raros, por ejemplo `Trabajo-Final-Historia.docx`.
- Si actualizas el archivo, súbelo con el mismo nombre y el enlace sigue funcionando.
- El repositorio es público: cualquiera con el enlace (o que encuentre tu repositorio) puede ver los archivos. No subas datos privados.
- La vista web respeta texto, tablas, imágenes y formato básico; diseños muy complejos pueden verse un poco distintos. El botón "Descargar Word" siempre da el archivo original.
