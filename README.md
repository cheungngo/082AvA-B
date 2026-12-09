# **Symptom-level transcriptome-wide association and brain cell-type colocalization prioritize oligodendrocyte *LIMD1* and neuronal *MRPS27* in depression**

Ngo Cheung, FHKAM(Psychiatry)¹

¹ Cheung Ngo Medical Limited, Hong Kong SAR, China

**Corresponding author:** Ngo Cheung, MBBS, FHKAM(Psychiatry)  
 Cheung Ngo Medical Limited, Hong Kong SAR, China  
 Tel: 98768323  
 Email: cheungngo@gmail.com

## **Abstract**

Major depressive disorder (MDD) is clinically diverse, yet most genetic studies have treated it as a single diagnostic category. **Symptom-level analyses have distinguished a Cognitive/Mood/Lethargy factor from a moderately correlated Appetite/Weight factor, but the biological processes underlying these dimensions remain unclear. We used a two-stage design across 12 depressive symptom phenotypes. First, bulk-tissue transcriptome-wide association studies (TWAS) were used to screen targeted pathways. Second, we compared symptom associations with brain cell-type expression quantitative trait loci at 29 of 32 selected loci with available data. The strongest nominal pathway enrichments were for fatigue, including oxidative phosphorylation (Stouffer Z \= 5.03, permutation p \= .0038) and NAD biosynthesis (Z \= 4.37, p \= .0148). At 3p21.31, bulk TWAS prioritized *LARS2* for fatigue (correlation-adjusted Z \= \+4.68, ACAT p \= 4.6 × 10⁻⁵), but its excitatory-neuron expression signal favored distinct variants (PP.H3 \= .820). Oligodendrocyte *LIMD1* had the strongest shared-variant evidence for fatigue (PP.H4 \= .912; .509 under the most conservative sharing prior; six-instrument cis-IVW β \= −.169, nominal p \= 3.56 × 10⁻⁴). Excitatory-neuron *MRPS27* estimates were negative for fatigue, anhedonia, and depressed mood, although shared-variant support was weaker. A signal near *NAMPT* ranked first for pairwise colocalization of increased appetite/weight gain and sleeping more, but the multi-trait analysis did not resolve the underlying architecture. No cell-type or cross-cell-type summary-data Mendelian randomization association met the 5% false-discovery-rate threshold. These findings prioritize oligodendrocyte *LIMD1* for follow-up in fatigue and illustrate why a strong bulk TWAS association need not identify the gene whose expression shares a variant with a symptom.**

## **Introduction**

Major depressive disorder is not a single, uniform condition. People who meet diagnostic criteria can look quite different from one another, with some showing pronounced low mood and anhedonia, while others are defined more by disturbed sleep, altered appetite, low energy, psychomotor changes, impaired concentration, or feelings of worthlessness \[1\]. That variability has long complicated genetic work. Large genome-wide association studies have typically modeled MDD as a binary trait, comparing affected and unaffected individuals. This strategy has been productive in identifying risk loci, but it may also flatten meaningful biological differences across symptom profiles and dilute signals tied to specific dimensions of illness \[2\]. There is therefore a strong rationale for moving from diagnosis-level analyses to symptom-level analyses.

**Adams et al. \[3\] compared the genetic structure of individual depressive symptoms across case-enriched and community cohorts. Their best-fitting genomic structural equation model distinguished an Appetite/Weight factor from a merged Cognitive/Mood/Lethargy factor, with a genetic correlation of approximately .53. A separate Gating factor captured the use of depressed mood and anhedonia as screening items in community samples. The results showed that both the direction of vegetative symptoms and the way symptoms are assessed can affect the genetic structure recovered from the data.**

**Mitochondrial energy metabolism is one candidate for explaining why individual symptoms differ. Altered mitochondrial respiration has been reported in peripheral blood cells from people with depression \[4\], although such findings do not establish that the same changes occur in brain cells or cause particular symptoms. NAD⁺ metabolism provides a related line of inquiry because of its role in cellular redox reactions and sirtuin activity. These pathways are also relevant to the immunometabolic model of depression, which emphasizes the clustering of fatigue, increased appetite, and hypersomnia with metabolic and inflammatory disturbances in some patients \[5\].**

**TWAS can test whether genetically predicted expression is associated with individual symptoms and whether those associations concentrate in particular pathways. However, bulk-tissue prediction models can capture regulation in several cell types, and nearby genes can have correlated predicted expression because their models use variants in linkage disequilibrium (LD) \[6\]. Combining TWAS statistics across correlated tissues can also overstate the evidence if the scores are treated as independent. Brain single-nucleus expression quantitative trait locus (eQTL) data provide a way to ask whether a bulk signal is supported in a particular cell population \[7\].**

**We therefore used two complementary stages. The first screened bulk TWAS results from 12 symptom GWAS for associations with targeted mitochondrial, NAD⁺, synaptic, and comparison gene sets. The second examined selected loci using cell-type eQTL colocalization, regional conditional analyses, and expression-based association tests. We asked whether fatigue showed the clearest bioenergetic pattern, whether associations differed between opposite appetite/weight symptoms, and whether bulk TWAS priorities persisted when examined at cell-type resolution.**

## **Methods**

### **Symptom phenotypes and GWAS summary statistics**

**Both stages used individual-symptom summary statistics from the Adams et al. release, as identified by the mdd\_symptoms\_2023-Clin- file series \[3\]. These files correspond to the case-enriched meta-analysis of the Psychiatric Genomics Consortium, the Australian Genetics of Depression Study, and Generation Scotland: Scottish Family Health Study. The source study analyzed community cohorts separately for its ascertainment and factor comparisons. We used the individual-symptom statistics, not GWAS of the latent factors or a pooled clinical–community symptom analysis. The statistics retain the original cohorts’ ascertainment, assessment rules, and symptom coding; they do not represent a uniform within-MDD comparison or a uniform comparison with population controls.**

**The 12 outcomes were depressed mood, anhedonia, decreased appetite or weight loss, increased appetite or weight gain, sleep problems, sleeping more, psychomotor agitation, psychomotor slowing, fatigue, worthlessness, concentration difficulties, and thoughts of death or suicide. For readability, the tables use “weight loss,” “weight gain,” and “hypersomnia” for the corresponding symptom items. These labels do not imply measured weight change, a clinical sleep diagnosis, or performance on an attention or motor task.**

### **Stage 1: Bulk-tissue TWAS and targeted pathway enrichment**

**TWAS used FUSION \[8\] and precomputed cis-expression prediction models. The use of genetically predicted expression follows established TWAS approaches \[8,9\]. Expression weights were drawn from GTEx v8 \[10\], with European-ancestry LD from the 1000 Genomes Project \[11\]. The analysis emphasized brain models, including frontal cortex, hippocampus, and anterior cingulate cortex, with whole blood and other tissues used in additional analyses. The complete tissue-by-symptom model inventory was not available for verification. The stated model filters were cis-expression heritability p \< .01 and cross-validated prediction R² \> .01; these were study-specific screening thresholds, not universal FUSION defaults.**

**The targeted gene-set analysis summarized signed gene-level TWAS scores using an unweighted Stouffer statistic \[12\]. Wilcoxon rank-sum tests were used as a secondary comparison with the tested-gene background. The reported empirical p-values were based on 10,000 permutations. The available analysis record does not establish that the permutation null preserved correlation among genes induced by LD or shared prediction weights. These p-values are therefore reported as nominal, descriptive results.**

