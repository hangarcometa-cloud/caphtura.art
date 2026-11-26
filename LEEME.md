# Portafolio web · Michelle Ramírez

Sitio estático (HTML, CSS y JavaScript sin dependencias de compilación).

## Archivos

- `index.html`: el portafolio completo.
- `qr.html`: herramienta para generar el código QR cuando el sitio ya esté publicado.
- `img/`: fotografías en formato WebP (liviano), tomadas del portafolio y la hoja de vida. `og.jpg` es la imagen de vista previa al compartir el enlace.
- `portafolio-archivo-unico.html`: la misma página en un solo archivo, con las imágenes incrustadas. Úsala para abrirla sin conexión o enviarla como adjunto.
- `crear-archivo-unico.py`: vuelve a generar el archivo único después de editar `index.html` (`python crear-archivo-unico.py`).

**Importante:** descomprime el .zip antes de abrir `index.html`. Si lo abres desde dentro del .zip, el navegador no encuentra la carpeta `img/` y las fotos no cargan.

## Cómo editar

Abre `index.html` en un editor (VS Code, Bloc de notas).

- **Proyectos:** busca `const P = [`. Cada proyecto es un bloque con título (`t`), etiqueta (`tag`), descripción (`d`), rol (`rol`), herramientas (`tools`), frase (`q`) e imágenes (`img`). Para agregar uno, copia un bloque, pon las imágenes en `img/` en formato `.webp` (de máximo 1280 px de lado; puedes convertirlas gratis en squoosh.app) y escribe sus nombres sin extensión.
- **Textos:** Inicio, Sobre mí, Qué aporto, Experiencia, Formación y Contacto están escritos directamente en el HTML.
- **Datos pendientes:** busca `PENDIENTE` en el archivo.
- **QR en la página:** cuando publiques, escribe la dirección en `const SITE_URL = "";`.

## Publicar gratis (Netlify, recomendado)

1. Crea una cuenta en https://app.netlify.com (con tu correo o Google).
2. Entra a **Add new site → Deploy manually** y arrastra la carpeta completa del portafolio.
3. En **Site configuration → Change site name** escribe un nombre como `michelleramirez` (queda `https://michelleramirez.netlify.app`).
4. Para actualizar, vuelve a arrastrar la carpeta en **Deploys**.
5. Opcional: un dominio propio (`michelleramirez.com` o `.co`) cuesta entre 12 y 25 USD al año y se conecta en **Domain management**.

Alternativa: GitHub Pages (sube los archivos a un repositorio público y activa **Settings → Pages**).

## Código QR

1. Publica el sitio y verifica que la dirección abra en tu celular.
2. Abre `https://TU-DIRECCION/qr.html`, pega la dirección y descarga el PNG.
3. Escribe la misma dirección en `SITE_URL` dentro de `index.html` y vuelve a publicar.
4. Usa siempre la dirección definitiva: si cambias de dirección, el QR impreso deja de funcionar.

## Antes de compartir

- Prueba todos los enlaces (Behance, Instagram, carpeta de Drive con permisos "Cualquier persona con el enlace").
- Reemplaza las fotos de baja resolución por los archivos originales (ver lista en la entrega).
