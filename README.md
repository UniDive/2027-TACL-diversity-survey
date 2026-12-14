TACL diversity survey - paper analysis
-----------------
This repository is related to the TACL paper:
  * Louis Estève, Marie-Catherine de Marneffe, Nurit Melnik, Agata Savary, Olha Kanishcheva. _A survey of diversity quantification in natural language processing: The why, what, where and how_. To appear in the Transactions of the Association of Computational Linguistics.

The repository contains the details of the manual analysis of over 300 papers from the ACL Anthology in 2019-mid-2024, containing _diversity_ or _diverse_ in their titles. This manual analysis underlies the construction of a unified NLP-specific framework aimed at conceptualizing and systematizing diversity quantification in NLP.
The team of paper annotators consists of:
* Louis Estève
* Marie-Catherine de Marneffe
* Nurit Melnik
* Agata Savary
* Olha Kanishcheva
* Irina Lobzhanidze
* Giedrė Valūnaitė Oleškevičienė

The correspondance between the column entitled _HOW: Family of diversity measures_ and the families of measures descrobed in the paper is the following:
 * Mesures **conforming** to [(Stirling, 2007)](https://doi.org/10.1098/rsif.2007.0213).

| Paper        | Spreadheet                |
|--------------|---------------------------|
| dRichness    | richness                  |
| dBalance     | balance                   |
| dEntropy     | entropy                   |
| dVBOth       | variety-balance-other     |
| dAvePairwise | average-paitwise-distance |
| dVolume      | volume                    |
| dDistOth     | distance-other            |
|--------------|---------------------------|

 * Mesures **non-conforming** to [(Stirling, 2007)](https://doi.org/10.1098/rsif.2007.0213).

| Paper        | Spreadheet                     |
|--------------|--------------------------------|
| dRelOverlap  | overlap                        |
| dRelDistrib  | distance-between-distributions |                   |
| dRelDist     | entropy                        |
| dTTR         | type-token-ratio               |
| dHuman       | human                          |
| dOther       | other                          |
|--------------|--------------------------------|