**For the focused bulk comparison at 3p21.31, we also combined the available TWAS scores for each gene using an equicorrelation-adjusted Stouffer statistic. The assumed pairwise correlation was .70; it was not estimated from the prediction weights. We additionally combined two-sided model-level p-values using the aggregated Cauchy association test (ACAT) \[13\]. ACAT provides an omnibus p-value, not an effect direction. The regional analysis also assigned exploratory posterior weights to single-gene alternatives and a null model without modeling covariance between predicted expression for neighboring genes. The correlation-adjusted aggregation is available for this regional comparison, not for the full genome-wide input to the pathway analysis.**

**The pathway analysis included 20 targeted gene sets: 15 database-derived sets and five curated sets. Database-derived sets covered NAD metabolism and biosynthesis, nicotinate and nicotinamide metabolism, NAD transport and binding, mitochondrial function, oxidative phosphorylation, synaptic plasticity, long-term potentiation, glutamatergic signaling, synapse pruning, complement, senescence, and telomere maintenance. Sources included WikiPathways \[14\], KEGG \[15\], Reactome \[16\], the Mootha Mitochondria set \[17\], MSigDB Hallmark \[18\], and Gene Ontology \[19\]. The curated sets covered monoamine genes, the HLA complex, and adult astrocyte, oligodendrocyte, and microglial markers. Sets were restricted to protein-coding genes with eligible TWAS scores. The multiplicity family for a within-symptom Benjamini–Hochberg analysis \[20\] was the 20 targeted sets. Exact adjusted values were not available for this screen, and no hypothesis-free pathway screen is reported.**

### **Stage 2: Brain cell-type eQTLs, allele harmonization, and LD**

**The follow-up panel comprised 32 selected gene regions: six candidates in or around 3p21.31, 17 candidates related to bioenergetics, synaptic plasticity, or mitochondrial stress signaling, and nine synaptic, glutamate/redox, and lipid-metabolism comparators (Figure 1). GWAS variants were extracted from windows extending 750 kb beyond each gene boundary. Cell-type cis-eQTL summary statistics from Bryois et al. \[7\] were available for 29 of the 32 selected genes in at least one of six populations: astrocytes, excitatory neurons, inhibitory neurons, microglia, oligodendrocytes, and oligodendrocyte precursor/committed oligodendrocyte precursor cells (OPCs/COPs). Coverage was not uniform across populations.**

**GWAS and eQTL records were matched by variant identifier. Where both allele pairs were available, effects were aligned using allele swaps and, when appropriate, strand complements. Palindromic variants were excluded when frequency information was missing or too close to .50 to orient the alleles reliably (effect-allele frequencies from .42 to .58). Records lacking allele annotations could be retained as identifier-only matches by the workflow. For LD-based analyses, signed genotype correlations were calculated from the European-ancestry 1000 Genomes PLINK panel \[11\], with reference dosages oriented to the analysis allele where possible. Pairwise approximate Bayes factor colocalization used the full matched SNP set before reference-panel restriction. The LD-based cell-type analyses generally considered up to 800 variants ranked by the smaller eQTL or GWAS p-value. Where the empirical LD subset was adequate, only matched variants entered its matrix. The workflow used a distance-based proxy when reference matching was inadequate and an identity matrix for some low-signal pairs. These fallback results are not equivalent to analyses using empirical LD.**

### **Colocalization, conditional analysis, and expression-based association**

**Pairwise colocalization used Wakefield approximate Bayes factors \[21\] and the single-signal framework of Giambartolomei et al. \[22\]. The prior effect variance was .04 for each trait. Per-SNP association priors were 10⁻⁴ for each trait, with a baseline shared-association prior of 10⁻⁵ and sensitivity analyses at 10⁻⁶ and 5 × 10⁻⁵ \[23\]. PP.H3 denotes the posterior probability that both traits are associated through distinct variants; PP.H4 denotes the probability that they share a variant under this model.**

**At 3p21.31, we used a COJO-style summary-statistic approximation \[24\] to condition symptom associations separately on rs9825041 and rs35335352 using signed reference LD. We reassessed excitatory-neuron *LARS2* colocalization with fatigue after conditioning on rs9825041. This analysis used a restricted LD-matched SNP set, so the unconditioned and conditioned posteriors were not calculated on identical variant sets. We also applied a custom SuSiE-RSS implementation informed by published summary-data fine-mapping and multi-signal colocalization methods \[25,26\]. It allowed up to five effects and selected the prior variance for each effect over the grid .25, 1, 4, 9, and 25\. Cell-type analyses screened for discrepancies between summary Z-scores and reference LD using a kriging-style check. We required minimum absolute within-set LD of .50 and a maximum component log Bayes factor above 2.0 for strict credible sets or above .5 for suggestive sets.**

**Summary-data Mendelian randomization (SMR) used the leading available cis-eQTL as the single instrument \[27\]. The workflow compared instrument-explained variance for expression and the symptom using a Steiger-style check \[28\]. The calculation used fixed reference sample-size inputs of 196 for expression and 50,000 for symptoms, rather than sample sizes specific to each cell type and symptom. It was used as a screening rule, not as proof of directionality. The heterogeneity in dependent instruments (HEIDI) test used LD-aware ratio contrasts with a Satterthwaite approximation. Additional SNPs were first selected at eQTL p \< .00157, with a fallback to p \< .05 if fewer than three candidates were available. HEIDI p ≥ .05 was interpreted as no detected heterogeneity, not as confirmation of shared causation. For cis inverse-variance weighting (cis-IVW), variants were selected at eQTL p \< .001 and clumped at r² \< .10, with up to 10 instruments \[29\]. When only one instrument was available, the reported cis-IVW result was the SMR estimate and did not provide a separate test.**

**Cross-cell-type SMR estimates were pooled by generalized least squares (GLS). Correlations estimated from SMR Z-scores across gene–symptom pairs were shrunk by 20% toward a matrix with off-diagonal correlations of .20. These empirical correlations approximate dependence among estimates; they do not establish independence of cell-type expression effects. A nonsignificant GLS heterogeneity test was not used as evidence of equivalent effects across cell types.**

### **Cross-symptom colocalization and evidence thresholds**

**We ran pairwise GWAS colocalization within candidate regions and used a custom subset analysis, informed by HyPrColoc \[30\], for selected symptom combinations at *NAMPT* and *MRPS27*. The analysis enumerated nonempty trait subsets and calculated weights for all-at-one-variant sharing within each subset using a prior of 10⁻⁴ for the first trait and conditional sharing priors of .02 and .05. It reported the posterior for all tested traits sharing one variant, the posterior for the best shared subset, and the sum across partially shared subsets. The quantity labeled PP.distinct pooled configurations in which the associated traits within a subset did not all share one variant. For three or more traits, it can therefore include a shared pair alongside a separate association. The model did not explicitly account for correlated estimation errors from overlapping symptom GWAS samples.**

**In Stage 2, Benjamini–Hochberg correction was applied globally to cell-type SMR tests, within strata defined by candidate group and symptom, separately to cis-IVW tests, and separately to GLS meta-SMR tests. Evidence tiers were descriptive and did not replace FDR correction. Pairs first had to meet the HEIDI and directionality screening rules. Tier 1a required PP.H4 ≥ .70 and either cis-IVW p \< .01 or SMR p \< .05. Tier 1b required PP.H4 ≥ .25 and nominal p \< .05 for both SMR and cis-IVW; with one instrument, these were the same test. Tier 2 included other pairs meeting at least one of SMR p \< .05, cis-IVW p \< .01, or PP.H4 ≥ .70.**

