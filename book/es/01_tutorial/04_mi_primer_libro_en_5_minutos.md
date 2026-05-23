# 4. Mi primer libro en 5 minutos

Esta página guía el primer recorrido completo con la plantilla: crear un repositorio nuevo, configurarlo, abrirlo en el ordenador, lanzar la previsualización local, hacer el primer cambio y publicar la web.

```{admonition} Sobre los GIFs de esta página
:class: note
Cada paso tiene preparado un GIF animado para la versión web y una imagen PNG equivalente para el PDF. De momento son marcadores de posición; se sustituirán por capturas reales manteniendo los mismos nombres de archivo.
```

## 0. Requisitos previos

Antes de empezar necesitas una cuenta de GitHub, Python instalado, Git disponible en tu ordenador y un editor con asistente de IA, como Antigravity o VS Code con GitHub Copilot. La {numref}`fig-primer-libro-04-00-es` resume este punto de partida.

```{figure} ../../_static/tutorial_gifs/es/04_00_requisitos_previos.gif
---
name: fig-primer-libro-04-00-es
alt: GIF pendiente con los requisitos previos para crear el primer libro
width: 95%
align: center
---
Requisitos previos: cuenta de GitHub, Python, Git y un editor con asistente de IA.
```

## 1. Crear un repositorio desde la plantilla

En GitHub, abre el repositorio de esta plantilla y usa la opción **Use this template** para crear tu propio repositorio público. Como muestra la {numref}`fig-primer-libro-04-01-es`, este paso copia la estructura completa del proyecto sin modificar la plantilla original.

```{figure} ../../_static/tutorial_gifs/es/04_01_crear_repositorio_template.gif
---
name: fig-primer-libro-04-01-es
alt: GIF pendiente mostrando cómo crear un repositorio público desde la plantilla
width: 95%
align: center
---
Creación de un repositorio público nuevo a partir de la plantilla.
```

## 2. Activar GitHub Pages y GitHub Actions

Después de crear el repositorio, entra en **Settings > Pages** y selecciona **GitHub Actions** como fuente de publicación. En la {numref}`fig-primer-libro-04-02-es` se indica dónde se activa la publicación automática.

```{figure} ../../_static/tutorial_gifs/es/04_02_activar_pages_actions.gif
---
name: fig-primer-libro-04-02-es
alt: GIF pendiente mostrando la activación de GitHub Pages con GitHub Actions
width: 95%
align: center
---
Activación de GitHub Pages usando GitHub Actions como fuente de despliegue.
```

## 3. Clonar el repositorio con Antigravity

Abre Antigravity, elige la opción para clonar un repositorio y pega la URL de tu repositorio de GitHub. La {numref}`fig-primer-libro-04-03-es` muestra la idea: traer el proyecto a tu ordenador para poder editarlo y compilarlo localmente.

```{figure} ../../_static/tutorial_gifs/es/04_03_clonar_antigravity.gif
---
name: fig-primer-libro-04-03-es
alt: GIF pendiente mostrando cómo clonar el repositorio con Antigravity
width: 95%
align: center
---
Clonado del repositorio en el ordenador usando Antigravity.
```

## 4. Instalar el entorno

Una vez abierto el proyecto, ejecuta el script de preparación desde el entorno del proyecto:

```powershell
.\.venv\Scripts\python.exe scripts\setup_env.py
```

Si es la primera vez y todavía no existe `.venv`, el asistente puede ejecutar el comando de preparación inicial indicado en el README. La {numref}`fig-primer-libro-04-04-es` representa este paso de instalación y configuración.

```{figure} ../../_static/tutorial_gifs/es/04_04_instalar_entorno.gif
---
name: fig-primer-libro-04-04-es
alt: GIF pendiente mostrando la instalación del entorno del proyecto
width: 95%
align: center
---
Instalación del entorno Python y sincronización de las herramientas del proyecto.
```

## 5. Hacer una primera previsualización local

Con el entorno preparado, lanza la vista previa local:

```powershell
.\.venv\Scripts\python.exe scripts\launch_preview.py --background
```

Después abre `http://127.0.0.1:8000` en el navegador. La {numref}`fig-primer-libro-04-05-es` muestra el objetivo: comprobar la web antes de publicar nada.

```{figure} ../../_static/tutorial_gifs/es/04_05_preview_local.gif
---
name: fig-primer-libro-04-05-es
alt: GIF pendiente mostrando la primera previsualización local del libro
width: 95%
align: center
---
Primera previsualización local del libro en el navegador.
```

## 6. Hacer el primer cambio

Para convertir la plantilla en un libro propio, el primer cambio puede ser muy pequeño: ocultar el contenido de ejemplo en los TOC, dejar un capítulo simple de muestra, cambiar el logo y actualizar los metadatos del libro. En la {numref}`fig-primer-libro-04-06-es` se reserva el espacio para mostrar ese primer ciclo de edición.

```{figure} ../../_static/tutorial_gifs/es/04_06_primer_cambio_logo_metadatos.gif
---
name: fig-primer-libro-04-06-es
alt: GIF pendiente mostrando cómo hacer el primer cambio de contenido, logo y metadatos
width: 95%
align: center
---
Primer cambio sobre la plantilla: contenido mínimo, logo y metadatos.
```

```{tip}
Para empezar con un libro pequeño, es mejor ocultar temporalmente capítulos en `_toc_es.yml` y `_toc_en.yml` que borrar archivos. Así conservas ejemplos reutilizables para más adelante.
```

## 7. Generar los PDFs

Cuando el contenido básico ya esté preparado, genera las versiones PDF:

```powershell
.\.venv\Scripts\python.exe scripts\export_pdf.py --engine auto
```

La primera vez puede ser necesario instalar LaTeX con el script del proyecto. La {numref}`fig-primer-libro-04-07-es` queda preparada para mostrar ese proceso.

```{figure} ../../_static/tutorial_gifs/es/04_07_generar_pdfs_latex.gif
---
name: fig-primer-libro-04-07-es
alt: GIF pendiente mostrando la generación de PDFs y la instalación de LaTeX
width: 95%
align: center
---
Generación de PDFs del libro e instalación inicial de LaTeX cuando sea necesaria.
```

## 8. Subir los primeros cambios

Cuando la previsualización local y los PDFs funcionen, guarda y sube los cambios al repositorio:

```powershell
.\.venv\Scripts\python.exe scripts\git_helper.py
```

Como indica la {numref}`fig-primer-libro-04-08-es`, este paso hace el ciclo completo de Git: añadir cambios, crear commit y hacer push.

```{figure} ../../_static/tutorial_gifs/es/04_08_subir_cambios_github.gif
---
name: fig-primer-libro-04-08-es
alt: GIF pendiente mostrando la subida de cambios a GitHub
width: 95%
align: center
---
Primera subida de cambios al repositorio de GitHub.
```

## 9. Publicar en GitHub Pages

Tras el push, GitHub Actions compila la web, genera los PDFs y despliega el resultado en GitHub Pages. La {numref}`fig-primer-libro-04-09-es` representa la comprobación final: abrir la URL pública y verificar que el libro se ha publicado correctamente.

```{figure} ../../_static/tutorial_gifs/es/04_09_publicar_github_pages.gif
---
name: fig-primer-libro-04-09-es
alt: GIF pendiente mostrando la publicación final en GitHub Pages
width: 95%
align: center
---
Publicación final del libro en GitHub Pages.
```

Con este recorrido ya tienes el flujo completo: editar, previsualizar, generar PDF, guardar cambios y publicar.
