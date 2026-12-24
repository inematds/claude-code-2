# Claude Code 2.0 en la práctica

[![Claude Code en la práctica](guia/assets/banner-es.jpg)](https://inematds.github.io/claude-code-2/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Esta guía presenta, en lenguaje sencillo, las 13 novedades más útiles de Claude Code, el asistente de Anthropic que trabaja con tus archivos y tu computadora. Está dirigida a quienes crean contenido, enseñan o llevan un negocio y quieren usar la IA en el día a día sin saber programar. Cada novedad explica qué resuelve, dónde activarla, qué precaución tener y ofrece un prompt listo para copiar y pegar. Para usarla, basta con la app de Claude en Mac o Windows y un plan pago (Pro, Max o Ultra); algunas novedades todavía están en prueba o solo están disponibles en EE. UU., y la guía lo indica en cada caso.

## 📖 Guía de uso

Guía completa (las 13 novedades, cada una con un prompt listo): **https://inematds.github.io/claude-code-2/guia/es/**

Curso práctico, en 7 lecciones: **https://inematds.github.io/claude-code-2-na-pratica-v72/es/**

## Las 13 novedades

| # | Novedad | Qué hace |
|---|---|---|
| 1 | Secciones por proyecto | Conversaciones, archivos y tareas de cada trabajo en un solo lugar |
| 2 | Side chat | Haz una pregunta rápida al lado (Cmd/Ctrl + ; o `/btw`) sin ensuciar la conversación |
| 3 | Split view | Dos sesiones lado a lado |
| 4 | Ayudantes (subagentes) | Una conversación divide el trabajo y reúne el resultado |
| 5 | Computer use | Claude usa las apps de la computadora (vista previa, Pro/Max/Ultra) |
| 6 | Projects en la nube | El trabajo continúa aunque la computadora esté apagada (beta) |
| 7 | Remote Control | Sigue y aprueba desde el celular (`/remote-control`) |
| 8 | Navegador integrado | Claude usa sitios web por ti (Cmd/Ctrl + Shift + B) |
| 9 | Presentaciones, diseños y paneles | Claude Slides, Design, Dashboards y Motion |
| 10 | Documentos compartidos | Página dinámica que el equipo edita y comenta con @Claude |
| 11 | Comandos de barra | `/rewind`, `/context`, `/recap`, `/goal`, `/output-style` |
| 12 | Mods | Barras, avisos y comandos nuevos (versión 2.1.287+) |
| 13 | Claude Duet | Ayudante que trae las tareas (solo EE. UU., lista de espera) |

Los 13 prompts en texto sin formato, listos para copiar: [`prompts/`](prompts/) (PT, EN, ES).

«Claude Code 2.0» es el apodo del conjunto de novedades de las versiones 2.1.x. Datos verificados en la documentación oficial el 01/11/2026.

## Cuánto cuesta

La guía y los prompts son gratuitos. Para usarlos, necesitas un plan de pago de Claude (Pro, Max o Ultra); consulta el precio en el sitio oficial. Los prompts gastan el límite de ese plan. El kit no pide clave de API ni cobra por uso.

- **🧠 IA:** Claude escribe guiones y posts, investiga, arma diapositivas y usa apps y sitios por ti. Cada pedido gasta el límite de tu plan, y cada ayudante abierto gasta más.
- **⚙️ Programa, sin IA:** Leer la guía, copiar los prompts, organizar las conversaciones en secciones y abrir dos lado a lado no gasta IA.

## Qué incluye el kit

Este kit te ayuda a probar las 13 novedades de Claude Code en tu trabajo, con prompts listos para copiar, pegar y adaptar, sin saber programar. Para eso, recibes lo siguiente:

**Los 13 prompts, por tipo de tarea**

- **[Organizar el proyecto y el equipo (en portugués)](prompts/pt.md)**: pide una lista de tareas de la semana para tu proyecto y una tabla de invitados para compartir con el equipo.
- **[Crear contenido a partir de una clase (en portugués)](prompts/pt.md)**: transforma el guion de una clase en resumen, ideas de clips, publicaciones y una presentación de 7 diapositivas.
- **[Usar la computadora y los sitios web (en portugués)](prompts/pt.md)**: le pide a Claude que ordene tus capturas de pantalla en carpetas y lea tu canal de videos, sin borrar ni publicar nada.
- **[Investigar y elegir la tarea del día (en portugués)](prompts/pt.md)**: pide 5 novedades con el enlace de la fuente y, en otro prompt, la tarea que más tiempo te ahorra hoy.
- **[Pedidos rápidos y comandos (en portugués)](prompts/pt.md)**: trae una pregunta rápida y dos comandos: uno para seguir el trabajo desde el celular y otro para respuestas cortas.
- **[Instalar o crear un mod (en portugués)](prompts/pt.md)**: le pide a Claude que lea el código de un mod (extensión que cambia la app) antes de instalarlo, o que cree uno pequeño.

**Qué incluye**

- **[Prompts en inglés](prompts/en.md)**: trae los mismos 13 prompts en inglés, con los ejemplos también traducidos.
- **[Prompts en español](prompts/es.md)**: trae los mismos 13 prompts en español, listos para copiar y pegar.

## El proceso, de principio a fin

Leyenda: 🧠 sesión con Nei · ⚙️ script/temporizador · 🤖 `claude -p` / subagente

1. 🧠 Pedido de Nei + contenido de origen (se queda solo en local, en `origem/`, fuera de git).
2. 🤖 Verificar cada afirmación en la documentación oficial → `longrun/2026-11-01-claude-code-2/FATOS.md` (repo wifi).
3. ⚙️ Portada y banners con Codex: `longrun/2026-11-01-claude-code-2/gera-imagens.sh`.
4. 🧠 Escribir la guía PT en `guia/index.html` (13 tarjetas reescritas, ejemplos propios, sin citar la fuente).
5. ⚙️ Traducir EN/ES por partes con el traductor central: `python3 -I longrun/2026-11-01-claude-code-2/tools/traduz_guia.py ~/projetos/claude-code-2 en` (y `es`).
6. ⚙️ Extraer los prompts: `python3 -I longrun/2026-11-01-claude-code-2/tools/extrai_prompts.py ~/projetos/claude-code-2`.
7. 🤖 Revisor independiente (agente nuevo) → corregir → calificación en `~/projetos/wifi/scripts/revisor-nota.py`.
8. ⚙️ Publicar: commit + push (autor inematds) → GitHub Pages mediante Actions (`.github/workflows/pages.yml`).
9. 🧠 Curso v7.2 (`claude-code-2-na-pratica-v72`), explicavideo 16:9 + 9:16, rtex 9:16 → lives4, INEMA.CCODE, metritds y portal inema.club.

## Licencia

Contenido abierto y gratuito · [INEMA.CLUB](https://inema.club)