## **Results**

### **Stage 1: Targeted pathway and bulk TWAS findings**

**After quality control, approximately 6,200–7,800 genes had eligible expression prediction models across the analyses. Within the targeted screen, the lowest nominal permutation p-value was for Hallmark Oxidative Phosphorylation in fatigue (Stouffer Z \= 5.03, p \= .0038). Fatigue also showed positive scores for WikiPathways NAD Biosynthetic Pathways, KEGG Long-Term Potentiation, and Mootha Mitochondria (Table 1). The oxidative phosphorylation score was negative for weight loss (Z \= −4.21, nominal p \= .0182) and positive but smaller for weight gain (Z \= \+.74). The Mootha Mitochondria scores also differed in sign between weight loss (Z \= −2.73) and weight gain (Z \= \+3.46). These comparisons describe patterns of association; they are not tests of differences between symptoms and do not establish pathway upregulation or downregulation.**

**At the gene level, the bulk *MRPS27* scores for fatigue, anhedonia, and depressed mood were all negative. *NAMPT* had a positive bulk score for fatigue, and *NT5E* showed negative scores across several symptoms, including fatigue. The corresponding astrocyte *NT5E* analysis did not show strong shared-variant evidence for fatigue (PP.H4 \= .070; SMR p \= .165). For *LARS2* and fatigue, six input TWAS scores gave an independence-based Stouffer Z of \+9.93 and a correlation-adjusted Z of \+4.68 (ACAT p \= 4.6 × 10⁻⁵). *LARS2* remained the highest-ranked gene in the six-gene regional bulk comparison. Its exploratory posterior weight of .9996 did not account for between-gene prediction covariance and was not treated as a gene fine-mapping probability.**

**Table 1\. Selected targeted pathway associations across depressive symptoms**

| Gene set | Symptom | Genes tested | Stouffer Z | Nominal permutation p |
| :---- | :---- | :---- | :---- | :---- |
| Hallmark Oxidative Phosphorylation | Fatigue | 156 | \+5.03 | .0038 |
| WikiPathways NAD Biosynthetic Pathways | Fatigue | 19 | \+4.37 | .0148 |
| KEGG Long-Term Potentiation | Fatigue | 54 | \+4.21 | .0205 |
| Mootha Mitochondria | Fatigue | 364 | \+4.01 | .0236 |
| GO Glutamatergic Signaling | Fatigue | 82 | \+3.44 | .0541 |
| Hallmark Oxidative Phosphorylation | Weight loss | 156 | −4.21 | .0182 |
| Hallmark Oxidative Phosphorylation | Thoughts of death or suicide | 156 | −3.84 | .0299 |
| Mootha Mitochondria | Depressed mood | 364 | −4.00 | .0236 |
| Mootha Mitochondria | Psychomotor agitation | 364 | \+3.56 | .0407 |
| Mootha Mitochondria | Thoughts of death or suicide | 364 | −3.07 | .0860 |
| WikiPathways NAD Biosynthetic Pathways | Worthlessness | 19 | \+4.19 | .0217 |
| Reactome Telomere Maintenance | Psychomotor slowing | 55 | −4.94 | .0052 |
| Adult oligodendrocyte markers | Depressed mood | 25 | −3.75 | .0342 |

**The pathway Z-score summarizes signed TWAS statistics; it is not a measure of pathway activity. The table contains selected results from the targeted screen, not the complete testing family. No listed p-value is presented as FDR-adjusted.**

### **Stage 2: Oligodendrocyte *LIMD1* and excitatory-neuron *LARS2* at 3p21.31**

**Oligodendrocyte *LIMD1* and fatigue had the highest PP.H4 among the tested cell-type–symptom pairs (PP.H4 \= .912; PP.H3 \= .077). The shared-variant posterior was .509 under the most conservative prior and .981 under the most permissive prior. At rs9825041, the single-variant SMR estimate was negative (β \= −.154, p \= .060), and the six-instrument cis-IVW estimate was similar in direction and magnitude (β \= −.169, nominal p \= 3.56 × 10⁻⁴). No heterogeneity was detected in strict HEIDI (p \= .143, 12 additional SNPs), and the pair met the directionality screening rule (Table 2; Figures 1 and 2).**

**Excitatory-neuron *LARS2* showed a different pattern for fatigue. The unconditioned comparison favored distinct variants (PP.H3 \= .820; PP.H4 \= .067), and HEIDI detected heterogeneity (p \= .0072). Its SMR estimate was negative (β \= −.211, nominal p \= .027), in contrast to the positive bulk TWAS score. The two lead SNPs, rs9825041 and rs35335352, were weakly correlated in the European reference panel (signed r \= −.1783, r² \= .0318). After conditioning fatigue on rs9825041, rs35335352 retained a nominal residual association (p \= .042), and the excitatory-neuron *LARS2* comparison still favored H3 (PP.H3 \= .834; PP.H4 \= .037). These results argue against a simple shared-variant model for excitatory-neuron *LARS2* expression and fatigue. They do not show that the signals are fully independent across the region or establish why the bulk and cell-type estimates differ in sign.**

**Regional SuSiE-RSS returned no strict or suggestive GWAS credible sets for fatigue, weight gain, or weight loss at 3p21.31. Maximum SNP posterior inclusion probabilities were .098, .024, and .166, respectively. Thus, the regional analysis did not resolve individual causal variants for these symptoms.**

### **Excitatory-neuron *MRPS27* across fatigue and affective symptoms**

**At rs6831, excitatory-neuron *MRPS27* SMR estimates were negative for fatigue (β \= −.341, p \= .0095), anhedonia (β \= −.254, p \= .031), and depressed mood (β \= −.336, p \= .032). The two-instrument cis-IVW estimates were also negative (nominal p \= .0076–.027). Strict HEIDI did not detect heterogeneity for any of the three pairs (p \= .207–.681, 16 additional SNPs per test). Shared-variant support was highest for fatigue (PP.H4 \= .446), followed by anhedonia (.302) and depressed mood (.169), and fell under the more conservative sharing prior (Table 2). Stratified SMR q-values were .133, .433, and .376, respectively. The estimates therefore show directional consistency across correlated symptoms, not independent confirmation of a common causal effect.**

**Table 2\. Prioritized cell-type expression–symptom associations**

**A. Prioritization and colocalization**

| Row | Tier | Gene and cell type | Symptom | Lead SNP | PP.H4 \[prior range\] |
| :---- | :---- | :---- | :---- | :---- | :---- |
| 1 | 1a | *LIMD1*, oligodendrocytes | Fatigue | rs9825041 | .912 \[.509–.981\] |
| 2 | 1b | *MRPS27*, excitatory neurons | Fatigue | rs6831 | .446 \[.075–.801\] |
| 3 | 1b | *SLC25A12*, OPCs/COPs | Concentration difficulties | rs58565148 | .360 \[.053–.738\] |
| 4 | 1b | *MRPS27*, excitatory neurons | Anhedonia | rs6831 | .302 \[.041–.684\] |
| 5 | 2 | *MRPS27*, excitatory neurons | Depressed mood | rs6831 | .169 \[.020–.504\] |
| 6 | 2 | *LIMD1*, microglia | Worthlessness | rs78256564 | .157 \[.018–.483\] |
| 7 | 2 | *LARS2*, excitatory neurons | Psychomotor slowing | rs35335352 | .114 \[.013–.391\] |
| 8 | 2 | *SIRT3*, astrocytes | Worthlessness | rs7948797 | .088 \[.010–.324\] |
| 9 | 2 | *GSK3B*, oligodendrocytes | Thoughts of death or suicide | rs61795599 | .066 \[.007–.262\] |
| 10 | 2 | *LARS2*, inhibitory neurons | Fatigue | rs35335352 | .051 \[.005–.213\] |
| 11 | 2 | *PPP1CB*, OPCs/COPs | Sleep problems | rs13431389 | .036 \[.004–.157\] |
| 12 | 2 | *LARS2*, inhibitory neurons | Psychomotor slowing | rs35335352 | .033 \[—\] |

