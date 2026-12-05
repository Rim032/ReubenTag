# ReubenTag (v0.90)
```
 _______                       __                          ________                  
/       \                     /  |                        /        |                 
$$$$$$$  |  ______   __    __ $$ |____    ______   _______$$$$$$$$/______    ______  
$$ |__$$ | /      \ /  |  /  |$$      \  /      \ /       \  $$ | /      \  /      \ 
$$    $$< /$$$$$$  |$$ |  $$ |$$$$$$$  |/$$$$$$  |$$$$$$$  | $$ | $$$$$$  |/$$$$$$  |
$$$$$$$  |$$    $$ |$$ |  $$ |$$ |  $$ |$$    $$ |$$ |  $$ | $$ | /    $$ |$$ |  $$ |
$$ |  $$ |$$$$$$$$/ $$ \__$$ |$$ |__$$ |$$$$$$$$/ $$ |  $$ | $$ |/$$$$$$$ |$$ \__$$ |
$$ |  $$ |$$       |$$    $$/ $$    $$/ $$       |$$ |  $$ | $$ |$$    $$ |$$    $$ |
$$/   $$/  $$$$$$$/  $$$$$$/  $$$$$$$/   $$$$$$$/ $$/   $$/  $$/  $$$$$$$/  $$$$$$$ |
                                                                           /  \__$$ |
                                                                           $$    $$/ 
                                                                            $$$$$$/
```
**ReubenTag** is a versatile, lightweight desktop GUI utility designed for automated chemical hazard label generation. Through the usage of **PubChemPy**, **FPDF**, and **Tkinter**, researchers and laboratory personnel are able to rapidly retrieve compound properties, extract GHS pictograms, and export ready-to-print PDF label sheets.

![Python Version](https://img.shields.io/badge/python-3.10%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Version](https://img.shields.io/badge/version-0.90-orange)

## Description

This program utilizes an automated lookup pipeline powered by [PubChemPy](https://pubchempy.readthedocs.io/) and [PUG View](https://pubchem.ncbi.nlm.nih.gov/docs/pug-view) to query compound identifiers, resolve CAS numbers, retrieve molecular formulas and weights, and parse official GHS hazard classifications. Retrieved data is dynamically formatted and compiled into multi-page PDF sheets via `fpdf2`, complete with GHS hazard pictograms. Supporting batch semicolon-separated entry, customizable typography, and optional handwritten inventory fields, it serves as a practical, easy-to-use, and free labeling tool for laboratories and chemical stockrooms for labeling reagents stored in everything from 5 mL vials to 4 L containers.

## Features & Settings

### 1. Compound Input & Queue Management
| Feature | Description | Usage Example |
| :--- | :--- | :--- |
| **Single Entry** | Query a compound by common name, IUPAC name, or formula. | `Acetic acid`, `ethanoic acid` or `CH3COOH` |
| **Batch Entry** | Queue multiple compounds simultaneously using semicolon delimiters. | `Pyridine; Dimethyl mercury; Acetic anhydride` |

### 2. Label Customization Menu (`Settings`)
| Setting | Range / Options | Description |
| :--- | :--- | :--- |
| **Font Size** | `8` – `16` pt (Default: `11`) | Adjusts the primary text size for compound names, CAS numbers, and formulas. |
| **Image Size** | `10` – `18` (Default: `14`) | Scales the rendered dimensions of the GHS hazard pictograms. |
| **Font Selection** | `Times`, `Arial`, `Courier`, `Helvetica` | Sets the typeface used across the generated PDF label sheet. |
| **Include Written Segments** | Toggle (`True` / `False`) | Appends blank write-in fields for *Manufacturer*, *Date Received*, *Purity*, *Storage Temp.*, and *Notes*. |

---

**Example Batch Input:**
Enter multiple reagents separated by semicolons into the main entry field, click **Add**, configure layout options in **Settings**, and click **Save** to export:
```text
Tetrahydrofuran; Allyl bromide; NaBH3CN; 1,4-diaminobutane; 7-Methoxy-1-tetralone; LiOH; Sodium sulfate
