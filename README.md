# freebird.sql-developer.ldm

Module version **v1.3.0** (tag `v1.3.0`).

BIRD's logical data model (LDM and ELDM, BIRD 6.8.1, November 2026 release) as SQL Developer CSVs, with its links to the input layer 6.8.1: what BIRDBench's LDM import reads, e.g. to draw the LDM discriminator tree.

## Import

Import this repository at `v1.3.0` with the SMCubes Studio module importer (`prototype_repo_manifest.json`),
like the input layer's SQL Developer module. Its files land in a workspace's `resources/ldm/`.
The module has no dependencies.

On a BIRDBench, `resources/ldm/` holding these files lets the Testing menu's LDM discriminator tree be built
without setting the instance up from the LDM (the input layer and the data stay as they are).

## Files

| File | Rows |
| --- | ---: |
| `resources/ldm/DM_AVT.csv` | 27,749 |
| `resources/ldm/DM_Attributes.csv` | 3,362 |
| `resources/ldm/DM_Classification_Types.csv` | 27 |
| `resources/ldm/DM_Domain_AVT.csv` | 10,806 |
| `resources/ldm/DM_Domains.csv` | 559 |
| `resources/ldm/DM_Entities.csv` | 751 |
| `resources/ldm/DM_Logical_To_Native.csv` | 1,020 |
| `resources/ldm/DM_Mappings.csv` | 6,772 |
| `resources/ldm/DM_Relations.csv` | 678 |
| `resources/ldm/arcs.csv` | 470 |

## Source

The ECB's November 2026 BIRD release, (E)LDM 6.8.1, SQL Developer files:
https://www.ecb.europa.eu/stats/ecb_statistics/co-operation_and_standards/reporting/html/BIRD__E_LDM_SQL_developer_files_6_8_1.zip

Input layer links (`DM_Mappings.csv`): the release's LDM to IL lineage in the BIRD website's metadata export of the same release (https://bird.ecb.europa.eu, 11 December 2026).

The ECB publishes the logical data model as a SQL Developer Data Modeler design. These CSVs were read from that
design in the layout SQL Developer's reporting export uses, the layout of the BIRD 6.5 export BIRDBench has read
so far; the reader was checked by converting the 6.5 design and comparing with that export.
