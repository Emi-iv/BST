# BST
RNA-seq preprocessing workflow

Data: Himes BE ir kt. „RNA-Seq Transcriptome Profiling Identifies CRISPLD2
as a Glucocorticoid Responsive Gene that Modulates Cytokine Function in Airway
Smooth Muscle Cells.“ PLoS One, 2014 m. birželio 13 d., 9(6):e99625 (PMID 24926665).

Samples: SRR1039508, SRR1039509, SRR1039512, SRR1039514
Reference: GENCODE v50, GRCh38 primary assembly (genomas + anotacija)
ir transkriptomas (kallisto). Primary assembly naudojama,
kad ALT haplotipai nesukeltų dirbtinio multimapping.

Struktūra:
hw3/config/config.yaml - mėginiai, keliai, parametrai
hw3/workflow/snakefile - snakemake taisylės
hw3/workflow/envs/ - conda aplinkos kiekvienai taisyklei
hw3/src/download_reads.sh - fastq atsisiuntimas pagla SRR sąrašą
hw3/src/prepare_reference.sh - GENCODE referencijos atsisiuntimas
hw3/src/run_snakemake.sh - paleidimas per SLURM

Naudojimas iš hw3 aplanko":
1. Atsisiųsti duomenis: bash src/download_reads.sh accessions.txt
2. Atsisiųsti referenciją: bash src/prepare_reference.sh
3. Patikrinti: snakemake -n
4. Paleisti per SLURM: sbatch src/run_snakemake.sh

Kitiems tokio paties tipo duomenims (paired-end, žmogus)
pakanka pakeisti config/config.yaml: mėginių sąrašą (samples)
ir FASTQ aplanką (raw_dir). Failai turi vadintis
{mėginys}_1.fastq.gz ir {mėginys}_2.fastq.gz.

Darbo eiga:
FastQC -> Trim Galore -> FastQC -> HISAT2 (indeksas + sulyginimas)
-> featureCounts; kallisto (indeksas + quant);
RSeQC (bam_stat, infer_experiment, read_distribution, 
geneBody_coverage, inner_distance); deepTools (koreliacija, PCA); MultiQC.

Reikalavimai
Snakemake >=9, snakemake-executor-plugin-slurm, conda.