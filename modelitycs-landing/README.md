# MODELITYCS Landing Page

Landing page para MODELITYCS - Pre-vetted Technical Infrastructure

## Estructura del Proyecto

```
modelitycs-landing/
├── index.html          # Página principal
├── images/             # Carpeta para imágenes
│   ├── logo.png
│   ├── hero-banner.jpg
│   ├── project1-main.png
│   ├── project1-detail1.png
│   ├── project1-detail2.png
│   ├── project2-main.png
│   ├── project2-detail1.png
│   └── project2-detail2.png
└── README.md          # Este archivo
```

## Imágenes Requeridas

Coloca las siguientes imágenes en la carpeta `images/`:

1. **logo.png** - Logo de MODELITYCS
2. **hero-banner.jpg** - Imagen principal del hero (pantalla completa)
3. **project1-main.png** - Imagen principal del proyecto Coliving
4. **project1-detail1.png** - Detalle 1 del proyecto Coliving
5. **project1-detail2.png** - Detalle 2 del proyecto Coliving
6. **project2-main.png** - Imagen principal del proyecto Cable Station
7. **project2-detail1.png** - Detalle 1 del proyecto Cable Station
8. **project2-detail2.png** - Detalle 2 del proyecto Cable Station

## Cómo Usar

### Localmente
1. Abre `index.html` en tu navegador

### Desplegar en GitHub Pages
1. Crea un nuevo repositorio en GitHub
2. Sube todos los archivos
3. Ve a Settings > Pages
4. Selecciona la rama main y la carpeta root
5. Guarda y espera unos minutos

### Desplegar en Netlify
1. Arrastra la carpeta completa a [Netlify Drop](https://app.netlify.com/drop)
2. O conecta tu repositorio de GitHub para despliegue automático

### Desplegar en Vercel
1. Instala Vercel CLI: `npm i -g vercel`
2. En la carpeta del proyecto ejecuta: `vercel`
3. Sigue las instrucciones

## Tecnologías

- HTML5
- CSS3 (sin frameworks externos)
- Diseño responsive
- Optimizado para SEO

## Personalización

Para cambiar colores, edita las variables CSS en la sección `:root` del archivo `index.html`:

```css
:root {
    --primary-dark: #0f2638;
    --primary: #1a3f5a;
    --accent: #3a7fa8;
    /* ... más variables */
}
```
