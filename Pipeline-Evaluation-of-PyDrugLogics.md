This page outlines the performance and reliability evaluation of PyDrugLogics (Python) and DrugLogics (Java), using the CASCADE 1.0 signaling network ![alt](url)and the experimentally observed synergy labels from [Flobak et al.(2015)](https://doi.org/10.1371/journal.pcbi.1004426).

## Runtime Comparison

The execution times were measured using Hyperfine [(Peter, 2023)](https://github.com/sharkdp/hyperfine) across 10 runs. Both pipelines calculated the trap spaces of the CASCADE 1.0 network while applying topology mutations on it in the genetic algorithm, and synergy 
scores were calculated using the Bliss method [(Bliss, 1939)](https://doi.org/10.1111/j.1744-7348.1939.tb06990.x). The evolutionary algorithm performed 
50 simulations of 20 generations each, using 4 CPU cores. 

The runtime comparison, summarized in Table 1, indicates that PyDrugLogics completes the pipeline more efficiently than 
DrugLogics. The mean execution time over 10 runs for DrugLogics was 89.030 s ± 1.578 s, whereas PyDrugLogics achieved a 
mean runtime of 33.239 s ± 3.082 s, demonstrating a clear speed advantage.

| Metric              | DrugLogics (Java)         | PyDrugLogics (Python)     |
|---------------------|--------------------------|--------------------------|
| Runs                | 10                        | 10                        |
| Time (mean ± $\sigma$) | 89.030 s ± 1.578 s      | 33.239 s ± 3.082 s  |
| Range (min … max)   | 86.051 s … 91.164 s      | 30.577 s … 35.901 s           |

**Table 1.** Runtime comparison of DrugLogics and PyDrugLogics across 10 runs.

## Comparison with Observed Synergies

The ROC and PR curves were generated from the calculated synergy scores against the experimental labels, and the 
corresponding AUC values were used to evaluate the model performance. Figure 1 shows the performance of DrugLogics and 
Figure 2 presents PyDrugLogics. Overall, the Python implementation shows slightly better consistency with the 
experimental data.

![**Figure 1.** ROC and PR AUC curves of calculated synergy scores for DrugLogics (Java)](https://raw.githubusercontent.com/druglogics/pydruglogics/main/wiki/figures/Figure1_DrugLogics_ROC_PR.png)

**Figure 1.** ROC and PR AUC curves of calculated synergy scores for DrugLogics (Java)


![**Figure 2.** ROC and PR AUC curves of calculated synergy scores for PyDrugLogics (Python)](https://raw.githubusercontent.com/druglogics/pydruglogics/main/wiki/figures/Figure2_PyDrugLogics_ROC_PR.png)

**Figure 2.** ROC and PR AUC curves of calculated synergy scores for PyDrugLogics (Python)

## Bootstrapped Performance of Model Ensembles

To further quantify the Python pipeline’s robustness, PyDrugLogics performs ensemble subsampling of the Boolean models. 
Starting from the CASCADE 1.0 model, multiple mutated variants are generated through topology mutations, with MPBN 
stable states defined in the simulation setup. In each iteration, 80% of these mutated models are sampled, and this 
process is repeated 15 times. The resulting synergy scores are then subjected to bootstrap resampling (1000 iterations
at 95% confidence level). Figure 3 shows the PR curve with AUC and confidence intervals from the bootstrap-resampled 
ensembles, illustrating the stability of the calculated synergy scores.

![**Figure 3.** Bootstrap confidence intervals for calculated synergy scores](https://raw.githubusercontent.com/druglogics/pydruglogics/main/wiki/figures/Figure3_Sampling.png)

**Figure 3.** Bootstrap confidence intervals for calculated synergy scores
