# Catálogo de librería con carrito

## Descripción

Aplicación web desarrollada para clase con Vue 3 y Bootstrap.

Permite consultar una colección de libros, buscar títulos o autores, filtrar por género y ordenar los resultados según su precio. También incorpora un carrito de compra lateral en el que se pueden añadir libros, modificar sus cantidades, eliminarlos y consultar el importe total.

La aplicación cuenta con un diseño adaptable a distintos tamaños de pantalla (móvil, tablet y escritorio) y utiliza Bootstrap para facilitar la maquetación y los componentes visuales.

### Funcionalidades principales

- Catálogo de libros cargado desde un archivo JSON local.
- Buscador en tiempo real por título y autor.
- Filtro de libros por género.
- Ordenación por precio, de menor a mayor y de mayor a menor.
- Carrito de compra con control de cantidades.
- Cálculo automático del precio total.
- Mensaje informativo cuando no hay resultados.
- Paginación del catálogo para navegar entre los libros.

## Tecnologías utilizadas

- Vue 3.
- JavaScript.
- Vite.
- Bootstrap 5.
- HTML5 y CSS3.

## Instalación y ejecución

Para ejecutar el proyecto en local, sigue estos pasos:

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/MandyBrox/BS-V2_CatalogoLibros
   ```

2. Acceder a la carpeta del proyecto:

   ```bash
   cd BS-V2_CatalogoLibros
   ```

3. Instalar las dependencias:

   ```bash
   npm install
   ```

4. Iniciar el servidor de desarrollo:

   ```bash
   npm run dev
   ```

5. Abrir en el navegador la dirección local que muestra Vite en la terminal.

## Estructura del proyecto

```text
src/
├── assets/
│   └── portadas/
│       └── Imágenes de las portadas de los libros
├── components/
│   ├── Buscador.vue
│   ├── ListaLibros.vue
│   ├── TarjetaLibro.vue
│   └── Carrito.vue
├── data/
│   └── libros.json
├── App.vue
├── main.js
└── style.css
```

### Componentes

- **App.vue:** componente principal. Gestiona los datos, los filtros, la paginación y el estado del carrito. También conecta los diferentes componentes de la aplicación.
- **Buscador.vue:** contiene los campos para buscar libros, seleccionar un género y ordenar por precio. Comunica los cambios al componente principal mediante eventos.
- **ListaLibros.vue:** recibe la colección de libros que debe mostrar y genera las tarjetas correspondientes.
- **TarjetaLibro.vue:** muestra la información de cada libro, su portada y el botón para añadirlo al carrito.
- **Carrito.vue:** muestra los libros añadidos, permite modificar sus cantidades o eliminarlos y calcula el importe total.

El archivo `libros.json` contiene los datos de los libros que forman el catálogo. Las imágenes de las portadas se encuentran en `assets/portadas/`.

## Gestión del estado

Para gestionar la información de la aplicación se utilizan herramientas de reactividad de Vue 3:

- `ref` para mantener datos reactivos.
- `computed` para calcular los libros filtrados, los géneros disponibles, las páginas y el importe total.
- `watch` para volver a la primera página cuando cambian los filtros.
- `props` y `emit` para comunicar los componentes entre sí.

## Créditos y herramientas de apoyo

El proyecto se ha desarrollado como ejercicio práctico de aprendizaje de Vue 3. Durante el proceso se ha consultado documentación y se ha utilizado ChatGPT como herramienta de apoyo para resolver dudas, comprender conceptos y revisar partes del código. El código se ha adaptado y trabajado durante el desarrollo del proyecto.