**B. SMR, HEIDI, and cis-IVW results (row numbers match panel A)**

| Row | SMR β; p; stratified q | HEIDI p (additional SNPs) | Cis-IVW β; p (instruments) |
| :---- | :---- | :---- | :---- |
| 1 | −.154; .060; .608 | .143 (12), strict | −.169; .000356 (6) |
| 2 | −.341; .0095; .133 | .374 (16), strict | −.287; .0076 (2) |
| 3 | \+.455; .022; .179 | .109 (8), relaxed | \+.455; .022 (1) |
| 4 | −.254; .031; .433 | .681 (16), strict | −.238; .0178 (2) |
| 5 | −.336; .032; .376 | .207 (16), strict | −.297; .0274 (2) |
| 6 | \+.063; .691; .839 | .943 (7), strict | \+.244; .0067 (3) |
| 7 | −.119; .033; .137 | .437 (15), strict | −.119; .033 (1) |
| 8 | −.279; .021; .083 | .215 (7), strict | −.174; .0766 (2) |
| 9 | \+.321; .044; .798 | .773 (5), relaxed | \+.087; .349 (3) |
| 10 | −.279; .039; .117 | .124 (7), strict | −.139; .160 (2) |
| 11 | −.320; .030; .540 | .224 (20), relaxed | Not estimated (0) |
| 12 | −.157; .046; .137 | .309 (7), strict | −.124; .0326 (2) |

**PP.H4 is shown at the baseline shared-association prior of 10⁻⁵, with sensitivity values at 10⁻⁶ and 5 × 10⁻⁵ in brackets where available. A dash denotes an unreported sensitivity range. SMR and cis-IVW p-values are nominal. When the cis-IVW instrument count is one, its values repeat SMR. Tier labels are prioritization rules, not declarations of causality.**

### **Cross-symptom sharing and secondary cell-type findings**

**The *NAMPT* region gave the highest pairwise cross-symptom PP.H4, for weight gain and hypersomnia (PP.H4 \= .546; PP.H3 \= .275). PP.H4 varied from .107 to .857 across the sharing priors (Table 3). In the three-symptom analysis, weight gain and hypersomnia were the highest-ranked shared subset under both conditional sharing priors, with rs257377 as the top SNP and subset posteriors of .158 and .302. Weight loss was not part of the highest-ranked subset. The posterior for all three symptoms sharing one variant was .009–.042, and PP.distinct (.427–.558) exceeded the total posterior assigned to partial-sharing subsets (.173–.332) at both priors. The oligodendrocyte *NAMPT* eQTL comparison with weight gain showed limited shared-variant support (PP.H4 \= .142; SMR p \= .959). The cross-symptom result therefore nominates a region, not an expression-mediated effect of *NAMPT*.**

**The second-ranked pairwise signal was near *COX5A* for hypersomnia and worthlessness (PP.H4 \= .440; PP.H3 \= .073). In the separate four-symptom analysis near *MRPS27*, fatigue and anhedonia formed the highest-ranked subset, but their posterior remained below .01 at both priors. That analysis did not establish shared symptom-level association at the region (Table 3).**

**In OPCs/COPs, the *SLC25A12* concentration-difficulties estimate at rs58565148 was positive (SMR β \= \+.455, p \= .022; PP.H4 \= .360). This pair met the Tier 1b rule, but HEIDI used the relaxed selection threshold (p \= .109, eight additional SNPs), and cis-IVW repeated the single-instrument SMR estimate (Table 2). Shared-variant support ranged from .053 to .738 across priors.**

**In the GLS analysis, *LARS2* and psychomotor slowing ranked first by nominal p-value across the tested gene–symptom pairs (pooled β \= −.114, p \= .0051, six cell types). The excitatory- and inhibitory-neuron estimates were both negative, and there was no detected cross-cell-type heterogeneity (p \= .864). The empirical correlation matrix used for GLS had off-diagonal entries from −.023 to .218. The maximum cell-type PP.H4 was .114, and the meta-SMR q-value was .9996. *LARS2* also had a nominal negative pooled estimate for fatigue (β \= −.174, p \= .0135, q \= .9996). Neither pooled association met the FDR threshold.**

**Table 3\. Selected cross-symptom GWAS colocalization results**

**A. Pairwise analyses**

| Region | Symptom pair | PP.H3 | PP.H4 at baseline | PP.H4 at conservative and permissive priors |
| :---- | :---- | :---- | :---- | :---- |
| Near *NAMPT* | Weight gain and hypersomnia | .275 | .546 | .107, .857 |
| Near *COX5A* | Hypersomnia and worthlessness | .073 | .440 | .073, .797 |
| 3p21.31 | Fatigue and concentration difficulties | .203 | .197 | .024, .552 |
| Near *NAMPT* | Weight loss and weight gain | .143 | .196 | .024, .549 |
| Near *MRPS27* | Weight loss and weight gain | .029 | .132 | .015, .432 |
| Near *NAMPT* | Weight loss and hypersomnia | .101 | .095 | .010, .344 |

**B. Multi-trait subset analyses**

| Region | Conditional sharing prior | Highest-ranked shared subset | Top SNP | PP: all traits share | PP: best subset | PP: any partial subset | PP.distinct |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| Near *NAMPT* | .02 | Weight gain and hypersomnia | rs257377 | .0087 | .1578 | .1731 | .5580 |
| Near *NAMPT* | .05 | Weight gain and hypersomnia | rs257377 | .0417 | .3022 | .3315 | .4274 |
| Near *MRPS27* | .02 | Fatigue and anhedonia | rs7714219 | .000016 | .0033 | .0123 | .1495 |
| Near *MRPS27* | .05 | Fatigue and anhedonia | rs7714219 | .000240 | .0082 | .0321 | .1464 |

**Panel A uses a baseline shared-association prior of 10⁻⁵, with sensitivity analyses at 10⁻⁶ and 5 × 10⁻⁵. Panel B includes weight gain, hypersomnia, and weight loss near *NAMPT*, and fatigue, anhedonia, depressed mood, and concentration difficulties near *MRPS27*. PP.distinct can include a shared subset plus a separate association; it is not the probability that every trait has a different causal variant. These analyses compare symptom GWAS with one another and do not identify an effector gene.**

### **Comparison loci and multiple-testing boundary**

