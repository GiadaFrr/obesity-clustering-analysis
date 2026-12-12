# Oltre la Bilancia: Profilazione degli Stili di Vita e Rischio Obesità
**Analisi della stima di obesità basata su abitudini alimentari e condizioni fisiche**

*Progetto per l'esame di Principi e Modelli della Percezione — Università degli Studi di Milano (UNIMI)*  
**Autori:** Giulia Forlì, Giada Francia, Joel Alvarez

---

## Panoramica
Questo progetto analizza la relazione tra abitudini alimentari, attività fisica, utilizzo dei trasporti e caratteristiche demografiche per individuare profili comportamentali ricorrenti nella popolazione.

L'analisi utilizza il dataset *Estimation of Obesity Levels Based On Eating Habits and Physical Condition* (UCI Machine Learning Repository) e combina analisi esplorativa (EDA), visualizzazione multidimensionale, clustering non supervisionato (K-Means) e classificazione supervisionata (Random Forest) con una verifica critica su dati sintetici (SMOTE) e variabili antropometriche.

**Domanda di ricerca:** è possibile individuare gruppi di individui che presentano stili di vita simili e verificare se le sole abitudini bastano a riconoscere le diagnosi cliniche basate sul BMI?

## Dati e metodologia

| Elemento | Descrizione |
| :--- | :--- |
| **Dataset** | Estimation of Obesity Levels Based On Eating Habits and Physical Condition (UCI) |
| **Osservazioni** | 2.111 soggetti (498 casi reali + 1.613 profili sintetici generati tramite SMOTE) |
| **Variabili** | 16 variabili descrittive + 1 variabile target (`NObeyesdad`, 7 fasce cliniche BMI) |
| **Preprocessing** | Encoding ordinale (`0–3`), `OneHotEncoder` (variabili nominali), `StandardScaler` |
| **Clustering** | K-Means (`K = 7`, con e senza `Weight`/`Height`) con interpretazione tramite Decision Tree e PCA |
| **Classificazione** | Random Forest Classifier (con e senza `Weight`/`Height`, su dataset completo e soli dati reali) |

Le attività principali comprendono il controllo della qualità del dataset, l'analisi esplorativa delle distribuzioni e delle correlazioni, la codifica e standardizzazione delle feature, l'applicazione di K-Means (sia completo sia sulle sole abitudini), la proiezione tramite PCA (Biplot e spazio 2D), la matrice di contingenza con Adjusted Rand Index (ARI) e l'analisi di robustezza del Random Forest.

## Risultati principali

### 1. Segmentazione K-Means (`K = 7`)

#### A. Clustering completo (con Peso e Altezza — `Silhouette = 0,132`, `ARI = 0,214`)
L'analisi individua sette profili descrittivi sui dati standardizzati:

| Cluster | Profilo interpretativo | Caratteristiche principali |
| :--- | :--- | :--- |
| **C0** | Nicchia bici/moto (~75 kg) | 18 individui, età ~26 anni, 89% uomini (61% moto, 39% bici) |
| **C1** | Donne normopeso (~60 kg) | 468 individui, età ~21 anni, 84% donne, 96% mezzi pubblici |
| **C2** | Uomini giovani sui mezzi pubblici (~92 kg) | 716 individui, età ~22 anni, 97% uomini, 92% mezzi pubblici |
| **C3** | Attivi a piedi (~71 kg) | 56 individui, età ~22 anni, 62% uomini, 100% a piedi |
| **C4** | Donne obese (~114 kg) | 390 individui, età ~23 anni, 100% donne, poco sport, molte verdure |
| **C5** | Giovani attive (~62 kg) | 87 individui, età ~23 anni, 76% donne, tanto sport, molte verdure |
| **C6** | Adulti in auto (~91 kg) | 376 individui, età ~34 anni, 61% uomini, ~99% in auto |

- **Sovrapposizione tra cluster e diagnosi cliniche (`ARI = 0,214`):** A eccezione dell'obesità di Tipo III (322 su 324 concentrati in `C4`), ogni cluster mescola al suo interno persone normopeso, in sovrappeso e obese.

#### B. Controprova comportamentale (senza Peso e Altezza — `Silhouette = 0,130`, `ARI = 0,172`)
Escludendo `Weight` e `Height` per isolare esclusivamente stile di vita e fattori demografici, l'albero decisionale (fedeltà dell'**80,4%**) mostra come si riorganizzano i gruppi:

| Cluster | Profilo interpretativo | Caratteristiche principali |
| :--- | :--- | :--- |
| **C0** | Giovani spuntini & mezzi (~56 kg) | 329 individui, età ~20 anni, 75% donne, 90% mezzi pubblici, spuntini frequenti (`CAEC = 1,51`), assenza di familiarità |
| **C1** | Donne sedentarie mezzi pubb. (~98 kg) | 598 individui, età ~23 anni, 100% donne, 100% mezzi pubblici, poco sport (`FAF = 0,81`), familiarità con il sovrappeso |
| **C2** | Nicchia moto (~73 kg) | 11 individui, età ~26 anni, 82% uomini, 100% moto |
| **C3** | Adulti in auto (~90 kg) | 384 individui, età ~34 anni, 61% uomini, ~99% in auto |
| **C4** | Giovani attivi a piedi (~71 kg) | 56 individui, età ~22 anni, 62% uomini, 100% a piedi, buona attività fisica (`FAF = 1,57`) |
| **C5** | Nicchia uomini bici & sport (~77 kg) | 7 individui, età ~25 anni, 100% uomini, 100% bici, molto attivi (`FAF = 2,00`) |
| **C6** | Uomini giovani mezzi pubb. (~91 kg) | 726 individui, età ~22 anni, 97% uomini, 94% mezzi pubblici |

