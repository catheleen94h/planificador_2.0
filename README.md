# asks - Planificador de Tareas

Aplicación web para organizar tareas y notas rápidas, desarrollada con HTML, CSS y JavaScript sin frameworks. Se conecta mediante `fetch` a una API REST hecha con Spring Boot, que guarda la información en MySQL.

El backend está en el repositorio [planificador-backend](https://github.com/catheleen94h/planificador-backend).

## Funcionalidades

### Tareas
- Crear, editar y eliminar tareas (con confirmación antes de eliminar).
- Marcar una tarea como hecha o reabrirla.
- Filtrar por estado: Pendientes, En Proceso, Revisión y Hecho.
- Validar el formulario, con mensajes de error en cada campo.

### Calendario
- Vista mensual con la cantidad de tareas de cada día.
- Navegación entre meses y botón para volver al mes actual.
- Lista de tareas del día seleccionado, con opción de completarlas o reabrirlas.

### Notas
- Crear, consultar y eliminar notas rápidas.

### Interfaz
- Modo claro y modo oscuro.
- Saludo personalizado: el nombre se guarda en `localStorage`.
- Fondo animado de partículas con Canvas.

## Tecnologías

- HTML5
- CSS3 (variables, Flexbox y Grid)
- JavaScript (clases, Fetch API, `async/await`, Canvas y `localStorage`)

## Estructura del proyecto

```
planificador_2.0/
├── multimedia/   # Iconos SVG
├── index.html    # Estructura de la aplicación
├── styles.css    # Estilos y temas
└── script.js     # Lógica y conexión con la API
```

## Requisitos previos

- El [backend](https://github.com/catheleen94h/planificador-backend) configurado y en ejecución en `http://localhost:8080`. Sigue las instrucciones de su README.
- Un navegador web actualizado.
- Un servidor local en el puerto `5500`, por ejemplo la extensión **Live Server** de VS Code.

## Instalación y ejecución

1. Inicia el backend.

2. Clona este repositorio:

   ```bash
   git clone https://github.com/catheleen94h/planificador_2.0.git
   cd planificador_2.0
   ```

3. Abre la carpeta en VS Code, haz clic derecho sobre `index.html` y selecciona **Open with Live Server**.

4. Verifica que la dirección sea `http://127.0.0.1:5500` o `http://localhost:5500`.

> No abras `index.html` con doble clic. El backend solo permite (CORS) las dos direcciones anteriores.

## Conexión con la API

Las direcciones de la API se definen al inicio de `script.js`:

```js
const API = 'http://localhost:8080/api/tasks';
const API_NOTAS = 'http://localhost:8080/api/notes';
```

| Recurso | Operaciones usadas      |
|---------|-------------------------|
| Tareas  | GET, POST, PUT, DELETE  |
| Notas   | GET, POST, DELETE       |

## 📝 Reglas del formulario de tareas

| Campo            | Regla                                        |
|------------------|----------------------------------------------|
| Nombre           | Más de 8 caracteres                          |
| Descripción      | Más de 15 caracteres                         |
| Asignado a       | Más de 8 caracteres                          |
| Fecha de entrega | Obligatoria y no anterior a la fecha actual  |
| Estado           | Obligatorio: Pendiente, En proceso, Revisión o Hecho |

El backend limita además la longitud máxima: 50 caracteres para el nombre y el campo asignado, 255 para la descripción y 500 para las notas.