**The nine selected synaptic, redox, and lipid-metabolism comparators were *GSK3B*, *SLC1A2*, *PPP1CB*, *DLG4*, *HOMER1*, *SLC7A11*, *GLUL*, *ACOX1*, and *AGPAT3*. Among the evaluable cell-type pairs, the maximum baseline PP.H4 was .066, for oligodendrocyte *GSK3B* and thoughts of death or suicide. Nominal findings included that *GSK3B* pair, OPC/COP *PPP1CB* and sleep problems (SMR p \= .030; PP.H4 \= .036), and inhibitory-neuron *SLC1A2* and fatigue (cis-IVW β \= \+.244, p \= .015; PP.H4 \= .038). The screen did not provide strong shared-variant evidence at these comparator loci.**

**No cell-type SMR or cross-cell-type GLS meta-SMR pair met the 5% BH-FDR threshold. The lowest reported stratified SMR q-value was .083 for astrocyte *SIRT3* and worthlessness, with PP.H4 \= .088. For microglial *LIMD1* and worthlessness, the nominal cis-IVW association (p \= .0067) was not supported by SMR (p \= .691) and had a lower PP.H4 (.157) than the oligodendrocyte–fatigue pair. These findings show why a nominal association in one test was not taken as sufficient evidence of a shared signal (Table 2).**

## **Discussion**

**The two stages addressed different questions. The targeted bulk TWAS screen placed its clearest nominal oxidative phosphorylation and NAD biosynthesis signals in fatigue. The cell-type follow-up then changed the ordering of candidates at 3p21.31: *LARS2* remained the leading bulk TWAS gene, whereas oligodendrocyte *LIMD1* had the strongest evidence of sharing a variant with fatigue. Excitatory-neuron *MRPS27* showed negative estimates across fatigue, anhedonia, and depressed mood, although colocalization was weaker and none of the SMR results met the FDR threshold. The findings distinguish a regional TWAS association from cell-type evidence of a shared variant, without establishing that expression of either gene mediates a depressive symptom.**

### **Oligodendrocyte *LIMD1* and fatigue**

**LIMD1 is a scaffold that brings prolyl hydroxylases, including PHD2, together with the von Hippel–Lindau ubiquitin ligase complex to facilitate HIF-1α turnover \[31\] (Figure 2). Foxler et al. subsequently showed that HIF-1 can induce *LIMD1* during hypoxia, forming a negative-feedback loop that limits HIF activity in the cells studied \[32\]. In the oligodendrocyte lineage, sustained HIF stabilization can arrest precursor maturation and alter postnatal myelination and white-matter angiogenesis \[33\]. That evidence concerns development and does not show that LIMD1-dependent HIF control maintains adult myelin.**

**A separate literature gives a reason to test this mechanism in mature oligodendrocytes. MCT1 is enriched in oligodendroglia, and selective reduction of oligodendroglial MCT1 produces axonal injury in experimental models \[34\]. Glycolytic oligodendrocytes sustain long-term axonal integrity, and oligodendroglial glucose uptake can respond to neuronal activity \[35,36\]. Together, these studies suggest a specific question: does reduced *LIMD1* prolong HIF signaling in mature oligodendrocytes, and does that change MCT1-dependent metabolic support to axons? Neither the direction of such a change nor its relevance to depressive fatigue has been established. LIMD1 also participates in Hippo mechanotransduction and microRNA-mediated silencing \[37,38\], so HIF turnover is not the only plausible route. The genetic result prioritizes *LIMD1* for fatigue in this analysis; it does not establish that its effects are exclusive to fatigue or to oligodendrocytes.**

### **Why the bulk *LARS2* signal does not resolve 3p21.31**

**The persistence of the positive *LARS2* bulk TWAS score after an assumed cross-tissue correlation adjustment shows that the regional ranking was not solely a consequence of treating the input scores as independent. Nonetheless, the excitatory-neuron comparison favored distinct variants, including in the analysis conditioned on rs9825041. The low r² applies to the two lead SNPs, not to all variants or expression models across the region. Bulk tissue composition, transcript usage, and correlated prediction weights can all contribute to different gene rankings \[6,7,10\]. The observed difference in sign is also compatible with differences in model construction or allele coding. Without a model-level allele and transcript audit, it cannot be assigned to a specific regulatory mechanism. The results prioritize oligodendrocyte *LIMD1* over excitatory-neuron *LARS2* as a shared-variant candidate for fatigue, but do not rule out contributions from other genes or cell types at 3p21.31.**

### **Neuronal *MRPS27* and the overlap between fatigue and affective symptoms**

**MRPS27 is a pentatricopeptide-repeat protein of the mitochondrial small ribosomal subunit. Experimental depletion impairs mitochondrial protein synthesis and reduces respiratory complex abundance and cytochrome-c oxidase activity \[39\]. This connects MRPS27 to the synthesis of mitochondrial DNA-encoded oxidative phosphorylation subunits \[40\]. Neuronal signaling is energetically demanding, and local ATP production helps sustain presynaptic activity \[41–43\]. Reward-circuit studies also provide a rationale for distinguishing effort and motivation from hedonic experience when interpreting anhedonia \[44,45\].**

**The negative *MRPS27* estimates across fatigue, anhedonia, and depressed mood are consistent with a neuronal bioenergetic hypothesis that spans more than one symptom. They give a reason to investigate mitochondrial translation alongside the glial support hypothesis for *LIMD1*. They do not establish that *MRPS27* variation limits ATP at synapses, nor did the regional multi-trait analysis demonstrate a single variant shared across the symptoms. The results are compatible with the Cognitive/Mood/Lethargy grouping reported by Adams et al. \[3\], but they are not an independent test of that factor structure.**

### **Exploratory circadian, precursor-cell, and psychomotor findings**

**NAMPT catalyzes a rate-limiting step in a major NAD⁺ salvage pathway and participates in a circadian feedback loop involving CLOCK/BMAL1 and SIRT1 \[46,47\]. Experimental work in mice also links extracellular NAMPT to hypothalamic NAD⁺ regulation \[48\]. Human genetic studies have associated depression with increased appetite and weight with obesity-related immunometabolic liability \[49\]. These findings make the weight-gain and hypersomnia pairing near *NAMPT* biologically plausible, but they do not identify the effector gene or show that both symptoms are mediated by NAD⁺ salvage. Weight loss was not part of the highest-ranked subset, rather than being biologically excluded. The multi-trait results leave open several architectures, including partial sharing alongside a separate regional association.**

**The OPC/COP *SLC25A12* association points to a different aspect of bioenergetics. SLC25A12 encodes AGC1, a calcium-regulated mitochondrial aspartate–glutamate carrier that participates in the malate–aspartate shuttle \[50\]. Human AGC1 deficiency has been associated with low brain N-acetylaspartate and cerebral hypomyelination \[51\]. This loss-of-function evidence does not explain why the single-instrument estimate was positive in the concentration analysis. Given the relaxed HEIDI threshold, prior sensitivity, and lack of a second instrument, the result is best used to motivate replication rather than to infer that higher AGC1 expression impairs concentration.**

**LARS2 charges mitochondrial leucine tRNAs for protein synthesis \[52\]. Psychomotor slowing in depression has been linked to distributed motor and cognitive circuitry \[53\], and experimental studies show that sustained network activity can depend on mitochondrial respiratory performance \[54\]. The directionally concordant excitatory- and inhibitory-neuron estimates and the negative pooled estimate provide a rationale for following up *LARS2* in psychomotor slowing. The absence of detected heterogeneity does not establish a uniform effect across cell types. Weak colocalization and a meta-SMR q-value near 1 make this a lower-priority finding than the oligodendrocyte *LIMD1* signal.**

