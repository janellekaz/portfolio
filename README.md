# A Study of the Study of Octopuses: Research Practices and an Adapted Framework for Assessing Invasiveness

This project examines the 101 most recent *Octopus vulgaris* research articles (2023-2027) identified through Web of Science on August 11, 2026. Using author-coded literature review data, it explores research objectives, methodological approaches, invasiveness, recognition of octopus agency, cognitive and welfare insights, and explicit ethics and welfare recognition. The project also maps the geographical distribution of the publications by primary institutional country.

## Final report

View the [final project report here](final_report.pdf) and the [code to produce it here](final_report.qmd).

The final report presents four figures examining research categories, primary research methods, invasiveness classifications, and the geographical distribution of primary institutional affiliations. The figures are imported from previously exported PNG files in `results/img/`. The report also uses processed data to calculate descriptive statistics, including invasiveness and agency recognition counts. It is rendered from `final_report.qmd`, with citations managed through `references.bib`.

## Data sources

### `data/raw/coded_most_recent_vulgaris.xlsx`

- **Title of the dataset:** Coding of the 101 Most Recent *Octopus vulgaris* Research Articles
- **Source:** Author-generated coding of research articles retrieved from [Web of Science](https://www.webofscience.com/). The six coding variables were assigned manually to each publication.
- **Date of literature download:** August 11, 2026

### `data/raw/Most_recent_country.xlsx`

- **Title of the dataset:** Primary Institutional Countries of the 101 Most Recent *Octopus vulgaris* Research Articles
- **Source:** Author-coded institutional country information for the same publications retrieved from [Web of Science](https://www.webofscience.com/). The dataset contains one primary institutional country per publication, rather than the geographical location of the research itself.
- **Date of literature download:** August 11, 2026

### Natural Earth country boundaries (loaded through R)

- **Title of the dataset:** Natural Earth 1:110m Admin 0 – Countries
- **Source:** [Natural Earth](https://www.naturalearthdata.com/downloads/110m-cultural-vectors/110m-admin-0-countries/), accessed through the `rnaturalearth` R package using `ne_countries(scale = 110, returnclass = "sf")`.
- **Name and location in the repository:** Not stored as a separate file. Country boundaries are loaded directly by `scripts/03_content/spatial_data_visualization.R`.

## Repository structure and contents

- `README.md`: Documents the project, data sources, repository contents, relationships between files, and coding framework.
- `final_report.qmd`: Quarto source for the final report. Reads the processed RDS files and institutional-country spreadsheet, calculates descriptive statistics using inline R code, and incorporates four previously exported figures from `results/img/`.
- `final_report.pdf`: Rendered PDF version of the final report, generated from `final_report.qmd`. Includes the research findings, figures, and references in a format that can be viewed directly on GitHub.
- `final_report.html`: Rendered HTML version of the final report, generated from `final_report.qmd` and linked above.
- `references.bib`: Bibliography used by the Quarto report to format citations and its References section.
- `data/`: Contains the raw author-coded literature data and processed datasets.
  - `data/raw/`: Contains the original Excel datasets used in the analyses.
    - `data/raw/coded_most_recent_vulgaris.xlsx`: Contains 101 publications and six coding variables describing research categories, methods, invasiveness, agency, cognitive/welfare insights, and explicit ethics/welfare recognition. Read by `scripts/01_processing/data_processing.R`.
    - `data/raw/Most_recent_country.xlsx`: Contains the primary institutional country of each of the 101 publications. Read by `scripts/03_content/spatial_data_visualization.R`.
  - `data/processed/`: Contains cleaned and reshaped datasets produced by the data-processing script.
    - `data/processed/recent_vulgaris_clean.rds`: Cleaned paper-level dataset containing 101 observations and seven variables, including a unique paper identifier. Produced by `scripts/01_processing/data_processing.R` and used by `scripts/03_content/exploratory_data_visualization.R` to generate Figures 1, 2, 3, and 5 in that script.
    - `data/processed/recent_vulgaris_ethical_long.rds`: Reshaped dataset containing 202 observations and seven variables. Each of the 101 papers contributes two rows, one per ethical indicator. Produced by `scripts/01_processing/data_processing.R` and used by `scripts/03_content/exploratory_data_visualization.R` to generate Figure 4 in that script.
- `scripts/`: Contains the R scripts used to process, analyze, and visualize the data.
  - `scripts/01_processing/`: Contains data-cleaning and reshaping scripts.
    - `scripts/01_processing/data_processing.R`: Reads `data/raw/coded_most_recent_vulgaris.xlsx`, standardizes column names and whitespace, assigns unique paper identifiers, defines categorical variables, and reshapes the two ethical indicators into long format. Exports `data/processed/recent_vulgaris_clean.rds` and `data/processed/recent_vulgaris_ethical_long.rds`.
  - `scripts/02_analyses/`: Reserved for additional analyses.
  - `scripts/03_content/`: Contains scripts used to produce the project's figures and map.
    - `scripts/03_content/exploratory_data_visualization.R`: Reads both processed RDS files and generates five figures examining research categories, invasiveness, methods, cognitive/welfare insights, explicit ethics/welfare recognition, and agency. Exports the five PNG figures listed below to `results/img/`.
    - `scripts/03_content/spatial_data_visualization.R`: Reads `data/raw/Most_recent_country.xlsx`, standardizes country names, counts publications by country, and joins the counts to Natural Earth country boundaries. Calculates each country's share of publications and exports `results/img/recent_map.png`.
- `results/`: Contains the outputs generated by the visualization scripts.
  - `results/img/`: Contains exported figures in PNG format.
    - `results/img/research_categories_number_papers.png`: Horizontal bar chart showing the number of publications in each primary research category. Produced by `scripts/03_content/exploratory_data_visualization.R`.
    - `results/img/invasiveness_by_research_domain.png`: Stacked bar chart showing the distribution of invasiveness classifications across research categories. Produced by `scripts/03_content/exploratory_data_visualization.R`.
    - `results/img/research_methods_by_domain.png`: Stacked bar chart showing the primary method types used in each research category. Produced by `scripts/03_content/exploratory_data_visualization.R`.
    - `results/img/cognitive_insights_vs_ethical_recognition.png`: Grouped bar chart comparing the presence of cognitive/welfare insights with explicit ethics/welfare recognition. Produced by `scripts/03_content/exploratory_data_visualization.R`.
    - `results/img/agency_recognition.png`: Bar chart showing the number of publications assigned to each of the four agency recognition scores. Produced by `scripts/03_content/exploratory_data_visualization.R`.
    - `results/img/recent_map.png`: World choropleth map showing the geographical distribution of 101 publications across 26 primary institutional countries. Produced by `scripts/03_content/spatial_data_visualization.R`.

## Workflow and reproducibility

Run the scripts from the repository's root directory in the following order:

1. `scripts/01_processing/data_processing.R` to clean and reshape the raw literature coding data.
2. `scripts/03_content/exploratory_data_visualization.R` to generate the five exploratory figures from the processed datasets.
3. `scripts/03_content/spatial_data_visualization.R` to generate the country map. This script uses the raw country dataset and Natural Earth boundaries and can also be run independently of the first two scripts.
4. Render `final_report.qmd` from the repository root using `quarto render final_report.qmd --to html`. This produces `final_report.html`, incorporating the previously exported figures and the calculated summary statistics.

The scripts use relative file paths. The spatial visualization script loads `EVR628tools`, `tidyverse`, `readxl`, `sf`, `rnaturalearth`, and `ggspatial`. The processing workflow uses `readxl`, `janitor`, and tidyverse functions; the exploratory visualization script uses `tidyverse`.

## About the data

The raw literature coding dataset contains one row per publication and six coding variables. The cleaned dataset adds `paper_id` as a unique identifier, resulting in 101 rows and seven variables. The long-format dataset contains 202 rows and seven variables because each paper contributes one row for each of the two ethical indicators; it represents 101 unique publications, not 202 independent studies.

| Variable | Description |
| --- | --- |
| `paper_id` | Unique numeric identifier assigned to each publication. |
| `domain` | Primary research category. |
| `pcwi` | Presence of cognitive/welfare insight (Yes, Incidental, or No). |
| `agency` | Ordered agency recognition score from 0 to 3. |
| `statement` | Explicit ethics/welfare recognition. |
| `method` | Primary research method type. |
| `invasiveness` | Research-associated invasiveness classification (0, A–E, or NA-PM). |

In the long-format dataset, `pcwi` and `statement` are replaced by `ethical_indicator` (the name of the indicator) and `recognition` (its recorded value). All other variables are retained.

## Coding framework

The definitions below document the coding framework used in this version of the repository, including the original 11 research categories, nine primary method types, and NA-PM (PM) classification.

### Primary Research Category

Each study was categorized according to its primary research category, the guiding reason the study was conducted, framed by its title, abstract, methods, and publication context. Where studies touched multiple aims, priority was given to the most explicit or dominant research domain.
1. **Neurobiology & Physiology**
   Investigates nervous system function, motor pathways, sensory processing, endocrine signals, immune systems, or organ-level physiology. Includes brain mapping, neural stimulation, and hormonal manipulation.
2. **Cognition & Behavioral Research**
   Focuses on learning, memory, perception, problem-solving, personality, or decision-making. Typically includes conditioning paradigms, behavioral discrimination tasks, or social interaction experiments under controlled conditions.
3. **Aquaculture & Commercial Rearing**
   Designed to improve the rearing of *O. vulgaris* in captivity for human use. Encompasses growth optimization, hatchery design, dietary trials, larval survival, and production-scale welfare assessments.
4. **Reproductive & Developmental Biology**
   Explores reproduction, maturation, egg development, spawning, embryology, paralarval stages, and life-history traits. May include anatomical or molecular tools but is motivated by understanding natural development rather than rearing outcomes.
5. **Fisheries Management & Commercial Use**
   Research motivated by the harvest, management, processing, quality assessment, authentication, traceability, or commercial use of wild-caught octopuses. Includes stock assessment, yield prediction, harvest regulation, catch analysis, seafood quality and safety, product authentication, and fraud detection.
6. **Environmental & Ecotoxicological Assessment**
   Assesses how external stressors (e.g., pollutants, temperature, pH) impact octopus health, development, or survival. Often includes bioindicator studies and toxicology.
7. **Genomics & Molecular Characterization**
   Driven by gene-level insights: barcoding, transcriptomics, proteomics, gene expression, or evolutionary molecular traits. 
8. **Biomimetics & Technological Design**
   Applies *O. vulgaris* traits (e.g., flexibility, adhesion, neural design) to engineering, robotics, etc. The octopus is used as a model for technical innovation rather than biological insight alone.
9. **Comparative Anatomy & Evolution**
   Seeks phylogenetic, morphological, or functional comparisons across cephalopod or mollusk species. Often includes morphometrics, fossil calibration, and ancestral trait reconstruction.
10. **Ecology & Natural History**
   Motivated by understanding *O. vulgaris* in its natural context. Includes in situ behavioral observation, foraging studies, midden analysis, den ecology, predator-prey relationships, and habitat use. 
11. **Captive Laboratory Husbandry**
   Focused on baseline care and welfare in captivity. Includes tank enrichment, stress indicators, recognition studies, and habitat design aiming to improve well-being in lab environments and aquaria.

### Cognitive/Welfare Insight Coding

- **Yes:** cognition, behavior, health, affective state, or welfare is an explicit aim or central interpretive purpose. 
- **Incidental:** the paper is about something else, but it briefly mentions or interprets findings in a way that bears on cognition, behavior, health, or welfare. 
- **No:** there is no meaningful connection to cognition or wellbeing.

### Explicit Ethics/Welfare Recognition

This variable records whether the publication explicitly recognizes ethics or welfare, including through statements concerning animal ethics or welfare.

### Agency Score Definitions 

- **0 — None:** Octopuses are treated purely as biological specimens or data points. The animal’s actions are not described in terms of choice, autonomy, or intentionality. 
- **1 — Low:** The study mentions behavior but attributes it to automatic responses, reflexes, or physiology. There is no evidence that the animal is treated as an agent with goals, awareness, or problem-solving capacity. 
- **2 — Moderate:** The animal is depicted as capable of initiating actions or adapting behavior in meaningful ways, but this is not the focus of the study. Agency may be inferred rather than acknowledged. 
- **3 — High:** The study explicitly engages with the octopus as a sentient, decision-making being, through discussion of problem-solving, awareness, learning, or individual variation. 

### Primary Method Types

1. **Active/Lethal Post-Mortem Tissue Use**
   Involves the deliberate sacrifice of animals for the purpose of tissue extraction. 
2. **Captive Behavioral Experimentation**
   Research conducted in controlled environments that introduces tasks, stimulus, or manipulation to provoke measurable behavioral responses. 
3. **Captive Behavioral Observation**
   Observational studies conducted in laboratory or aquarium settings where animals are not manipulated, but their spontaneous behaviors are recorded in captivity.
4. **Captive Rearing & Physiological Monitoring**
   Studies that involve raising octopuses from eggs or paralarvae under controlled conditions and include monitoring of growth, development, reproduction, or physiological parameters.
5. **In Vivo Surgical / Physiological Intervention**
   Highly invasive methods involving live surgery, electrode implantation, or in vivo physiological manipulation of conscious or anesthetized animals. Typically scored with high invasiveness.
6. **Literature Review / Data Synthesis / Meta-Analysis**
   No animals are used. Non-empirical works that integrate existing findings from multiple sources to draw theoretical or comparative insights or quantitative reviews that statistically re-analyze data from multiple empirical studies.
7. **Observation In-Situ**
   Non-invasive field-based studies observing wild octopuses in their natural habitats. Examples include diver observations, midden analysis, or in situ ethology.
8. **Post-Mortem Tissue Use**
   Use of deceased animals not actively killed for the study. Tissue samples may come from fisheries or other sources. 
9. **Tagging & Release Monitoring**
   Involves the temporary capture of animals for tagging, followed by release. Tracking may be passive (e.g., via environmental sensors) or involve recapture.


### Invasiveness Scoring Framework (0, NA-PM, A–E)
For visualization and reporting, the classification `NA-PM` is displayed as `PM` (pre-existing post-mortem). This is a labeling change only and does not alter the underlying classification or the number of publications assigned to the category.
To evaluate the degree of research-attributable intervention experienced by *Octopus vulgaris*, each study was assigned an invasiveness score adapted from the Canadian Council on Animal Care framework. Scores reflect procedures conducted for the purposes of the research rather than harms that occurred independently of the study. When multiple procedures were performed, the study was assigned the score corresponding to the most invasive research-attributable procedure.

**0 — No Animal Used**

No living or dead animal specimen was directly used in the study. Includes literature reviews, meta-analyses, modeling, analyses of previously generated datasets, and other forms of secondary data analysis.

**NA-PM — Pre-existing Post-Mortem**

Uses whole animals, body parts, tissues, or other biological material from animals that were already deceased and whose capture or death occurred independently of the research. The study did not cause, commission, request, or otherwise induce the capture or killing of the animals.
Examples include specimens obtained from existing commercial seafood supply chains, retail markets, routine fishery landings, strandings, museum collections, or previously archived tissues, provided that the animals were not collected or killed specifically at the researchers' request.
Post-Mortem is not positioned on the ordinal invasiveness scale because the animal was already deceased before its involvement in the study. It therefore indicates the absence of research-attributable live-animal intervention rather than a particular degree of invasiveness.

**A — Non-Contact In Situ**

Research involving free-living animals without capture, handling, restraint, confinement, or direct physical manipulation. Includes diver observations, underwater video, den or midden observations, remote monitoring, and environmental DNA sampling where octopuses are not contacted.

**B — Non-Invasive Contained**

Living animals are temporarily maintained, contained, or observed under human-controlled conditions without invasive manipulation. Animals must be explicitly reported as released following the study. Includes temporary holding or short-term behavioral observation where no invasive procedure is performed.

**C — Minor Intervention**

Living animals undergo brief handling, restraint, tagging, non-lethal biological sampling, or comparable minor procedures, with explicit evidence that animals were subsequently released. Anesthesia or other appropriate mitigation should be used where relevant to the procedure.

**D — Moderate to Severe Intervention**

Research involves substantial or prolonged interference with the animal, including long-term captivity, invasive physiological procedures, surgery, substantial tissue sampling, experimental manipulations with meaningful potential for pain or distress, or euthanasia for research purposes. Animals whose capture or killing was specifically caused, commissioned, or requested by the research are included in this category when mortality occurs, regardless of whether researchers themselves performed the capture or killing.

**E — Extreme Intervention**

Research involves severe procedures with substantial potential for pain, distress, injury, or prolonged impairment without appropriate anesthesia, analgesia, or other mitigation. Examples may include severe noxious stimulation, lesions, paralysis, or comparable interventions performed without adequate pain mitigation.
