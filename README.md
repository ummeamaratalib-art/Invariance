#Invariance 
Multi-Method Psychometric & Measurement-Invariance Auditor
​INVARIANCE is a deterministic, zero-backend, single-file browser instrument for auditing dichotomous (0/1) psychological, educational, and survey datasets. All linear algebra, statistical estimation, visualization, and reporting run 100% locally in pure JavaScript with zero external dependencies, network calls, or black-box models.
​Author: Umme Amara Talib (2026)
​License: MIT License
​Architecture: Single-file (invariance.html), offline-capable, zero build step
​Why It Exists
​In cross-cultural psychology, sociology, linguistics, and educational testing, total scores are frequently compared across groups (e.g., language, cohort, demographic, or treatment vs. control) without first verifying measurement invariance—whether the instrument measures the same latent construct with equivalent item behavior in both groups.
​INVARIANCE consolidates Classical Test Theory (CTT), 2-Parameter Logistic Item Response Theory (2PL IRT), exact factor extraction with parallel analysis, and Mantel–Haenszel Differential Item Functioning (DIF) into a transparent, reproducible diagnostic tool.
​Key Modules
​1. Data & Synthetic Generator
​Seeded PRNG (Mulberry32) and Box–Muller Gaussian sampling for fully reproducible synthetic datasets.
​Configurable group sizes (N_A, N_B), item count (k), latent mean shift (\Delta\theta), Uniform DIF (\Delta b on item4), and Non-Uniform DIF (\Delta a on item8).
​Local CSV upload or paste parser with strict binary (0/1) and two-group validation.
​2. Classical Test Theory (CTT) & Reliability
​Interactive Pearson correlation (r) and sample covariance (S) matrix heatmaps.
​Cronbach’s \alpha (pooled, Group A, Group B), McDonald’s \omega_t (from 1-factor Jacobi loadings), and Standard Error of Measurement (\mathrm{SEM} = \mathrm{SD}\sqrt{1 - \alpha}).
​Item-level difficulty (p), corrected item-total correlation (r_{it}), and \alpha-if-deleted.
​3. 2PL Item Response Theory (IRT) & TIF
​Regularized Marginal Maximum Likelihood / EM estimation with bounded discrimination (a \in [0.25, 3.50]) and difficulty (b \in [-3.50, 3.50]).
​Toggleable Item Characteristic Curves (ICCs) with hover tooltips.
​Test Information Function I(\theta) and conditional standard error \mathrm{SE}(\theta) = 1 / \sqrt{I(\theta)} across \theta \in [-4, 4].
​4. Factor Structure & Horn’s Parallel Analysis
​Exact Jacobi eigenvalue decomposition of the pooled correlation matrix.
​Scree plot overlaid with Horn’s 95th-percentile Parallel Analysis threshold and Kaiser criterion (\lambda = 1.0).
​1-factor and 2-factor loadings, communalities (h^2), and uniquenesses (u^2).
​5. Invariance & DIF Auditor
​Stratified Mantel–Haenszel statistics (\alpha_{\mathrm{MH}}, \Delta_{\mathrm{MH}} = -2.35 \ln(\alpha_{\mathrm{MH}}), continuity-corrected \chi^2_{\mathrm{MH}}, and p-value).
​Automatic ETS DIF classification: Class A (negligible), Class B (moderate), Class C (large).
​Separate Group A vs. Group B 2PL estimation with clickable ICC divergence plots and shaded unsigned area \int \vert{}P_A(\theta) - P_B(\theta)\vert{}\,d\theta.
​6. Export / LaTeX Report
​Copy-ready booktabs LaTeX tables for CTT summary, 2PL/factor loadings, and Mantel–Haenszel DIF audit.
​One-click BibTeX and CITATION.cff snippets.
​Full JSON diagnostics export (including inline NaN/Infinity self-check status) and CSV dataset download.
​Quick Start
​No installation, Node.js, Python, or R environment is required.
​1. Download or clone this repository.
​2. Open invariance.html directly in any modern web browser.
​3. Either explore the pre-loaded deterministic dataset (seed = 202604, N = 400, k = 10) or upload/paste your own binary CSV file.
​Expected CSV Format
group,item1,item2,item3,item4
A,1,0,1,1
A,0,0,1,0
B,1,1,0,1
B,0,1,0,0
​First column: binary group label (any two distinct labels, e.g., A/B or 0/1).
​Remaining columns: dichotomous item responses (0 or 1).
​Citation
​If you use INVARIANCE in academic work, research reports, or teaching, please cite it as:@software{Amara_2026_invariance,
  author  = {Talib, Umme Amara},
  title   = {INVARIANCE — Multi-Method Psychometric & Measurement-Invariance Auditor},
  year    = {2026},
  version = {1.0.0},
  license = {MIT}
}
License
​Copyright (c) 2026 Umme Amara Talib
​Released under the License. See the full license text inside invariance.html (Export tab) or include a standalone LICENSE file in the repository.