### **Strengths, limitations, and generalisability**

**A strength of the design is that it retains symptom direction and evaluates bulk TWAS priorities against brain cell-type data. The principal limitation of Stage 1 is that the pathway screen was targeted and was not rerun using genome-wide, correlation-adjusted TWAS scores. The exact tissue-model inventory, a documented LD-preserving pathway null, and complete pathway-level FDR values are needed to establish whether the nominal fatigue enrichments survive those checks. The differences in signs between appetite/weight outcomes are also descriptive; they do not establish opposing metabolic states.**

**Stage 2 was a selected-locus analysis and used the same symptom GWAS as Stage 1, so it was not an independent replication. Three selected genes were not represented in the extracted eQTL data, and coverage varied across cell types. The European-ancestry LD reference limits generalisability, and residual differences in allele coding or LD may affect regional estimates. Conditional and unconditioned colocalization used different SNP sets, and regional fine-mapping did not resolve credible sets at 3p21.31. The single-signal colocalization prior, instrument selection, simplified directionality check, and use of proxy LD for some pairs are additional sources of uncertainty. The cross-symptom models also did not explicitly account for overlapping GWAS samples.**

**Neither non-rejection by HEIDI nor colocalization distinguishes expression mediation from other effects of a shared variant. The negative findings at the comparator loci are therefore a boundary on what this screen detected, not a calibrated false-positive control or evidence against the biological relevance of those genes. Independent symptom GWAS, stronger cell-type eQTL resources, and functional studies in human iPSC-derived oligodendrocytes and excitatory neurons would help determine whether the highest-priority associations reflect changes in cellular energy support or mitochondrial translation. The present findings do not support treatment selection or the clinical use of NAD⁺ precursors for depressive fatigue.**

## **Conclusion**

**Within the targeted bulk TWAS screen, fatigue showed the strongest nominal enrichment for oxidative phosphorylation and NAD biosynthesis. At 3p21.31, oligodendrocyte *LIMD1* had stronger shared-variant support for fatigue than excitatory-neuron *LARS2*, despite the stronger bulk TWAS ranking of *LARS2*. Excitatory-neuron *MRPS27* provided a directionally consistent but weaker lead across fatigue, anhedonia, and depressed mood. The *NAMPT* region, OPC/COP *SLC25A12*, and the pooled *LARS2* psychomotor result remain exploratory. Together, the analyses identify candidates for replication and show where bulk expression associations and cell-type shared-variant evidence lead to different conclusions.**

## **Figure legends**

**Figure 1\. Workflow for integrating depressive-symptom GWAS with brain cell-type eQTLs. Precomputed TWAS scores were reaggregated for a regional gene comparison. Case-enriched symptom GWAS and brain cell-type cis-eQTL summary statistics were matched at selected loci. Pairwise approximate Bayes factor colocalization used the full harmonized SNP set, whereas LD-dependent follow-up used ranked subsets and recorded whether empirical or fallback LD was used. Separate analyses examined conditional signals in the proximal 3p21.31 interval and regional sharing between symptom GWAS. Descriptive prioritization tiers were reported separately from false-discovery-rate adjustment.**

**Figure 2\. Oligodendrocyte LIMD1 and fatigue. Oligodendrocyte LIMD1 expression and fatigue showed the strongest shared-variant support among the tested cell-type–symptom pairs (baseline PP.H4 \= .912; .509–.981 across sharing priors). The six-instrument cis-IVW estimate was negative (β \= −.169, nominal p \= 3.56 × 10⁻⁴), but the single-instrument SMR result did not meet the 5% false-discovery-rate threshold. Prior studies link LIMD1 to HIF-1α turnover and, separately, oligodendroglial MCT1 to axonal metabolic support. Dashed links indicate the untested hypothesis that LIMD1-dependent HIF signaling alters metabolic support in mature oligodendrocytes. The genetic analyses do not establish expression mediation or a mechanism for fatigue.**

**Figure 3\. Why the bulk LARS2 signal does not resolve 3p21.31. LARS2 remained the leading regional bulk TWAS candidate for fatigue after accounting for an assumed correlation among the six input scores (adjusted Z \= \+4.68; ACAT p \= 4.6 × 10⁻⁵). Yet excitatory-neuron LARS2 expression and fatigue favored distinct variants (PP.H3 \= .820; PP.H4 \= .067), whereas oligodendrocyte LIMD1 expression and fatigue showed stronger shared-variant support (PP.H4 \= .912). The LARS2 comparison continued to favor distinct variants after conditioning fatigue on rs9825041 (PP.H3 \= .834; PP.H4 \= .037). The conditioned and unconditioned analyses used different SNP sets, so the change in posteriors cannot be attributed to conditioning alone. Neither analysis resolved a causal variant at the locus.**

**Figure 4\. Neuronal MRPS27 and the overlap between fatigue and affective symptoms. Excitatory-neuron MRPS27 SMR and two-instrument cis-IVW estimates were negative for fatigue, anhedonia, and depressed mood, but none of the SMR associations met the 5% false-discovery-rate threshold. In a separate GWAS-only analysis near MRPS27, fatigue and anhedonia were the highest-ranked shared subset, with a posterior below .01 under both tested priors. The consistent directions motivate follow-up of mitochondrial translation and neuronal energy supply, but do not establish a variant shared across the symptoms or an ATP-mediated effect.**

## **Declarations**

**Conflict of Interest:** None declared.

**Funding Declaration:** This research received no specific grant from any funding agency in the public, commercial, or not-for-profit sectors.

**Ethics Declaration:** **Not applicable. This study analyzed previously generated summary statistics and did not recruit participants or analyze individual-level records.**

