## Tools and Parameters

This section describes each tool used in the Nanosake (hybrid assembly) pipeline, along with the key parameters set for each step. The pipeline is orchestrated using Snakemake and leverages Singularity containers for reproducibility.

### 1. Flye

**Purpose:**  
Long-read assembly of nanopore data.

**Command:**  
`flye --nano-hq {input.trimmed} -g {params.size} -o {params.assembly_dir} -t {params.threads} {params.flye_options}`

**Key Parameters:**
- `--nano-hq`: Input high-quality nanopore reads.
- `-g`: Genome size (from `config.yaml`, e.g., `5m`).
- `-o`: Output directory.
- `-t`: Number of threads (from `config.yaml`, e.g., `12`).
- Additional options from `flye_options` in config.yaml (e.g., `--plasmids --trestle --debug`).

### 2. Medaka

**Purpose:**  
Polishing the Flye assembly using nanopore reads.

**Command:**  
`medaka_consensus -i {input.trimmed} -d {input.flye_assembly} -o {params.medaka_out_dir} -t {params.threads} -m {params.model}`

**Key Parameters:**
- `-i`: Input nanopore reads.
- `-d`: Draft assembly from Flye.
- `-o`: Output directory.
- `-t`: Number of threads (from `config.yaml`).
- `-m`: Medaka model (from `config.yaml`, e.g., `r941_min_high_g303`).

### 3. BWA

**Purpose:**  
Aligning Illumina reads to the Medaka polished assembly.

**Command:**  
`bwa index {input.medaka_assembly}`  
`bwa mem -t12 -a {input.medaka_assembly} {input.r1} > {output.samout_1}`  
`bwa mem -t12 -a {input.medaka_assembly} {input.r2} > {output.samout_2}`

**Key Parameters:**
- `-t`: Number of threads (set to 12).
- `-a`: Output all alignments.

### 4. Polypolish

**Purpose:**  
Polishing the assembly using Illumina alignments.

**Command:**  
```
polypolish filter --in1 {input.samout_1} --in2 {input.samout_2} --out1 {output.filtersam1} --out2 {output.filtersam2}
polypolish polish {input.medaka_assembly} {output.filtersam1} {output.filtersam2} > {output.flye_medaka_polypolish}
```

**Key Parameters:**
- `filter`: Filters SAM alignments for polishing.
- `polish`: Performs the actual polishing using filtered alignments.

### 5. Prokka

**Purpose:**  
Genome annotation.

**Command:**  
`prokka {params.options} --strain {params.prefix} -outdir {params.prokka_dir} -prefix {params.prefix}_flye_medaka_polypolish {input.flye_medaka_polypolish_wo_circ}`

**Key Parameters:**
- `--strain`: Sample name.
- `-outdir`: Output directory.
- `-prefix`: Output file prefix.
- Additional options from `prokka_options` in config.yaml (e.g., `--force --kingdom Bacteria --rfam`).

### 6. QUAST

**Purpose:**  
Assembly quality assessment.

**Command:**  
```
quast.py {input.flye_assembly} -o {params.quast_dir}_flye
quast.py {input.medaka_out} -o {params.quast_dir}_medaka
quast.py {input.flye_medaka_polypolish} -o {params.quast_dir}_flye_medaka_polypolish
```

**Key Parameters:**
- Input assemblies: Flye, Medaka, and Polypolish outputs.
- `-o`: Output directory.

### 7. BUSCO

**Purpose:**  
Assessment of assembly completeness using single-copy orthologs.

**Command:**  
`busco -f -i {input.flye_medaka_polypolish} -m genome -l bacteria_odb12 -o {params.busco_outpath}.flye_medaka_polypolish`

**Key Parameters:**
- `-f`: Force overwrite.
- `-i`: Input assembly.
- `-m genome`: Genome mode.
- `-l bacteria_odb12`: Lineage dataset.
- `-o`: Output prefix.

### 8. MultiQC

**Purpose:**  
Aggregates results from Prokka, BUSCO, and QUAST into a single report.

**Note:**  
MultiQC is not run as part of the main Snakemake pipeline, but is executed as part of the slurm script after the workflow completes.

**Command:**  
```
multiqc --filename multiqc_report -o multiqc -f prokka/ busco/ quast/
```

**Key Points:**
- Only the `prokka/`, `busco/`, and `quast/` folders are included in the MultiQC report.
- The output report is named `multiqc_report` and saved in the `multiqc` directory.

---

This section should help users understand which tools are used, what each step does, and how the main parameters are configured in the pipeline.