# Shell Company Risk Analysis

AI-assisted analysis of shell-company risk indicators using open corporate registry data.

An academic research project at the intersection of **law and technology**, by Akarsh Tiwari, Madan Mohan Malaviya University of Technology (MMMUT), Gorakhpur, India.

> **Status:** Early stage. The structure below describes the planned work. Sections will be updated as the project progresses.

## Research Question

Which registry-level features best predict shell-company behaviour, and how do they differ across jurisdictions?

## Why This Matters

Shell companies are widely used for tax evasion, money laundering, and hiding beneficial ownership. Manual investigation doesn't scale, and students and independent researchers often lack structured, comparable cross-border company data. This project explores whether open registry data plus machine learning can surface risk patterns, and what those patterns say about gaps in corporate disclosure law.

## Approach

1. **Data collection:** Company records from open corporate data sources (see [Data Sources](#data-sources)).
2. **Feature engineering:** Registry-level risk indicators, including:
   - Many companies sharing one registered address
   - Director/officer overlap across entities
   - Dormant, inactive, or short-lived companies
   - Mismatch between company age and activity
   - Opaque or multi-layered ownership chains
3. **Modelling:** Clustering, anomaly detection, and graph-based analysis of address and director networks.
4. **Evaluation:** Testing against publicly documented shell-company cases from published investigations.
5. **Legal analysis:** Mapping findings to corporate disclosure and beneficial ownership requirements in each jurisdiction.

## Data Sources

| Source | Use | Licence |
|---|---|---|
| [OpenCorporates](https://opencorporates.com) | Company registry data across jurisdictions (pending access) | Open Database License / share-alike, attribution required |
| [UK Companies House](https://developer.company-information.service.gov.uk/) | Company and officer data | Open Government Licence |
| [GLEIF](https://www.gleif.org/) | Legal Entity Identifier data | CC0 |
| [OpenOwnership](https://www.openownership.org/) | Beneficial ownership data | Open licence |

**Raw data is not stored in this repository.** Scripts download data directly from each source, in line with their terms.

## Repository Structure

```
shell-company-risk-analysis/
├── data/               # Placeholder only; raw data is gitignored
├── notebooks/          # Exploratory analysis
├── src/
│   ├── collect/        # API / bulk data loaders
│   ├── features/       # Risk indicator computation
│   └── models/         # Clustering, anomaly detection, graph analysis
├── results/            # Derived, aggregated outputs only
├── paper/              # Research paper drafts
├── requirements.txt
└── README.md
```

## Getting Started

```bash
git clone https://github.com/<your-username>/shell-company-risk-analysis.git
cd shell-company-risk-analysis
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file for API keys (never commit this):

```
OPENCORPORATES_API_KEY=your_key_here
COMPANIES_HOUSE_API_KEY=your_key_here
```

## Responsible Use

- Outputs are **risk indicators for research**, not accusations. A flagged company is not necessarily a shell company or engaged in wrongdoing.
- This project will not publish lists of named companies or individuals as shell companies or wrongdoers.
- Only aggregated and derived data is released. Raw records are not redistributed beyond what each source's licence allows.

## Outputs

- [ ] Open-source code and methodology (this repository)
- [ ] Derived dataset, released under a share-alike licence (Zenodo/Kaggle with DOI)
- [ ] Research paper on findings and legal/policy implications (preprint on SSRN/arXiv, then journal submission)

## Attribution

This project uses data from [OpenCorporates](https://opencorporates.com), licensed under the [Open Database License](https://opendatacommons.org/licenses/odbl/). Attribution to OpenCorporates is included in this repository, the paper, and all visualisations, as required by their [licence terms](https://opencorporates.com/legal/licence).

## Licence

- **Code:** MIT License
- **Derived data and findings:** Open share-alike licence (e.g. ODbL or CC BY-SA), compatible with source data terms

## Author

**Akarsh Tiwari**
Student, Madan Mohan Malaviya University of Technology (MMMUT), Gorakhpur
Supervisor: [Prof. / Dr. Name, Department]
Contact: [university email]

## Contributing

Suggestions, issues, and pull requests are welcome, especially from researchers working on corporate transparency, AML, and legal tech.
# Shell-company-risk-analysis