**Data availability:** **The symptom GWAS are described by Adams et al. \[3\]. The brain cell-type eQTL data are described by Bryois et al. \[7\] and archived at [Zenodo](https://zenodo.org/records/7276971). The bulk expression prediction models were derived from GTEx v8 \[10\], and the [European-ancestry LD reference panel](https://zenodo.org/records/14142263) was derived from the 1000 Genomes Project \[11\].**

## **References**

1. Zimmerman M, Ellison W, Young D, Chelminski I, Dalrymple K. How many different ways do patients meet the diagnostic criteria for major depressive disorder? *Compr Psychiatry*. 2015;56:29–34. [doi:10.1016/j.comppsych.2014.09.007](https://doi.org/10.1016/j.comppsych.2014.09.007)  
2. Wray NR, Ripke S, Mattheisen M, et al. Genome-wide association analyses identify 44 risk variants and refine the genetic architecture of major depression. *Nat Genet*. 2018;50:668–681. [doi:10.1038/s41588-018-0090-3](https://doi.org/10.1038/s41588-018-0090-3)  
3. Adams MJ, Thorp JG, Jermy BS, et al. Genome-wide meta-analysis of ascertainment and symptom structures of major depression in case-enriched and community cohorts. *Psychol Med*. 2024;54:3459–3468. [doi:10.1017/S0033291724001880](https://doi.org/10.1017/S0033291724001880)  
4. **Karabatsiakis A, et al. Mitochondrial respiration in peripheral blood mononuclear cells correlates with depressive subsymptoms and severity of major depression. *Transl Psychiatry*. 2014;4:e397. [doi:10.1038/tp.2014.44](https://doi.org/10.1038/tp.2014.44)**  
5. Milaneschi Y, Lamers F, Berk M, Penninx BWJH. Depression heterogeneity and its biological underpinnings: toward immunometabolic depression. *Biol Psychiatry*. 2020;88:369–380. [doi:10.1016/j.biopsych.2020.01.014](https://doi.org/10.1016/j.biopsych.2020.01.014)  
6. **Wainberg M, Sinnott-Armstrong N, Mancuso N, et al. Opportunities and challenges for transcriptome-wide association studies. *Nat Genet*. 2019;51:592–599. [doi:10.1038/s41588-019-0385-z](https://doi.org/10.1038/s41588-019-0385-z)**  
7. **Bryois J, Calini D, Macnair W, et al. Cell-type-specific cis-eQTLs in eight human brain cell types identify novel risk genes for psychiatric and neurological disorders. *Nat Neurosci*. 2022;25:1104–1112. [doi:10.1038/s41593-022-01128-z](https://doi.org/10.1038/s41593-022-01128-z)**  
8. Gusev A, Ko A, Shi H, et al. Integrative approaches for large-scale transcriptome-wide association studies. *Nat Genet*. 2016;48:245–252. [doi:10.1038/ng.3506](https://doi.org/10.1038/ng.3506)  
9. **Gamazon ER, Wheeler HE, Shah KP, et al. A gene-based association method for mapping traits using reference transcriptome data. *Nat Genet*. 2015;47:1091–1098. [doi:10.1038/ng.3367](https://doi.org/10.1038/ng.3367)**  
10. GTEx Consortium. The GTEx Consortium atlas of genetic regulatory effects across human tissues. *Science*. 2020;369:1318–1330. [doi:10.1126/science.aaz1776](https://doi.org/10.1126/science.aaz1776)  
11. **1000 Genomes Project Consortium. A global reference for human genetic variation. *Nature*. 2015;526:68–74. [doi:10.1038/nature15393](https://doi.org/10.1038/nature15393)**  
12. **Stouffer SA, Suchman EA, DeVinney LC, Star SA, Williams RM Jr. *The American Soldier: Adjustment During Army Life*. Vol. 1\. Princeton University Press; 1949\.**  
13. **Liu Y, Xie J. Cauchy combination test: a powerful test with analytic p-value calculation under arbitrary dependency structures. *J Am Stat Assoc*. 2020;115:393–402. [doi:10.1080/01621459.2018.1554485](https://doi.org/10.1080/01621459.2018.1554485)**  
14. Agrawal A, Balcı H, Hanspers K, et al. WikiPathways 2024: next generation pathway database. *Nucleic Acids Res*. 2024;52:D679–D689. [doi:10.1093/nar/gkad960](https://doi.org/10.1093/nar/gkad960)  
15. Kanehisa M, Furumichi M, Sato Y, Kawashima M, Ishiguro-Watanabe M. KEGG for taxonomy-based analysis of pathways and genomes. *Nucleic Acids Res*. 2023;51:D587–D592. [doi:10.1093/nar/gkac963](https://doi.org/10.1093/nar/gkac963)  
16. Fabregat A, Jupe S, Matthews L, et al. The Reactome Pathway Knowledgebase. *Nucleic Acids Res*. 2018;46:D649–D655. [doi:10.1093/nar/gkx1132](https://doi.org/10.1093/nar/gkx1132)  
17. Mootha VK, Lindgren CM, Eriksson KF, et al. PGC-1α-responsive genes involved in oxidative phosphorylation are coordinately downregulated in human diabetes. *Nat Genet*. 2003;34:267–273. [doi:10.1038/ng1180](https://doi.org/10.1038/ng1180)  
18. Liberzon A, Birger C, Thorvaldsdóttir H, Ghandi M, Mesirov JP, Tamayo P. The Molecular Signatures Database hallmark gene set collection. *Cell Syst*. 2015;1:417–425. [doi:10.1016/j.cels.2015.12.004](https://doi.org/10.1016/j.cels.2015.12.004)  
19. **Gene Ontology Consortium. The Gene Ontology resource: enriching a GOld mine. *Nucleic Acids Res*. 2021;49:D325–D334. [doi:10.1093/nar/gkaa1113](https://doi.org/10.1093/nar/gkaa1113)**  
20. **Benjamini Y, Hochberg Y. Controlling the false discovery rate: a practical and powerful approach to multiple testing. *J R Stat Soc Series B*. 1995;57:289–300. [doi:10.1111/j.2517-6161.1995.tb02031.x](https://doi.org/10.1111/j.2517-6161.1995.tb02031.x)**  
21. **Wakefield J. Bayes factors for genome-wide association studies: comparison with P-values. *Genet Epidemiol*. 2009;33:79–86. [doi:10.1002/gepi.20359](https://doi.org/10.1002/gepi.20359)**  
22. **Giambartolomei C, Vukcevic D, Schadt EE, et al. Bayesian test for colocalisation between pairs of genetic association studies using summary statistics. *PLoS Genet*. 2014;10:e1004383. [doi:10.1371/journal.pgen.1004383](https://doi.org/10.1371/journal.pgen.1004383)**  
23. **Wallace C. Eliciting priors and relaxing the single causal variant assumption in colocalisation analyses. *PLoS Genet*. 2020;16:e1008720. [doi:10.1371/journal.pgen.1008720](https://doi.org/10.1371/journal.pgen.1008720)**  
24. **Yang J, Ferreira T, Morris AP, et al. Conditional and joint multiple-SNP analysis of GWAS summary statistics identifies additional variants influencing complex traits. *Nat Genet*. 2012;44:369–375. [doi:10.1038/ng.2213](https://doi.org/10.1038/ng.2213)**  
25. **Zou Y, Carbonetto P, Wang G, Stephens M. Fine-mapping from summary data with the “Sum of Single Effects” model. *PLoS Genet*. 2022;18:e1010299. [doi:10.1371/journal.pgen.1010299](https://doi.org/10.1371/journal.pgen.1010299)**  
26. **Wallace C. A more accurate method for colocalisation analysis allowing for multiple causal variants. *PLoS Genet*. 2021;17:e1009440. [doi:10.1371/journal.pgen.1009440](https://doi.org/10.1371/journal.pgen.1009440)**  
27. **Zhu Z, Zhang F, Hu H, et al. Integration of summary data from GWAS and eQTL studies predicts complex trait gene targets. *Nat Genet*. 2016;48:481–487. [doi:10.1038/ng.3538](https://doi.org/10.1038/ng.3538)**  
28. **Hemani G, Tilling K, Davey Smith G. Orienting the causal relationship between imprecisely measured traits using GWAS summary data. *PLoS Genet*. 2017;13:e1007081. [doi:10.1371/journal.pgen.1007081](https://doi.org/10.1371/journal.pgen.1007081)**  
29. **Burgess S, Zuber V, Valdes-Marquez E, Sun BB, Hopewell JC. Mendelian randomization with fine-mapped genetic data: choosing from large numbers of correlated instrumental variables. *Genet Epidemiol*. 2017;41:686–703. [doi:10.1002/gepi.22077](https://doi.org/10.1002/gepi.22077)**  
30. **Foley CN, Staley JR, Breen PG, et al. A fast and efficient colocalization algorithm for identifying shared genetic risk factors across multiple traits. *Nat Commun*. 2021;12:764. [doi:10.1038/s41467-020-20885-8](https://doi.org/10.1038/s41467-020-20885-8)**  
31. **Foxler DE, Bridge KS, James V, et al. The LIMD1 protein bridges an association between the prolyl hydroxylases and VHL to repress HIF-1 activity. *Nat Cell Biol*. 2012;14:201–208. [doi:10.1038/ncb2424](https://doi.org/10.1038/ncb2424)**  
32. **Foxler DE, Bridge KS, Foster JG, et al. A HIF–LIMD1 negative feedback mechanism mitigates the pro-tumorigenic effects of hypoxia. *EMBO Mol Med*. 2018;10:e8304. [doi:10.15252/emmm.201708304](https://doi.org/10.15252/emmm.201708304)**  
33. **Yuen TJ, Silbereis JC, Griveau A, et al. Oligodendrocyte-encoded HIF function couples postnatal myelination and white matter angiogenesis. *Cell*. 2014;158:383–396. [PMID:25018103](https://pubmed.ncbi.nlm.nih.gov/25018103/)**  
34. **Lee Y, Morrison BM, Li Y, et al. Oligodendroglia metabolically support axons and contribute to neurodegeneration. *Nature*. 2012;487:443–448. [doi:10.1038/nature11314](https://doi.org/10.1038/nature11314)**  
35. **Fünfschilling U, Supplie LM, Mahad D, et al. Glycolytic oligodendrocytes maintain myelin and long-term axonal integrity. *Nature*. 2012;485:517–521. [PMID:22622581](https://pubmed.ncbi.nlm.nih.gov/22622581/)**  
36. **Saab AS, Tzvetavona ID, Trevisiol A, et al. Oligodendroglial NMDA receptors regulate glucose import and axonal energy metabolism. *Neuron*. 2016;91:119–132. [doi:10.1016/j.neuron.2016.06.025](https://doi.org/10.1016/j.neuron.2016.06.025)**  
37. **Ibar C, Kirichenko E, Keepers B, et al. Tension-dependent regulation of mammalian Hippo signaling through LIMD1. *J Cell Sci*. 2018;131:jcs214700. [doi:10.1242/jcs.214700](https://doi.org/10.1242/jcs.214700)**  
38. **James V, Zhang Y, Foxler DE, et al. LIM-domain proteins, LIMD1, Ajuba, and WTIP are required for microRNA-mediated gene silencing. *Proc Natl Acad Sci USA*. 2010;107:12499–12504. [PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=%22LIM-domain+proteins%2C+LIMD1%2C+Ajuba%2C+and+WTIP+are+required+for+microRNA-mediated+gene+silencing%22)**  
39. **Davies SMK, et al. MRPS27 is a pentatricopeptide repeat domain protein required for the translation of mitochondrially encoded proteins. *FEBS Lett*. 2012\. [doi:10.1016/j.febslet.2012.07.043](https://doi.org/10.1016/j.febslet.2012.07.043)**  
40. **Lightowlers RN, Rozanska A, Chrzanowska-Lightowlers ZM. Mitochondrial protein synthesis: figuring the fundamentals, complexities and complications, of mammalian mitochondrial translation. *FEBS Lett*. 2014;588:2496–2503. [doi:10.1016/j.febslet.2014.05.054](https://doi.org/10.1016/j.febslet.2014.05.054)**  
41. **Attwell D, Laughlin SB. An energy budget for signaling in the grey matter of the brain. *J Cereb Blood Flow Metab*. 2001;21:1133–1145. [doi:10.1097/00004647-200110000-00001](https://doi.org/10.1097/00004647-200110000-00001)**  
42. **Harris JJ, Jolivet R, Attwell D. Synaptic energy use and supply. *Neuron*. 2012;75:762–777. [doi:10.1016/j.neuron.2012.08.019](https://doi.org/10.1016/j.neuron.2012.08.019)**  
43. **Rangaraju V, Calloway N, Ryan TA. Activity-driven local ATP synthesis is required for synaptic function. *Cell*. 2014;156:825–835. [doi:10.1016/j.cell.2013.12.042](https://doi.org/10.1016/j.cell.2013.12.042)**  
44. **Russo SJ, Nestler EJ. The brain reward circuitry in mood disorders. *Nat Rev Neurosci*. 2013;14:609–625. [doi:10.1038/nrn3381](https://doi.org/10.1038/nrn3381)**  
45. **Treadway MT, Zald DH. Reconsidering anhedonia in depression: lessons from translational neuroscience. *Neurosci Biobehav Rev*. 2011;35:537–555. [doi:10.1016/j.neubiorev.2010.06.006](https://doi.org/10.1016/j.neubiorev.2010.06.006)**  
46. **Ramsey KM, Yoshino J, Brace CS, et al. Circadian clock feedback cycle through NAMPT-mediated NAD⁺ biosynthesis. *Science*. 2009;324:651–654. [doi:10.1126/science.1171641](https://doi.org/10.1126/science.1171641)**  
47. **Nakahata Y, Sahar S, Astarita G, Kaluzova M, Sassone-Corsi P. Circadian control of the NAD⁺ salvage pathway by CLOCK-SIRT1. *Science*. 2009;324:654–657. [doi:10.1126/science.1170803](https://doi.org/10.1126/science.1170803)**  
48. **Yoon MJ, Yoshida M, Johnson S, et al. SIRT1-mediated eNAMPT secretion from adipose tissue regulates hypothalamic NAD⁺ and function in mice. *Cell Metab*. 2015;21:706–717. [doi:10.1016/j.cmet.2015.05.002](https://doi.org/10.1016/j.cmet.2015.05.002)**  
49. **Milaneschi Y, et al. Genetic association of major depression with atypical features and obesity-related immunometabolic dysregulations. *JAMA Psychiatry*. 2017;74:1214–1225. [doi:10.1001/jamapsychiatry.2017.3016](https://doi.org/10.1001/jamapsychiatry.2017.3016)**  
50. **Palmieri L, Pardo B, Lasorsa FM, et al. Citrin and aralar1 are Ca²⁺-stimulated aspartate/glutamate transporters in mitochondria. *EMBO J*. 2001;20:5060–5069. [doi:10.1093/emboj/20.18.5060](https://doi.org/10.1093/emboj/20.18.5060)**  
51. **Wibom R, Lasorsa FM, Töhönen V, et al. AGC1 deficiency associated with global cerebral hypomyelination. *N Engl J Med*. 2009;361:489–495. [doi:10.1056/NEJMoa0900591](https://doi.org/10.1056/NEJMoa0900591)**  
52. **Pierce SB, Gersak K, Michaelson-Cohen R, et al. Mutations in LARS2, encoding mitochondrial leucyl-tRNA synthetase, lead to premature ovarian failure and hearing loss in Perrault syndrome. *Am J Hum Genet*. 2013;92:614–620. [doi:10.1016/j.ajhg.2013.03.007](https://doi.org/10.1016/j.ajhg.2013.03.007)**  
53. **Bennabi D, Vandel P, Papaxanthis C, Pozzo T, Haffen E. Psychomotor retardation in depression: a systematic review of diagnostic, pathophysiologic, and therapeutic implications. *Biomed Res Int*. 2013;2013:158746. [doi:10.1155/2013/158746](https://doi.org/10.1155/2013/158746)**  
54. **Kann O, Huchzermeyer CE, Kovács R, Wirtz S, Schuelke M. Gamma oscillations in the hippocampus require high complex I gene expression and strong functional performance of mitochondria. *Brain*. 2011;134:345–358. [doi:10.1093/brain/awq333](https://doi.org/10.1093/brain/awq333)**

