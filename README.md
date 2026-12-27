<a className="gh-badge" href="https://datahub.io/core/dermatology"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

Nearly all of the 366 patients had red, scaly skin, whichever of six look-alike diseases they had, so telling them apart usually takes a biopsy. Psoriasis is the most common, with 112 cases. Each patient has 10 clinical and 22 microscope features scored 0 to 3, plus age and family history, from a medical school in Ankara, Turkey; it is used to train models that diagnose skin disease.

## Data

This dataset was found on [OpenML - dermatology](https://www.openml.org/d/35)

Original owners: 

* Nilsel Ilter, M.D., Ph.D., 
Gazi University, 
School of Medicine 
06510 Ankara, Turkey

* H. Altay Guvenir, PhD., 
Bilkent University,
Department of Computer Engineering and Information Science,
06533 Ankara, Turkey

Donor: 
* H. Altay Guvenir, 
Bilkent University, 
Department of Computer Engineering and Information Science, 
06533 Ankara, Turkey

Data is located in directory `data`

`data/dermatology.csv`

### Attribute information

#### Class
* 1: psoriasis
* 2: seboreic dermatitis
* 3: lichen planus
* 4: pityriasis rosea
* 5: cronic dermatitis
* 6: pityriasis rubra pilaris

#### Family history:
* 1: if any of these diseases has been observed in the family
* 0: otherwise

#### Age:
* Represents the age of the patient
* Empty for the 8 patients whose age the source marks as missing (`?`). One patient (a psoriasis case) has age 0 in the source file; the source does not say whether that is an infant or an unrecorded age, so it is kept as 0.

#### All other attributes:
* 0: feature not present
* 1, 2 indicate the relative intermediate values
* 3 indicates the largest amount possible

## Preparation

Scripts are in directory `scripts`

`scripts/main.py`

## Licence
The UCI Machine Learning Repository, where the data were first published, gives this [dataset](https://archive.ics.uci.edu/dataset/33/dermatology) under the [Creative Commons Attribution 4.0 International licence](https://creativecommons.org/licenses/by/4.0/). Credit: Ilter and Guvenir, Dermatology, UCI Machine Learning Repository.