- **Impatto della rimozione del BMI:** L'allineamento con le fasce cliniche cala ulteriormente (`ARI: 0,214 → 0,172`) e la separazione geometrica resta bassa (`Silhouette: 0,132 → 0,130`).
- **Ruolo della familiarità e dei trasporti:** Senza il peso, l'albero decisionale divide la popolazione per genere, poi separa le donne in base alla storia familiare di sovrappeso (`C0` vs `C1`) e gli uomini in base all'uso dei mezzi pubblici vs auto (`C6` vs `C3`), mentre la vecchia nicchia bici/moto si sdoppia nei due micro-cluster `C2` (moto) e `C5` (bici).
- **Matrice di contingenza senza BMI (`ARI = 0,172`):** Anche il profilo più critico (`C1`, donne sedentarie) mescola diagnosi diverse (53,8% obesità di Tipo III contro il 46,2% tra normopeso, sottopeso e sovrappeso), mentre nei tre cluster sedentari (`C1`, `C3`, `C6`) ricadono **125 individui ancora normopeso** (`39`, `20` e `66`), confermando l'utilità del clustering per la prevenzione primaria.

### 2. Verifica supervisionata e impatto di BMI e SMOTE (Random Forest)
- **Dataset completo (`95%` di accuratezza):** Il Random Forest prevede con altissima precisione la fascia clinica sul 20% di test, ma l'analisi della *feature importance* mostra che punta quasi tutto su **Peso**, **Età** e **Altezza**, ricostruendo di fatto la formula deterministica del BMI (Peso / Altezza<sup>2</sup>).
- **Senza Peso e Altezza su dataset completo (`85,3%`):** L'accuratezza resta artificialmente alta solo perché il modello sfrutta le regolarità create dall'interpolazione sintetica **SMOTE** (che costituisce il 77% del dataset).
- **Senza Peso e Altezza sui soli 498 casi reali (`58,7%`):** Eliminando sia il BMI sia i dati sintetici, la capacità predittiva sulle sole abitudini crolla al **58,7%**.

## Conclusioni e limiti
Le abitudini da sole **non bastano** a classificare la fascia clinica attuale (chi vive allo stesso modo può avere pesi molto diversi) né a stimare il rischio futuro, poiché il dataset rappresenta una fotografia statica. Tuttavia, mentre la classificazione supervisionata serve alla diagnosi clinica, il **clustering non supervisionato** offre un valore operativo per la **prevenzione primaria**, permettendo di intercettare profili ancora normopeso che condividono stili di vita sedentari a rischio (es. giovani sui mezzi pubblici o adulti in auto).

### Limiti principali dello studio
1. **77% di dati sintetici (SMOTE):** Solo 498 osservazioni sono reali; le restanti 1.613 sono profili interpolati via software per bilanciare le 7 classi.
2. **Dominanza di Peso e Altezza:** Senza variabili antropometriche calano sia l'allineamento dei cluster con il BMI (`ARI: 0,214 → 0,172`) sia l'accuratezza del Random Forest (`95% → 85,3%`, fino a `58,7%` sui dati reali).
3. **Gruppi sovrapposti (`Silhouette ≈ 0,13`):** Anche rimuovendo peso e altezza, i profili comportamentali non formano blocchi netti ma sfumano l'uno nell'altro.
4. **Dati auto-dichiarati:** Dieta e attività fisica provengono da questionari online e possono essere soggetti a bias di autovalutazione.
5. **Campione locale e giovane:** I dati riguardano prevalentemente giovani (~24 anni) di Colombia, Perù e Messico e non sono generalizzabili all'intera popolazione.

## Supporto e limiti dell'AI nel progetto
- **Supporto tecnico:** Verifica dei requisiti del dataset (individuazione del bilanciamento SMOTE), scrittura iniziale del codice Python per preprocessing (`OneHotEncoder`, `StandardScaler`), visualizzazioni EDA, K-Means, PCA e Random Forest.
- **Intervento umano e critico:** Ottimizzazione grafica e leggibilità delle figure, selezione e validazione del numero di cluster (`K = 7`), progettazione della controprova senza BMI (sia nel K-Means sia sui dati reali nel Random Forest) e interpretazione clinica dei limiti metodologici.

## Tecnologie utilizzate
- **Ambiente:** Google Colab (Python 3)
- **Librerie principali:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`

## Documentazione
- [Presentazione del progetto (PDF)](docs/Oltre_la_Bilancia.pdf)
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
