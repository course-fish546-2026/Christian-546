# <Grant Christian> · FISH 546 project

> I have completely the primary analysis and created the figures for use on the compendium. Read the final report in the compendium folder.
**Course:** FISH 546, Bioinformatics for Environmental Sciences, Autumn 2026 · [course site](https://sr320.github.io/course-fish546-2026/) · [my Project Proposal issue](https://github.com/sr320/course-fish546-2026/issues/<number>)

## Endpoint

By Week 10 I will have a PCA and Admixture plot comparing the 4 separate populations of Sea Grass.

## Repository map

| Path | What |
|---|---|
| `code/` | Scripts and functions that turn data into output |
| `data/raw/` | Raw inputs. **Never committed.** Source and checksums recorded in `data/README.md` |
| `data/processed/` | Small derived tables that are safe to commit |
| `output/` | Tables and figures written by code, one subfolder per week (`output/week03/`) |
| `notebooks/` | One Quarto entry per week: `week01.qmd`, `week02.qmd`, … (start from `_template.qmd`) |
| `docs/` | Final report |
| `fish546.Rproj` | RStudio project file. Open it (**File → Open Project…**) every time you start work |

## Reproducing
All analysis performed using bash and r. Software packages include: FastP, BWA, Stacks, and SNPfiltR. All final figures can be rerun from line 89 after the trimming, alignment, and vcf creation. 

## Data availability

The raw FastQ reads came from Bryan Briones Ortiz, a Post-Doc in Lorenz Hauser's lab. They are names NA "Sample Number." Checksums are created as a part of the project code process.
