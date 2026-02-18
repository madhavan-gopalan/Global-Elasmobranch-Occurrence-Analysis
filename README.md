# Global-Elasmobranch-Occurrence-Analysis
## Analytical Workflow

```mermaid
flowchart TD

A[Raw Occurrence Dataset - Marine Elasmobranch Records] --> B[Data Cleaning]

B --> B1[Remove Missing Species and Order]
B --> B2[Remove Missing Coordinates]
B --> B3[Remove Duplicates]

B3 --> C[Taxonomic Classification]

C --> C1[Define Shark Orders]
C --> C2[Classify as Shark or Ray Skate]

C2 --> D[Convert to Spatial Object sf - WGS84 EPSG 4326]

D --> E[Descriptive Statistics]

E --> E1[Total Records]
E --> E2[Species Richness]
E --> E3[Order Level Summary]
E --> E4[Top 10 Species Contribution]

E --> F[Diversity Analysis]

F --> F1[Shannon Index]
F --> F2[Simpson Index]
F --> F3[Rarefaction Curves]

D --> G[Spatial Analysis]

G --> G1[Global Occurrence Map]
G --> G2[Create 2 Degree Grid]
G2 --> G3[Spatial Join]
G3 --> G4[Count Records per Grid Cell]
G4 --> G5[Log Transformed Sampling Intensity Map]

E --> H[Generate Tables CSV and XLSX]
G --> I[Generate Figures PNG]

H --> J[Manuscript Tables]
I --> K[Manuscript Figures]
