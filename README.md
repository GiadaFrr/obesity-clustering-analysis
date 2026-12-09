# Profilazione degli Stili di Vita e Rischio Obesità
**Analisi esplorativa e clustering non supervisionato delle abitudini quotidiane**

## Panoramica
Questo progetto analizza la relazione tra abitudini alimentari, attività fisica, utilizzo dei trasporti e condizioni fisiche per individuare profili comportamentali ricorrenti nella popolazione.
L'obiettivo non è ricalcolare l'Indice di Massa Corporea (BMI), ma verificare se emergano gruppi naturali basati sullo stile di vita indipendentemente dall'etichetta clinica.

**Domanda di ricerca:** è possibile individuare profili ricorrenti di stile di vita e capire in che misura corrispondono alle fasce mediche di obesità?

## Dati e metodologia

| Elemento | Descrizione |
| :--- | :--- |
| **Dataset** | Estimation of Obesity Levels Based On Eating Habits and Physical Condition (UCI) |
| **Osservazioni** | 2.111 soggetti |
| **Variabili originali** | 17 |
| **Clustering** | K-Means |
| **Visualizzazione multidimensionale** | PCA (Principal Component Analysis) |
| **Verifica supervisionata** | Random Forest Classifier (Accuratezza > 95%) |

Le attività principali comprendono la pulizia e codifica delle variabili (One-Hot / Ordinal Encoding e standardizzazione), l'analisi esplorativa (EDA), il clustering con **K-Means**, la proiezione tramite **PCA**, la valutazione rispetto alle classi reali tramite **Adjusted Rand Index (ARI = 0,21)** e una controprova supervisionata con **Random Forest**.

## Risultati principali
* **Separazione basata sugli stili di vita:** K-Means raggruppa le persone in base alle abitudini quotidiane (es. giovani pendolari che usano i mezzi pubblici vs adulti più sedentari) piuttosto che sulle sole soglie cliniche.
* **Confronto con le diagnosi reali (`ARI = 0,21`):** La bassa corrispondenza con le 7 classi di obesità dimostra che persone con peso simile possono avere stili di vita molto diversi (fatta eccezione per l'obesità grave, che forma un cluster più compatto).
* **Controprova supervisionata (`Accuratezza = 95,5%`):** Un modello Random Forest prevede quasi perfettamente la diagnosi medica affidandosi soprattutto al **Peso**, confermando che le etichette cliniche dipendono quasi esclusivamente dalla formula del **BMI**.

## Conclusioni e limiti
I risultati mostrano che il clustering non supervisionato è efficace per scoprire profili comportamentali nascosti dietro al peso corporeo, mentre un approccio supervisionato si limita a ricostruire la formula matematica del BMI.
L'analisi risente della natura parzialmente sintetica del dataset e della forte prevalenza di soggetti giovani nella fascia universitaria.

## Documentazione
* `docs/` – Presentazione del progetto
* `notebooks/` – Notebook Python con l'analisi completa
