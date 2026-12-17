### Benchmark for evaluating local RAG LLMs on EnvGWAS/GWAS tasks, questions with reference answers from GPT models.

#### Domain Knowledge Questions (10–15)
* Q1. What is an environmental genome-wide association study (EnvGWAS)? 
> Reference answer: EnvGWAS is a genome-wide association approach that treats environmental variables or environmental adaptation indicators as phenotypes, enabling identification of genomic regions associated with adaptation to specific environmental conditions.

* Q2. How does EnvGWAS differ from traditional
> GWAS? Reference answer: Traditional GWAS associates genetic variants with biological traits, whereas EnvGWAS associates genetic variants with environmental variables or adaptation-related measures.
* Q3. What is population stratification and why is it important in EnvGWAS?
> Reference answer: Population stratification refers to genetic structure arising from ancestry differences. If unaccounted for, it can create spurious associations between variants and environmental variables.
* Q4. What is a Manhattan plot?
> Reference answer: A Manhattan plot displays association statistics across genomic positions, typically showing chromosome position on the x-axis and negative log-transformed p-values on the y-axis.
* Q5. What does a genomic inflation factor indicate?
> Reference answer: It measures the extent of test statistic inflation caused by confounding factors such as population structure or relatedness.
#### Data Interpretation Questions (10–15)
* Q6. A SNP has a p-value of 1×10⁻⁸. Is it genome-wide significant under a threshold of 5×10⁻⁸?
> Reference answer: Yes. Since 1×10⁻⁸ is smaller than 5×10⁻⁸, the SNP exceeds the significance threshold.
* Q7. In a Manhattan plot, chromosome 5 contains multiple adjacent significant SNPs. What may explain this pattern?
> Reference answer: Linkage disequilibrium may cause nearby variants to show similar association signals due to correlation with the same causal locus.
* Q8. A QQ plot shows strong deviation from the null expectation only in the tail. What does this suggest?
> Reference answer: It suggests a limited number of genuine associations rather than widespread confounding.
* Q9. Why might environmental variables require normalization before analysis?
> Reference answer: Normalization can reduce skewness, improve model assumptions, and make effect estimates more comparable.
* Q10. What biological interpretation can be drawn when a significant SNP is located near a drought-response gene?
> Reference answer: The region may contribute to adaptation to water-limited environments, although functional validation is needed.

#### Analytical Questions (5–10)
* Q11. When would a mixed linear model be preferred over a simple linear regression in EnvGWAS?
> Reference answer: When population structure or relatedness among individuals could confound associations.
* Q12. Why is multiple-testing correction necessary in GWAS
> Reference answer: Millions of variants are tested simultaneously, creating a high risk of false-positive findings.
* Q13. What information is required to create a Manhattan plot?
> Reference answer: Chromosome identifiers, genomic positions, and association p-values for each marker.
* Q14. What is linkage disequilibrium?
> Reference answer: The non-random association of alleles at different loci within a population.
* Q15. Why should environmental variables be carefully selected?
> Reference answer: Poorly chosen variables may not reflect the true selective pressures driving adaptation.

