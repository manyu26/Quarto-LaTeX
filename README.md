# Quarto + LaTeX Dev Container for Academic Writing

This repository provides a complete development environment for academic manuscript writing using Quarto and LaTeX, optimized for GitHub Codespaces.


## 🚀 Quick Start

### Using GitHub Codespaces (Recommended)

1. **Fork or use this template:** Click "Use this template" or fork this repository

2. **Open in Codespaces:**

  - Go to your repository on GitHub
  - Click the green "Code" button
  - Select the "Codespaces" tab
  - Click "Create codespace on main"

3. **Wait for setup:** The dev container will automatically configure everything (takes ~2-3 minutes)

4. **Start writing:** Open `sample_LaTeX.tex` and start editing!

### Using VS Code with Dev Containers

1. **Prerequisites:** Install VS Code and the "Dev Containers" extension

2. **Clone repository:**

  ```bash
  git clone <your-repo-url>
  ```

3. **Open in container:** VS Code will prompt to "Reopen in Container" (or use Command Palette → "Dev Containers: Reopen in Container")

## 📋 What's Included

### Software Stack

- **Quarto:** Latest version for reproducible publishing (via Docker image `ghcr.io/mcanouil/quarto-codespaces:latest`)
- **LaTeX:** TinyTeX distribution (lightweight, auto-installing packages) (via Docker image)
- **Python 3.12:** With Jupyter support for executable code blocks ✅ *Currently available*
- **R:** With tidyverse and common packages (via Docker image) ⚠️ *Requires container setup*
- **Git & GitHub CLI:** For version control and collaboration ✅ *Currently available*

**Note:** This devcontainer uses the Docker image `ghcr.io/mcanouil/quarto-codespaces:latest`. If tools like Quarto, R, or LaTeX are not available, you may need to rebuild the devcontainer or verify the image exists.

### VS Code Extensions

- **LaTeX Workshop:** Complete LaTeX editing experience
- **Quarto:** Syntax highlighting and preview
- **GitHub Copilot:** AI-powered code assistance
- **Grammarly:** Grammar checking for LaTeX files (configured via devcontainer)
- **R Extension:** R language support
- **Python:** Python development support
- **Jupyter:** Notebook support for interactive computing

### Pre-configured Settings

- ✅ LaTeX builds to `./PDF` directory (keeps source clean)
- ✅ Auto-cleanup of LaTeX auxiliary files
- ✅ PDF preview in VS Code tabs
- ✅ Format on save enabled
- ✅ Dark mode PDF viewing
- ✅ Grammar checking for `.tex` files

## 🔧 Usage Examples


### Rendering Documents

#### Quarto Documents

```bash
quarto render sample_Quarto.qmd --to html   # Render to HTML
quarto render sample_Quarto.qmd --to pdf    # Render to PDF
quarto render sample_Quarto.qmd             # Render all formats specified in YAML
```

#### LaTeX Documents

```bash
pdflatex sample_LaTeX.tex   # Compile with pdfLaTeX
```

Or use the VS Code LaTeX Workshop extension:

- `Ctrl+Alt+B` (build) or `Ctrl+Alt+V` (view PDF)

tlmgr install package-name

### File Structure Recommendations

```text
your-manuscript/
├── .devcontainer/          # Dev container configuration
├── manuscript.qmd          # Main Quarto manuscript
├── manuscript.tex          # LaTeX version (if needed)
├── references.bib          # Bibliography file
├── figures/                # Images and plots
├── data/                   # Raw data files
├── scripts/                # Analysis scripts
└── PDF/                    # Generated PDFs (auto-created)
```

## 📝 Creating Your Manuscript (with data analysis)

### Starting with Quarto

Create a new `.qmd` file based on `sample_Quarto.qmd`.

Configure YAML header:

```yaml
---
title: "Your Manuscript Title"
author: "Your Name"
date: today
format:
  pdf:
    documentclass: article
    toc: true
    number-sections: true
  html:
    toc: true
    code-fold: true
bibliography: references.bib
---
```

Write content with executable code:

```markdown
## Introduction

Your introduction here...

## Methods

```{python}
import pandas as pd
# Your analysis code
```
```

## Results

The analysis shows that...

## Working with LaTeX

- LaTeX files are fully supported with syntax highlighting
- Use `Ctrl+Alt+B` to build PDFs
- PDFs automatically open in VS Code tabs
- Auxiliary files are cleaned up automatically

## 🛠 Customization

### Adding Packages

- **Python packages:**

  ```bash
  pip install package-name
  ```

- **R packages:**

  ```r
  install.packages("package-name")
  ```

- **LaTeX packages:**

  LaTeX packages are installed automatically when needed, or manually:

  ```bash
  tlmgr install package-name
  ```

### Modifying Dev Container

Edit `.devcontainer/devcontainer.json` to:

- Add more VS Code extensions
- Install additional software in `postCreateCommand`
- Change VS Code settings

## 🔍 Troubleshooting

### Common Issues

- **Codespace won't start:**
  - Wait a few minutes for initial setup
  - Try refreshing the browser page
  - If the Docker image `ghcr.io/mcanouil/quarto-codespaces:latest` is not found, check if the image exists or update the devcontainer.json
- **Quarto/LaTeX/R not available:**
  - The devcontainer may not have been properly built
  - Try rebuilding the container: Command Palette → "Dev Containers: Rebuild Container"
  - Check that the Docker image exists and is accessible
- **LaTeX compilation fails:**
  - Check the "Problems" panel in VS Code for specific errors
  - Missing packages are usually auto-installed, but may need a second compile
- **Python/R code not executing:**
  - Ensure Jupyter is running (should start automatically)
  - Try restarting the kernel: Command Palette → "Jupyter: Restart Kernel"
- **PDF not opening:**
  - Check that the file was created in the `./PDF` directory
  - Use Command Palette → "LaTeX Workshop: View PDF" to force open
  - Use Command Palette → "LaTeX Workshop: View PDF" to force open

## Getting Help

- Check the [Quarto documentation](https://quarto.org/docs/)
- Browse [LaTeX Workshop extension docs](https://github.com/James-Yu/LaTeX-Workshop)
- Open an issue in this repository

## 📄 Sample Files

- `sample_Quarto.qmd`: Minimal Quarto document with Python code and math
- `sample_LaTeX.tex`: Basic LaTeX document template

These demonstrate the dev container capabilities and serve as starting templates.

## 📜 License

This project is licensed under the MIT License - see the LICENSE file for details.

The MIT License allows you to freely use, modify, and distribute this dev container configuration while providing no warranties or liability.
