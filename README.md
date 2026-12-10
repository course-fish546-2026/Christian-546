# <Grant Christian> · FISH 546 project

> I have completely the primary analysis and created the figures for use on the compendium. Read the final report in the compendium folder.
**Course:** FISH 546, Bioinformatics for Environmental Sciences, Autumn 2026 · [course site](https://sr320.github.io/course-fish546-2026/) · [my Project Proposal issue](https://github.com/sr320/course-fish546-2026/issues/<number>)

## Endpoint

I have completed a PCA and Admix plot visually comparing the four reference populations of seagrass. Full code available at code/project_analysis.qmd

Read my compendium here: https://course-fish546-2026.github.io/Christian-546/compendium/README.html

## Repository map

| Path | What |
|---|---|
| `code/` | Scripts and functions that turn data into output |
| `data/raw/` | Raw inputs for the project. **Never committed.** Source and checksums recorded in `data/README.md` |
| `output/` | Tables and figures written by code, one subfolder per week except for weeks 3, 7, and 9. Week 3 was transformed into project.analysis.qmd, and weeks 7 and 9 had no formal output analysis (`output/week03/`) |
| `notebooks/` | One Quarto entry per week: `week01.qmd`, `week02.qmd`, … (start from `_template.qmd`) |
| `compendium/` | Final compendium |
| `fish546.Rproj` | RStudio project file. Open it (**File → Open Project…**) every time you start work |

## Reproducing
All analysis performed using bash and r. Software packages include: FastP, BWA, Stacks, and SNPfiltR. All final figures can be rerun from line 89 in the project_analysis.qmd file after the trimming, alignment, and vcf creation. All steps 

## Data availability

The raw FastQ reads came from Dr. Bryan Briones Ortiz, a Post-Doc in Lorenz Hauser's lab. They are named NA "Sample Number." Checksums are created as a part of the project code process.
