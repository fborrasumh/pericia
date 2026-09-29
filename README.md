# PericIA

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21423187.svg)](https://doi.org/10.5281/zenodo.21423187)

**Aplicación:** https://fborrasumh.github.io/pericia/

Crea un **curso completo** a partir de un tema y una audiencia. PericIA propone el índice, que revisas y ajustas; después redacta cada sección, prepara preguntas de autoevaluación **basadas en lo que explica cada una** y propone proyectos prácticos. Lo exportas a **LiaScript, Moodle o Word**. Aplicación de un solo fichero (`index.html`), sin servidor.

## Novedades de la versión 2.0

- Recorrido guiado con el estilo de Forja: **Curso → Índice → Redacción → Resultado**, con plantillas para docentes, técnico, empresa y divulgación.
- **Índice editable** antes de redactar: títulos, descripciones, orden, secciones nuevas. Avisa si falta un tema que pediste.
- **Preguntas validadas por código**:
  - una sola correcta y de 3 a 5 opciones;
  - sin repeticiones ni «todas/ninguna de las anteriores»;
  - si una falla, se pide que se corrija, y si sigue mal, se descarta;
  - las opciones se mezclan y el informe muestra en qué posición queda la correcta.
- **Preguntas basadas en el texto de su sección**, no en conocimientos externos.
- **Idioma real del curso**: antes, el idioma elegido solo iba a la cabecera de LiaScript.
- **Corregido**: las opciones de las preguntas de LiaScript llevaban cuatro espacios de sangría y se mostraban como bloque de código.
- **Nada inventado**: los agentes no pueden inventar referencias, citas ni estadísticas. El HTML generado se escapa.
- **Exportación** a LiaScript (enlace o .md), **Moodle (GIFT)**, **Word con clave de respuestas**, página web con preguntas interactivas y portapapeles.
- **Curso de ejemplo** que se ve sin clave, secciones regenerables con una indicación y cancelación que conserva lo hecho.
- Se conservan el editor de prompts (compatible con los ya editados), el enlace para compartir la configuración y el historial. La clave pasa a ser la compartida del catálogo (`ia_openai_key`) y se migra sola.

## Los cuatro agentes

| Agente | Qué hace |
|---|---|
| Índice | Propone las secciones del curso |
| Contenido | Redacta cada sección en el idioma y con el método elegidos |
| Preguntas | Autoevaluación sobre el texto de la sección, comprobada por código |
| Proyectos | Ideas prácticas para aplicar lo aprendido |

## Privacidad

El texto viaja a OpenAI directamente desde el navegador; nada pasa por un servidor intermedio. Los cursos se guardan en `localStorage`. Revisa el contenido y las preguntas antes de publicarlos.

## Cómo citar

Borrás Rocher, F. (2026). *PericIA* (versión 2.0.0) [Software]. Universidad Miguel Hernández de Elche. https://doi.org/10.5281/zenodo.21423187

El DOI es el de concepto: apunta siempre a la última versión. GitHub ofrece la cita en APA y BibTeX con el botón *Cite this repository*, a partir de `CITATION.cff`.

Forma parte del catálogo [Herramientas IA para la academia](https://fborrasumh.github.io/ia/).

## Licencia

MIT © 2026 Fernando Borrás Rocher · Universidad Miguel Hernández de Elche.
