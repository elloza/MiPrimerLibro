# 4. My first book in 5 minutes

This page walks through the first complete run with the template: create a new repository, configure it, open it on your computer, launch a local preview, make the first change, and publish the website.

```{admonition} About the GIFs on this page
:class: note
Each step has an animated GIF prepared for the web version and an equivalent PNG image for the PDF. For now they are placeholders; they will be replaced with real captures while keeping the same file names.
```

## 0. Prerequisites

Before you start, you need a GitHub account, Python installed, Git available on your computer, and an editor with an AI assistant, such as Antigravity or VS Code with GitHub Copilot. {numref}`fig-first-book-04-00-en` summarizes this starting point.

```{figure} ../../_static/tutorial_gifs/en/04_00_prerequisites.gif
---
name: fig-first-book-04-00-en
alt: Pending GIF with the prerequisites for creating the first book
width: 95%
align: center
---
Prerequisites: GitHub account, Python, Git, and an editor with an AI assistant.
```

## 1. Create a repository from the template

In GitHub, open this template repository and use **Use this template** to create your own public repository. As shown in {numref}`fig-first-book-04-01-en`, this step copies the full project structure without modifying the original template.

```{figure} ../../_static/tutorial_gifs/en/04_01_create_template_repository.gif
---
name: fig-first-book-04-01-en
alt: Pending GIF showing how to create a public repository from the template
width: 95%
align: center
---
Creation of a new public repository from the template.
```

## 2. Enable GitHub Pages and GitHub Actions

After creating the repository, go to **Settings > Pages** and select **GitHub Actions** as the publication source. {numref}`fig-first-book-04-02-en` shows where automatic publication is enabled.

```{figure} ../../_static/tutorial_gifs/en/04_02_enable_pages_actions.gif
---
name: fig-first-book-04-02-en
alt: Pending GIF showing how to enable GitHub Pages with GitHub Actions
width: 95%
align: center
---
Activation of GitHub Pages using GitHub Actions as the deployment source.
```

## 3. Clone the repository with Antigravity

Open Antigravity, choose the option to clone a repository, and paste the URL of your GitHub repository. {numref}`fig-first-book-04-03-en` shows the goal: bring the project to your computer so you can edit and build it locally.

```{figure} ../../_static/tutorial_gifs/en/04_03_clone_antigravity.gif
---
name: fig-first-book-04-03-en
alt: Pending GIF showing how to clone the repository with Antigravity
width: 95%
align: center
---
Repository cloned to the computer using Antigravity.
```

## 4. Install the environment

Once the project is open, run the setup script from the project environment:

```powershell
.\.venv\Scripts\python.exe scripts\setup_env.py
```

If this is the first time and `.venv` does not exist yet, the assistant can run the initial setup command indicated in the README. {numref}`fig-first-book-04-04-en` represents this installation and configuration step.

```{figure} ../../_static/tutorial_gifs/en/04_04_install_environment.gif
---
name: fig-first-book-04-04-en
alt: Pending GIF showing the project environment installation
width: 95%
align: center
---
Python environment installation and project tool synchronization.
```

## 5. Make a first local preview

With the environment ready, launch the local preview:

```powershell
.\.venv\Scripts\python.exe scripts\launch_preview.py --background
```

Then open `http://127.0.0.1:8000` in the browser. {numref}`fig-first-book-04-05-en` shows the goal: check the website before publishing anything.

```{figure} ../../_static/tutorial_gifs/en/04_05_local_preview.gif
---
name: fig-first-book-04-05-en
alt: Pending GIF showing the first local preview of the book
width: 95%
align: center
---
First local preview of the book in the browser.
```

## 6. Make the first change

To turn the template into your own book, the first change can be very small: hide the example content in the TOCs, leave a simple sample chapter, change the logo, and update the book metadata. {numref}`fig-first-book-04-06-en` reserves the space to show that first editing cycle.

```{figure} ../../_static/tutorial_gifs/en/04_06_first_change_logo_metadata.gif
---
name: fig-first-book-04-06-en
alt: Pending GIF showing the first content, logo, and metadata change
width: 95%
align: center
---
First change to the template: minimal content, logo, and metadata.
```

```{tip}
To start with a small book, it is better to temporarily hide chapters in `_toc_es.yml` and `_toc_en.yml` than to delete files. This keeps reusable examples available for later.
```

## 7. Generate the PDFs

When the basic content is ready, generate the PDF versions:

```powershell
.\.venv\Scripts\python.exe scripts\export_pdf.py --engine auto
```

The first time, it may be necessary to install LaTeX using the project script. {numref}`fig-first-book-04-07-en` is prepared to show that process.

```{figure} ../../_static/tutorial_gifs/en/04_07_generate_pdfs_latex.gif
---
name: fig-first-book-04-07-en
alt: Pending GIF showing PDF generation and LaTeX installation
width: 95%
align: center
---
PDF generation and initial LaTeX installation when needed.
```

## 8. Push the first changes

When the local preview and PDFs work, save and push the changes to the repository:

```powershell
.\.venv\Scripts\python.exe scripts\git_helper.py
```

As indicated in {numref}`fig-first-book-04-08-en`, this step performs the complete Git cycle: add changes, create a commit, and push.

```{figure} ../../_static/tutorial_gifs/en/04_08_push_changes_github.gif
---
name: fig-first-book-04-08-en
alt: Pending GIF showing how to push changes to GitHub
width: 95%
align: center
---
First push of changes to the GitHub repository.
```

## 9. Publish on GitHub Pages

After the push, GitHub Actions builds the website, generates the PDFs, and deploys the result to GitHub Pages. {numref}`fig-first-book-04-09-en` represents the final check: open the public URL and verify that the book has been published correctly.

```{figure} ../../_static/tutorial_gifs/en/04_09_publish_github_pages.gif
---
name: fig-first-book-04-09-en
alt: Pending GIF showing the final publication on GitHub Pages
width: 95%
align: center
---
Final publication of the book on GitHub Pages.
```

With this path complete, you have the full workflow: edit, preview, generate PDF, save changes, and publish.
