# Profilazione degli Stili di Vita e Rischio Obesità
**Analisi esplorativa e clustering delle abitudini quotidiane e delle condizioni fisiche**

## Panoramica
Questo progetto analizza la relazione tra abitudini alimentari, attività fisica, utilizzo dei trasporti e caratteristiche demografiche per individuare profili comportamentali ricorrenti nella popolazione.

Il progetto utilizza il dataset *Estimation of Obesity Levels Based On Eating Habits and Physical Condition* (UCI Machine Learning Repository) e combina analisi esplorativa (EDA), visualizzazione dei dati, clustering non supervisionato e una controprova supervisionata.

**Domanda di ricerca:** è possibile individuare gruppi di individui che presentano stili di vita simili e verificare se tali profili comportamentali corrispondono alle diagnosi cliniche basate sul BMI?

## Dati e metodologia

| Elemento | Descrizione |
| :--- | :--- |
| **Dataset** | Estimation of Obesity Levels Based On Eating Habits and Physical Condition (UCI) |
| **Osservazioni** | 2.111 soggetti |
| **Variabili originali** | 17 (abitudini alimentari, attività fisica, dati fisici e demografici) |
| **Clustering** | K-Means (`K = 7`) |
| **Visualizzazione multidimensionale** | PCA (Principal Component Analysis) |
| **Controprova supervisionata** | Random Forest Classifier (Accuratezza: 95,5%) |

Le attività principali comprendono il controllo della qualità del dataset, l'analisi delle distribuzioni delle variabili, il confronto tra abitudini quotidiane e classi cliniche, la codifica e standardizzazione delle feature, l'applicazione di K-Means (con e senza normalizzazione), la proiezione tramite PCA e il confronto con le etichette reali tramite Silhouette Score, Adjusted Rand Index (ARI) e Random Forest.

## Risultati principali
L'analisi individua sette profili comportamentali descrittivi (ottenuti sui dati normalizzati):

| Cluster | Profilo interpretativo |
| :--- | :--- |
| **C0** | Nicchia bici/moto (~75 kg) |
| **C1** | Donne normopeso (~60 kg) |
| **C2** | Uomini giovani mezzi pubblici |
| **C3** | Attivi a piedi (~71 kg) |
| **C4** | Donne obesità (~114 kg) |
| **C5** | Giovani attive (~62 kg) |
| **C6** | Adulti ~34 anni in auto |

* **Impatto della normalizzazione (`Silhouette` e `ARI`):**
  * **Senza normalizzazione (`Silhouette = 0,445` | `ARI = 0,315`):** I cluster appaiono più separati e più vicini alle diagnosi cliniche solo perché la scala del **Peso** domina sulle altre variabili.
  * **Con normalizzazione (`Silhouette = 0,132` | `ARI = 0,214`):** Dando lo stesso peso a tutte le variabili, la separazione cala (tipico dei dati comportamentali sovrapposti) e la concordanza con il BMI diminuisce, facendo emergere gruppi basati sugli **stili di vita reali**.
* **Verifica supervisionata (`Accuratezza = 95,5%`):** Un classificatore Random Forest prevede quasi perfettamente la diagnosi medica affidandosi soprattutto al **Peso**, confermando che le classi cliniche dipendono dalla formula matematica del BMI mentre solo il clustering normalizzato fa emergere le abitudini quotidiane.

## Conclusioni e limiti
I risultati suggeriscono che nel dataset esistono profili ricorrenti di stile di vita indipendenti dal solo peso corporeo, ma non costituiscono una diagnosi medica né permettono di prevedere l'insorgenza clinica dell'obesità.

Bisogna inoltre considerare tre limiti dei dati:
* I cluster non sono nettamente separati ma si sovrappongono in parte.
* La maggior parte dei partecipanti sono studenti universitari giovani.
* Le risposte sulle abitudini sono auto-dichiarate tramite questionario.

## Documentazione
* [Presentazione del progetto](docs/)
* [Notebook di analisi](notebooks/)

## References

### Dataset & Clinical Classification (BMI)
1. **Dataset:** [UCI Machine Learning Repository – Estimation of Obesity Levels Dataset](https://archive.ics.uci.edu/dataset/544/estimation+of+obesity+levels+based+on+eating+habits+and+physical+condition)
2. **Dataset Paper:** [Palechor, F. M., & de la Hoz Manotas, A. (2019). *Dataset for estimation of obesity levels based on eating habits and physical condition in individuals from Colombia, Peru and Mexico*. Data in Brief, 25, 104344.](https://doi.org/10.1016/j.dib.2019.104344)
3. **BMI Clinical Thresholds:** [World Health Organization (WHO). (2000). *Obesity: preventing and managing the global epidemic* (WHO Technical Report Series 894).](https://iris.who.int/handle/10665/42330)

### Preprocessing & Data Balancing
4. **SMOTE (Synthetic Data):** [Chawla, N. V., Bowyer, K. W., Hall, L. O., & Kegelmeyer, W. P. (2002). *SMOTE: Synthetic Minority Over-sampling Technique*. Journal of Artificial Intelligence Research, 16, 321–357.](https://doi.org/10.1613/jair.953)
5. **Library & Preprocessing (`StandardScaler`, `OneHotEncoder`):** [Pedregosa, F., et al. (2011). *Scikit-learn: Machine Learning in Python*. Journal of Machine Learning Research, 12, 2825–2830.](https://jmlr.org/papers/v12/pedregosa11a.html)

### Clustering & Dimensionality Reduction
6. **K-Means:** [MacQueen, J. B. (1967). *Some methods for classification and analysis of multivariate observations*. Proceedings of the 5th Berkeley Symposium on Mathematical Statistics and Probability, 1, 281–297.](https://projecteuclid.org/ebooks/berkeley-symposium-on-mathematical-statistics-and-probability/Proceedings-of-the-Fifth-Berkeley-Symposium-on-Mathematical-Statistics-and/chapter/Some-methods-for-classification-and-analysis-of-multivariate-observations/bsmsp/1200512992)
7. **Silhouette Score:** [Rousseeuw, P. J. (1987). *Silhouettes: a graphical aid to the interpretation and validation of cluster analysis*. Journal of Computational and Applied Mathematics, 20, 53–65.](https://doi.org/10.1016/0377-0427(87)90125-7)
8. **PCA (Principal Component Analysis):** [Jolliffe, I. T. (2002). *Principal Component Analysis* (2nd ed.). Springer.](https://doi.org/10.1007/b98835)

### Evaluation, Decision Trees & Supervised Classification
9. **Decision Trees (CART):** [Breiman, L., Friedman, J., Stone, C. J., & Olshen, R. A. (1984). *Classification and Regression Trees*. CRC Press.](https://doi.org/10.1201/9781315139470)
10. **Adjusted Rand Index (ARI):** [Hubert, L., & Arabie, P. (1985). *Comparing partitions*. Journal of Classification, 2(1), 193–218.](https://doi.org/10.1007/BF01908075)
11. **Random Forest:** [Breiman, L. (2001). *Random Forests*. Machine Learning, 45(1), 5–32.](https://doi.org/10.1023/A:1010933404324)
