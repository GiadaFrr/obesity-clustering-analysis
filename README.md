# Profilazione degli Stili di Vita e Rischio Obesità
**Analisi esplorativa e clustering delle abitudini quotidiane e delle condizioni fisiche**

*Progetto per l'esame di Principi e Modelli della Percezione — Università degli Studi di Milano (UNIMI)*  
**Autori:** Giulia Forlì, Giada Francia, Joel Alvarez

---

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

- **Impatto della normalizzazione (`Silhouette` e `ARI`):**
  - **Senza normalizzazione (`Silhouette = 0,445` | `ARI = 0,315`):** I cluster appaiono più separati e più vicini alle diagnosi cliniche solo perché la scala del **Peso** domina sulle altre variabili.
  - **Con normalizzazione (`Silhouette = 0,132` | `ARI = 0,214`):** Dando lo stesso peso a tutte le variabili, la separazione cala (tipico dei dati comportamentali sovrapposti) e la concordanza con il BMI diminuisce, facendo emergere gruppi basati sugli **stili di vita reali**.
- **Verifica supervisionata (`Accuratezza = 95,5%`):** Un classificatore Random Forest prevede quasi perfettamente la diagnosi medica affidandosi soprattutto al **Peso**, confermando che le classi cliniche dipendono dalla formula matematica del BMI mentre solo il clustering normalizzato fa emergere le abitudini quotidiane.

## Conclusioni e limiti
I risultati suggeriscono che nel dataset esistono profili ricorrenti di stile di vita indipendenti dal solo peso corporeo, ma non costituiscono una diagnosi medica né permettono di prevedere l'insorgenza clinica dell'obesità.

Bisogna inoltre considerare quattro limiti dei dati:
- **Dati sintetici (SMOTE):** Il 77% delle osservazioni è generato artificialmente per bilanciare le 7 fasce cliniche (solo 498 casi sono reali).
- **Sovrapposizione dei gruppi:** I cluster non sono nettamente separati ma sfumano l'uno nell'altro.
- **Campione giovane e locale:** La maggior parte dei partecipanti sono studenti universitari giovani del Sud America.
- **Dati auto-dichiarati:** Le risposte sulle abitudini sono raccolte tramite questionario online e possono essere soggette a imprecisioni.

## Tecnologie utilizzate
- **Ambiente:** Google Colab (Python 3)
- **Librerie principali:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`

## Documentazione
- [Presentazione del progetto](docs/)
- [Notebook di analisi](notebooks/)

## References

### Dataset e Classificazione Clinica (BMI)
1. **Dataset:** [UCI Machine Learning Repository – Estimation of Obesity Levels Dataset](https://archive.ics.uci.edu/dataset/544/estimation+of+obesity+levels+based+on+eating+habits+and+physical+condition)
2. **Dataset Paper:** [Palechor, F. M., & de la Hoz Manotas, A. (2019). *Dataset for estimation of obesity levels based on eating habits and physical condition in individuals from Colombia, Peru and Mexico*. Data in Brief, 25, 104344.](https://doi.org/10.1016/j.dib.2019.104344)
3. **BMI Formula & Clinical Thresholds:** [World Health Organization (WHO) – Body Mass Index (BMI)](https://www.who.int/data/gho/data/themes/topics/topic-details/GHO/body-mass-index)

### Preprocessing e Bilanciamento Dati
4. **SMOTE (Synthetic Data):** [Chawla, N. V., Bowyer, K. W., Hall, L. O., & Kegelmeyer, W. P. (2002). *SMOTE: Synthetic Minority Over-sampling Technique*. Journal of Artificial Intelligence Research, 16, 321–357.](https://doi.org/10.1613/jair.953)
5. **Scikit-learn Library:** [Pedregosa, F., et al. (2011). *Scikit-learn: Machine Learning in Python*. Journal of Machine Learning Research, 12, 2825–2830.](https://jmlr.org/papers/v12/pedregosa11a.html)
6. **Preprocessing (`StandardScaler` & `OneHotEncoder`):** [Scikit-learn Preprocessing Documentation](https://scikit-learn.org/stable/modules/preprocessing.html)

### Clustering e Riduzione della Dimensionalità
7. **K-Means Clustering:** [Scikit-learn `KMeans` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html) *(MacQueen, 1967)*
8. **Silhouette Score:** [Rousseeuw, P. J. (1987). *Silhouettes: a graphical aid to the interpretation and validation of cluster analysis*. Journal of Computational and Applied Mathematics, 20, 53–65.](https://doi.org/10.1016/0377-0427(87)90125-7)
9. **Principal Component Analysis (PCA):** [Scikit-learn PCA Documentation](https://scikit-learn.org/stable/modules/decomposition.html#pca)

### Valutazione, Alberi Decisionali e Classificazione Supervisionata
10. **Decision Trees (CART):** [Scikit-learn Decision Trees Documentation](https://scikit-learn.org/stable/modules/tree.html)
11. **Adjusted Rand Index (ARI):** [Scikit-learn `adjusted_rand_score` Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.adjusted_rand_score.html) *(Hubert & Arabie, 1985)*
12. **Random Forest:** [Breiman, L. (2001). *Random Forests*. Machine Learning, 45(1), 5–32.](https://doi.org/10.1023/A:1010933404324)
