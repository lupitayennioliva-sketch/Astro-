# Catálogo de Productos con Astro y Fake Store API

Prototipo web de catálogo de productos desarrollado con **Astro** e integrado con la **Fake Store API** (`https://fakestoreapi.com/products`), con listado en tarjetas, filtro por texto en vivo, conversión de precios de USD a MXN y vistas dinámicas de detalle (`/producto/[id]`) para la materia **Interacción de Servicios Digitales**.

## Descripción
Aplicación web desarrollada en equipo que consume la API pública Fake Store API durante el build para mostrar un catálogo de productos en tarjetas con filtrado por texto y navegación hacia una ruta dinámica de detalle (`/producto/[id]`). Los precios originales en dólares (USD) se convierten a pesos mexicanos (MXN) utilizando una tasa de `18.5` pesos por dólar y se formatean con `Intl.NumberFormat` en `es-MX`.

### Funcionalidades
- Consumo de API pública (`https://fakestoreapi.com/products`) durante el build.
- Listado de productos en tarjetas.
- Filtro por texto en la lista.
- Página de detalle en una ruta dinámica (`/producto/[id]`).
- Conversión de precios de USD a MXN (tasa `18.5`) formateados con `Intl.NumberFormat` (`es-MX`).

## Instrucciones de uso
1. Clona o descarga el repositorio desde GitHub.
2. Abre una terminal en la carpeta del proyecto e instala las dependencias con `npm install`.
3. Inicia el servidor de desarrollo con `npm run dev` para probar el catálogo, el filtro en vivo y las vistas `/producto/[id]`.
4. Genera la versión de producción con `npm run build` o revísala con `npm run preview`.

## Capturas
- **Catálogo y filtro por texto:** *(Sube tu captura a una carpeta `capturas/` en el repo y enlázala aquí, por ejemplo: `![Catálogo](./capturas/catalogo.png)`)*
- **Detalle de producto (`/producto/[id]`):** *(Enlaza aquí tu captura de la vista de detalle)*
- **Resultados de Lighthouse / compilación:** *(Enlaza aquí tu captura de métricas)*

## Métricas

| Métrica | Resultado |
| :--- | :--- |
| Tiempo de desarrollo | 45 minutos |
| Líneas de código | 328 |
| Tamaño del bundle de producción (JS) | 0 kB |
| Lighthouse: Rendimiento | 79 |
| Lighthouse: Accesibilidad | 90 |
| Lighthouse: Mejores prácticas | 96 |
| Lighthouse: SEO | 100 |

## Fila de la matriz del equipo

| Framework | Reactividad | Renderizado | Bundle (kB) | Lighthouse | Curva de aprendizaje | Caso de uso ideal |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Astro | Sin reactividad propia (HTML estático); las islas interactivas usan el framework elegido o Nano Stores | SSG por defecto, SSR opcional e hidratación parcial | 0 kB de JS en archivos .js | 79 / 90 / 96 / 100 | Baja a media: sintaxis cercana a HTML/JSX, pero hay que entender las islas | Sitios de contenido: blogs, documentación, landing pages y catálogos |

## Integrantes y repositorio
- **Integrantes:** Yennifer Guadalupe Oliva Oñate, Diana Paola Martínez Galaviz y Orlando Rodríguez Garcia..
- **Repositorio:** `https://github.com/lupitayennioli-sketch/Astro-`
