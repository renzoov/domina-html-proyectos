# domina-html-proyectos

Proyectos prácticos para construir **solo con HTML5 moderno**, paso a paso y sin escribir JavaScript ni configurar entornos complejos. Forman la sección **Proyectos** de **[domina.html](https://domina-html.pages.dev/proyectos)**.

El CSS base (`estilos.css`) y los recursos gráficos de cada proyecto ya vienen listos: tú construyes la estructura, la semántica, los formularios nativos, la accesibilidad y las etiquetas modernas siguiendo cada guía.

## Los proyectos

| N.º | Proyecto | Nivel | Estado | Guía en la web | Demo |
|---|---|---|---|---|---|
| 01 | [Ficha editorial de perfil](01-ficha-de-perfil/) | Fácil | Publicado | [Ver guía](https://domina-html.pages.dev/proyectos/ficha-de-perfil) | [Ver demo](https://domina-html.pages.dev/proyectos/ficha-de-perfil/demo/) |
| 02 | [Carta de cafetería y glosario](02-carta-de-cafeteria/) | Fácil | Publicado | [Ver guía](https://domina-html.pages.dev/proyectos/carta-de-cafeteria) | [Ver demo](https://domina-html.pages.dev/proyectos/carta-de-cafeteria/demo/) |
| 03 | Comparativa accesible de planes | Intermedio | Próximamente | — | — |
| 04 | Portada documental con buscador | Intermedio | Próximamente | — | — |
| 05 | Galería multimedia adaptable | Intermedio | Próximamente | — | — |
| 06 | Formulario completo de inscripción | Avanzado | Próximamente | — | — |
| 07 | Centro de ayuda interactivo sin JS | Avanzado | Próximamente | — | — |
| 08 | Auditoría y rescate de HTML roto | Proyecto final | Próximamente | — | — |

> El mapa completo de proyectos vive en [domina-html.pages.dev/proyectos](https://domina-html.pages.dev/proyectos). Los proyectos del 02 al 08 se irán publicando uno por uno.

## Estructura de cada carpeta

```text
01-ficha-de-perfil/
├── README.md        resumen del proyecto y captura
├── captura.png      vista previa del resultado terminado
├── inicial/         punto de partida: index.html con <!-- PASO n --> y estilos.css
└── final/           versión terminada y validada para comparar tu solución
```

## Cómo trabajar un proyecto

1. Entra en [la guía del proyecto](https://domina-html.pages.dev/proyectos/ficha-de-perfil) y descarga **`proyecto-inicial.zip`**.
2. Abre `inicial/index.html` en tu editor y `index.html` en tu navegador (doble clic o Live Server).
3. Completa cada bloque `<!-- PASO n -->` siguiendo las explicaciones, pistas y comprobaciones de la web.

Si prefieres descargar solo una carpeta desde la terminal sin clonar todo el repositorio:

```sh
npx degit renzoov/domina-html-proyectos/01-ficha-de-perfil/inicial mi-ficha
```

---

Creado por [@renzoov](https://github.com/renzoov) para [domina-html](https://domina-html.pages.dev/).
