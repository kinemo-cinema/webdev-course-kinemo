# Fundamentos de Desarrollo Web

Curso introductorio de desarrollo web con **HTML y CSS**, dirigido a estudiantes de secundaria de 12 a 17 años sin experiencia previa en programación.

El curso está organizado en seis lecciones progresivas. A través de ejemplos breves y ejercicios guiados, los estudiantes construyen una página que presenta un equipo Pokémon de seis integrantes.

- **Duración estimada:** 60 minutos en total.
- **Requisitos:** un navegador web actualizado. No es necesario instalar software.
- **Editor en línea:** [StackBlitz](https://stackblitz.com/) para abrir los ejemplos del repositorio; la primera actividad también puede realizarse en [CodePen](https://codepen.io/pen/).
- **Plan de curso:** [course-plan.md](course-plan.md).
- **Repositorio público:** [kinemo-cinema/webdev-course-kinemo](https://github.com/kinemo-cinema/webdev-course-kinemo).

## Proyecto final

El proyecto final es una página web con seis tarjetas de Pokémon. Cada tarjeta presenta una imagen, nombre, nivel, tipo, habilidad, estadísticas y movimientos. Los estudiantes aplican estructura HTML, selectores CSS, colores y Flexbox para organizar las tarjetas.

- [Ver el código del proyecto final](completed-examples/lesson-5/)
- [Abrir el proyecto final en StackBlitz](https://stackblitz.com/fork/github/kinemo-cinema/webdev-course-kinemo/tree/main/completed-examples/lesson-5)

## Videos del curso

Los videos están organizados en el mismo orden que las seis lecciones del plan de curso. Antes de entregar, confirma que cada video tenga la visibilidad **No listado** en YouTube.

| Lección | Video | Responsable de elaboración |
|---|---|---|
| 1 | [Ver video 1](https://youtu.be/ha9GYya8W5Q) | Andrea Khristina Esther Correa Rodriguez |
| 2 | [Ver video 2](https://youtu.be/Y7seuIZHT1I) | Andrea Khristina Esther Correa Rodriguez |
| 3 | [Ver video 3](https://youtu.be/6n9Dznofv-o) | Andrea Khristina Esther Correa Rodriguez |
| 4 | [Ver video 4](https://youtu.be/qTcM-3e4tAg) | Edson Diego Llamozas Diaz |
| 5 | [Ver video 5](https://youtu.be/Q8Srn6aeWSQ) | Edson Diego Llamozas Diaz |
| 6 | [Ver video 6](https://youtu.be/tOlDQTLTvDM) | Edson Diego Llamozas Diaz |

## Contenido del curso

| Lección | Tema | Material principal |
|---|---|---|
| 1 | ¿Qué es el desarrollo web? | [Guía visual](starter-files/lesson-1/1.Html%2BCss.png) y [actividad en CodePen](https://codepen.io/pen/) |
| 2 | Estructura básica de HTML | [Código inicial](starter-files/lesson-2/) · [Ejemplo resuelto](completed-examples/lesson-2/) |
| 3 | Elementos HTML: imágenes, listas y enlaces | [Código inicial](starter-files/lesson-3/) · [Ejemplo resuelto](completed-examples/lesson-3/) |
| 4 | Introducción a CSS y selectores | [Código inicial](starter-files/lesson-4/) · [Ejemplo resuelto](completed-examples/lesson-4/) |
| 5 | Crear el equipo Pokémon con Flexbox | [Código inicial](starter-files/lesson-5/) · [Ejemplo resuelto](completed-examples/lesson-5/) |
| 6 | Buenas prácticas y depuración | [Código inicial con errores intencionales](starter-files/lesson-6/) · [Solución](completed-examples/lesson-6/) |

## Elaboración de los videos

- **Andrea Khristina Esther Correa Rodriguez:** videos de las lecciones 1 a 3.
- **Edson Diego Llamozas Diaz:** videos de las lecciones 4 a 6.

La asignación anterior identifica la responsabilidad de elaboración de los videos; no sustituye la evaluación de puntualidad ni la calificación individual del informe de participación.

## Estructura del repositorio

```text
webdev-course-kinemo/
├── README.md
├── course-plan.md
├── CHANGELOG.md
├── stackblitz.json
├── starter-files/
│   ├── lesson-1/       # Guía visual y actividad inicial
│   ├── lesson-2/       # HTML básico incompleto
│   ├── lesson-3/       # Práctica de elementos HTML
│   ├── lesson-4/       # HTML y CSS iniciales
│   ├── lesson-5/       # Plantilla del equipo Pokémon
│   └── lesson-6/       # Código con errores para depurar
├── completed-examples/
│   ├── lesson-1/
│   ├── lesson-2/
│   ├── lesson-3/
│   ├── lesson-4/
│   ├── lesson-5/
│   └── lesson-6/
└── scripts/            # Espacio para scripts auxiliares del proyecto
```

### ¿Qué contiene cada carpeta?

- **`starter-files/`**: materiales iniciales para que el estudiante complete los ejercicios. La lección 6 contiene errores intencionales para la actividad de depuración.
- **`completed-examples/`**: versiones resueltas que permiten comparar el resultado del ejercicio.
- **`scripts/`**: reservado para scripts auxiliares. Actualmente no se requieren scripts para ejecutar las actividades.

## Cómo utilizar los materiales

### Opción 1: abrir un ejercicio en línea

Abre el enlace de StackBlitz correspondiente a la lección desde el [plan de curso](course-plan.md). Se cargará una copia editable de los archivos del repositorio. El estudiante puede modificar el HTML y CSS y observar el resultado en el navegador.

### Opción 2: explorar el repositorio

Abre las carpetas `starter-files/` y `completed-examples/` en GitHub para consultar el código inicial y su solución. Para revisar una página HTML localmente, abre su archivo `index.html` con un navegador web. Esta opción es complementaria; el curso no requiere instalaciones.

## Requisitos para contribuir

Las contribuciones al repositorio deben realizarse mediante commits identificables de cada integrante. Los commits deben reflejar trabajo real: documentación, mejoras de ejemplos, recursos o correcciones. No se deben crear commits ficticios ni atribuir a un integrante cambios que no haya realizado.

Consulta [CHANGELOG.md](CHANGELOG.md) para revisar los cambios registrados del proyecto.
