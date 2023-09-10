The first step is the reconstruction of a phylogenetic tree to see the position of _Minorisa minuta_ and its relationship with other species. 

* [Phylogeny 18S](https://github.com/delCampoLab/notebook/wiki/Phylogeny-18S)

Then, an assembly of the SAGs is done. The path inside parenthesis indicate where the script has been executed from. The scripts for the analysis are available in [scripts folder](https://github.com/amgonzalezg/master_thesis/tree/main/scripts):

# SAGs Pipeline

All data is available in MARBITS. To access through MARBITS:
```
ssh albamei@salamandra.cmima.csic.es -p 33001
ssh ameigonz@marbits.cmima.csic.es
```


Take the samples I need from the principal folder (/home/ameigonz/MassanaLab/Workplace_Xabi/data/raw):

```
while read -r file; do cp "$file" /home/ameigonz/MassanaLab/myfile/data/raw; done < /home/ameigonz/MassanaLab/myfile/data/names_to_extract.txt
``` 

Copy scripts from the principal folder:

```
cp /home/ameigonz/MassanaLab/Workplace_Xabi/scripts/*.sh /home/ameigonz/MassanaLab/myfile/scripts
```

## 0. Preprocessing

Execute seqkit (from /home/ameigonz/MassanaLab/myfile):
```
sbatch scripts/0.1-seqkit.sh
```

Execute trimgalore (from /home/ameigonz/MassanaLab/myfile):
```
sbatch scripts/0.2-trimgalore.sh 
```

Execute seqkit_post_trimgalore (from /home/ameigonz/MassanaLab/myfile):
```
sbatch scripts/0.3-seqkit_post_trimgalore.sh 
```

## 2. Assembly

Create script 2-spades_assembly.sh and execute it (from /home/ameigonz/MassanaLab/myfile):
```
sbatch scripts/2-spades_assembly.sh 
```

Create script 2.1-filter_length_contigs.sh and execute it (from /home/ameigonz/MassanaLab/myfile): 
```
sbatch scripts/2.1-filter_length_contigs.sh
```

## 3. Assembly statistics

Copy 'config' folder:
```
cp -r easig_sags/SOLA_MAGS_Fran_Latorre/data/clean/config/. myfile/data/clean/config
```

Create script 3.1-quast_busco_tiara.sh and execute it (from /home/ameigonz/MassanaLab/myfile):
```
sbatch scripts/3.1-quast_busco_tiara.sh
```

### BUSCO genes list
Create [busco_ids.txt](https://github.com/amgonzalezg/master_thesis/blob/main/busco_ids.txt) in each SAMPLE (/home/ameigonz/MassanaLab/myfile/data/clean/quast_busco_tiara/busco/${SAMPLE}/run_eukaryota_odb10/busco_sequences):
```
nano
```

Create script generate_busco_list.sh and execute it in each SAMPLE:
```
bash generate_busco_list.sh 
```

Create script join_busco_list.sh and execute it (from /home/ameigonz/MassanaLab/myfile/data/clean/quast_busco_tiara/busco):
```
bash join_busco_list.sh
```

Copy files from remote to local to visualize them in Excel: 
```
scp -r ameigonz@marbits.cmima.csic.es:/home/ameigonz/MassanaLab/myfile/data/clean/quast_busco_tiara/busco/busco_list_joined.txt .	#Inside SALAMANDRA
scp -P 33001 albamei@salamandra.cmima.csic.es:/home/albamei/busco_list_joined.txt .
```

Create script 3.2-quast_busco_tiara_min1000bp.sh and execute it (from /home/ameigonz/MassanaLab/myfile): 
```
sbatch scripts/3.2-quast_busco_tiara_min1000bp.sh 
```

### Reports
Create script 3.3-report_quast_busco_tiara.sh and execute it (from /home/ameigonz/MassanaLab/myfile): 
```
bash scripts/3.3-report_quast_busco_tiara.sh
```

Create script 3.4-report_quast_busco_tiara_min1000bp.sh and execute it (from /home/ameigonz/MassanaLab/myfile): 
```
bash scripts/3.4-report_quast_busco_tiara_min1000bp.sh
```

Copy files from remote to local to execute R script in my laptop with RStudio:
```	
scp -r ameigonz@marbits.cmima.csic.es:/home/ameigonz/MassanaLab/myfile/data/clean/quast_busco_tiara/all_reports .	#Inside SALAMANDRA
scp -P 33001 -r albamei@salamandra.cmima.csic.es:all_reports .
```

## 4. ANI calculation

Copy scaffolds.fasta from each SAG in 'assembly' to 'ANI_Minorisa' (from /home/ameigonz/MassanaLab/myfile/data/clean):
```
cp assembly/P1_17_02957AAE_GAGAATGGTT-TTGCTGCCGA/scaffolds.fasta ANI_Minorisa/P1_17_scaffolds.fasta	
cp assembly/P1_43_02983AAE_CCATCTCGCC-AACCATAGAA/scaffolds.fasta ANI_Minorisa/P1_43_scaffolds.fasta
cp assembly/P1_64_03004AAE_TGGCGCGAAC-AGTATCAGTT/scaffolds.fasta ANI_Minorisa/P1_64_scaffolds.fasta
cp assembly/P1_83_03023AAE_TATGCCTTAC-TAATGTGTCT/scaffolds.fasta ANI_Minorisa/P1_83_scaffolds.fasta
cp assembly/P1_90_03030AAE_ACTTCAAGCG-TTCATGGTTC/scaffolds.fasta ANI_Minorisa/P1_90_scaffolds.fasta
cp assembly/P2_05_03041AAE_ATATGCATGT-CCAGGCACCA/scaffolds.fasta ANI_Minorisa/P2_05_scaffolds.fasta
cp assembly/P2_06_03042AAE_ATGGCGCCTG-AGGCCGTGGA/scaffolds.fasta ANI_Minorisa/P2_06_scaffolds.fasta
cp assembly/P2_15_03051AAE_ATTAACAAGG-ACGAACAACA/scaffolds.fasta ANI_Minorisa/P2_15_scaffolds.fasta
cp assembly/P2_29_03065AAE_AGGCCGTGGA-AACGCACGAG/scaffolds.fasta ANI_Minorisa/P2_29_scaffolds.fasta
cp assembly/P2_31_03067AAE_GCTGACGTTG-AATGCGAACA/scaffolds.fasta ANI_Minorisa/P2_31_scaffolds.fasta
cp assembly/P2_33_03069AAE_TCTAGGCGCG-TTAACCTTCG/scaffolds.fasta ANI_Minorisa/P2_33_scaffolds.fasta
cp assembly/P2_37_03073AAE_AACGAGGCCG-ATCCAGGTAT/scaffolds.fasta ANI_Minorisa/P2_37_scaffolds.fasta
cp assembly/P2_39_03075AAE_TGGCCTCTGT-CGCTGTCTCA/scaffolds.fasta ANI_Minorisa/P2_39_scaffolds.fasta
cp assembly/P2_40_03076AAE_CCAGGCACCA-TAATTAGCGT/scaffolds.fasta ANI_Minorisa/P2_40_scaffolds.fasta
cp assembly/P2_48_03084AAE_AATCCAATTG-CCTCTACATG/scaffolds.fasta ANI_Minorisa/P2_48_scaffolds.fasta
cp assembly/P2_51_03087AAE_ACGTTCCTTA-CACAGCGGTC/scaffolds.fasta ANI_Minorisa/P2_51_scaffolds.fasta
cp assembly/P2_65_03101AAE_AATTCCATCT-GTAACTGAAG/scaffolds.fasta ANI_Minorisa/P2_65_scaffolds.fasta
cp assembly/P2_80_03116AAE_CCTTCTAACA-AGAGCTTATC/scaffolds.fasta ANI_Minorisa/P2_80_scaffolds.fasta
cp assembly/P2_81_03117AAE_CTCGAATATA-TCGACATCTC/scaffolds.fasta ANI_Minorisa/P2_81_scaffolds.fasta
cp assembly/P2_85_03121AAE_AATGCGAACA-TCCGCCAATT/scaffolds.fasta ANI_Minorisa/P2_85_scaffolds.fasta
cp assembly/P2_86_03122AAE_AATTCTTGGA-AAGTTGACAA/scaffolds.fasta ANI_Minorisa/P2_86_scaffolds.fasta
cp assembly/P2_94_03130AAE_CACCTTAATC-TCTATCCTAA/scaffolds.fasta ANI_Minorisa/P2_94_scaffolds.fasta
cp assembly/P3_03_03135AAE_TTCACGAGAC-GTAACAATCT/scaffolds.fasta ANI_Minorisa/P3_03_scaffolds.fasta
cp assembly/P3_04_03136AAE_GCGTGGATGG-CATTGGTCAA/scaffolds.fasta ANI_Minorisa/P3_04_scaffolds.fasta
```

Create file 'list' (inside /home/ameigonz/MassanaLab/myfile/data/clean/ANI_Minorisa):
```
nano list
```

Create script 4.1-ANI_DB_prep.sh and execute it (from /home/ameigonz/MassanaLab/myfile):
```
sbatch scripts/4.1-ANI_DB_prep.sh
```

Create script 4.2-ANI_blast_fast_launcher.sh (with help of David mail) and execute it (from /home/ameigonz/MassanaLab/myfile):
```
sbatch scripts/4.2-ANI_blast_fast_launcher.sh
```

Create scripts 4.3-ANI_results_parser.sh (with help of David mail) and execute (from /home/ameigonz/MassanaLab/myfile):
```
bash scripts/4.3-ANI_results_parser.sh /home/ameigonz/MassanaLab/myfile/data/clean/ANI_Minorisa/list /home/ameigonz/MassanaLab/myfile/data/clean/ANI_Minorisa
```

## 5. Co-assembly
Create script 5-coassembly.sh and execute it (from /home/ameigonz/MassanaLab/myfile):
```
sbatch scripts/5-coassembly.sh 
```

Create script 5.1-filter_length_contigs.sh and execute it (from /home/ameigonz/MassanaLab/myfile): 
```
sbatch scripts/5.1-filter_length_contigs.sh
```

## 6. Co-assembly Statistics 

Create script 6.1-quast_busco_tiara.sh and execute it (from /home/ameigonz/MassanaLab/myfile): 
```
sbatch scripts/6.1-quast_busco_tiara.sh
```

Create script 6.2-quast_busco_tiara_min1000bp.sh and execute it (from /home/ameigonz/MassanaLab/myfile): 
```
sbatch scripts/6.2-quast_busco_tiara_min1000bp.sh 
```

### Reports
Create script 6.3-report_quast_busco_tiara.sh and execute it (from /home/ameigonz/MassanaLab/myfile): 
```
bash scripts/6.3-report_quast_busco_tiara.sh
```

Create script 6.4-report_quast_busco_tiara_min1000bp.sh and execute it (from /home/ameigonz/MassanaLab/myfile): 
```
bash scripts/6.4-report_quast_busco_tiara_min1000bp.sh
```

Copy files from remote to local to execute R script in my laptop with RStudio
```
scp -r ameigonz@marbits.cmima.csic.es:/home/ameigonz/MassanaLab/myfile/data/clean/qbt/all_reports .	#Inside SALAMANDRA
scp -P 33001 -r albamei@salamandra.cmima.csic.es:all_reports .
```

## 7. Assembly Other SAGs

Copy files from Drive to MARBITS: 	 
```
gdown https://drive.google.com/uc?id=1-q5beKaWT6WueUv04V2DkVVLWPzOmor2	#HI.2223.001.N704---S504.CHL10_R2.fastq.gz
gdown https://drive.google.com/uc?id=1-tA5VTSX6HboCW5cQkC56LvC8fcWnS8K	#HI.2223.001.N702---S503.CHL8_R2.fastq.gz 
gdown https://drive.google.com/uc?id=1-trqZn5ezm3ZZJb0Kw1JHGjkHyNMMtcW	#HI.2223.001.N702---S502.CHL1_R2.fastq.gz
gdown https://drive.google.com/uc?id=1-vEaZZPtXzyZdC9vIcijTYhiTtCh1CUR	#HI.2223.001.N701---S503.CHL2_R2.fastq.gz
gdown https://drive.google.com/uc?id=1-xjbMdu9rFT_N2SSEt1G8ffpd38cUKXS	#HI.2223.001.N704---S502.CHL7_R2.fastq.gz
gdown https://drive.google.com/uc?id=1-qk4Ls5FCQfMV-hRGkOjuwyPCF_SRwrb	#HI.2223.001.N704---S504.CHL10_R1.fastq.gz
gdown https://drive.google.com/uc?id=1-v-pTB9DxVNTxgWJwrxFUZ82eEr3vYRF	#HI.2223.001.N702---S503.CHL8_R1.fastq.gzs
gdown https://drive.google.com/uc?id=1-y-TCcfaYaRKz_dXcMVdWryvtnLn9N8k	#HI.2223.001.N701---S503.CHL2_R1.fastq.gz
gdown https://drive.google.com/uc?id=1-y5nWl5XanNuArw-dMajsEj9ticAGAQH	#HI.2223.001.N704---S502.CHL7_R1.fastq.gz
gdown https://drive.google.com/uc?id=100OavErOcut2nsMVFx5b7A9SQrym5SOH	#HI.2223.001.N702---S502.CHL1_R1.fastq.gz
```

### Preprocessing
Create script 7.0.1-seqkit_stats.sh and execute it (from /home/ameigonz/MassanaLab/myfile) 
```
sbatch scripts/7.0.1-seqkit_stats.sh
```

Create script 7.0.2-trimgalore.sh and execute it (from /home/ameigonz/MassanaLab/myfile) 
```
sbatch scripts/7.0.2-trimgalore.sh
```

Create script 7.0.3-seqkit_post_trimgalore.sh and execute it (from /home/ameigonz/MassanaLab/myfile) 
```
sbatch scripts/7.0.3-seqkit_post_trimgalore.sh
```

### Assembly
Create script 7-assembly_OtherSags.sh and execute it (from /home/ameigonz/MassanaLab/myfile) 
```
sbatch scripts/7-assembly_OtherSags.sh
```

### Statistics

Create script 7.2-quast_busco_tiara.sh  and execute it (from /home/ameigonz/MassanaLab/myfile) 
```
sbatch scripts/7.2-quast_busco_tiara.sh
```

Create script 7.4-report_quast_busco_tiara.sh  and execute it (from /home/ameigonz/MassanaLab/myfile) 
```
bash scripts/7.4-report_quast_busco_tiara.sh 
```

Copy files from remote to local to execute R script in my laptop with RStudio:
```
scp -r ameigonz@marbits.cmima.csic.es:/home/ameigonz/MassanaLab/myfile/data/clean/qbt_OtherSAGs/all_reports .	#Inside SALAMANDRA
scp -P 33001 -r albamei@salamandra.cmima.csic.es:all_reports .
```

## 9. Co-assembly of the subset (15 out of 24 SAGs)

Make [samples.txt](https://github.com/amgonzalezg/master_thesis/blob/main/samples.txt.txt) with the subset of SAGs (inside data/clean/coassembly_subset):
```
nano samples.txt
```

Create script 9-coassembly_subset.sh and execute it (from /home/ameigonz/MassanaLab/myfile): 
```
sbatch scripts/9-coassembly_subset.sh 
```

Create script 9.1-filter_length_contigs.sh and execute it (from /home/ameigonz/MassanaLab/myfile): 
```
sbatch scripts/9.1-filter_length_contigs.sh
```

## 10. Co-assembly statistics (15 out of 24 SAGs)

### All contigs
Create script 10.1.1-quast_busco_tiara.sh and execute it (from /home/ameigonz/MassanaLab/myfile): 
```
sbatch scripts/10.1.1-quast_busco_tiara.sh 
```

**Removing bacteria and archaea contigs from qbt_subset**

Keep second column with all names less eukarya, including its name of the first column respectively (/home/ameigonz/MassanaLab/myfile/data/clean/qbt_subset/tiara/tiara_out):
```
awk '$2 ~ /^(archaea|bacteria|organelle|prokarya|unknown)$/ {print $1}' tiara_output > nodes_to_remove
### Open 'nodes_to_remove' and add '>' at the beggininng of each line
```

Remove from 'scaffolds.fasta' the nodes which belong to archaea, bacteria, etc (/home/ameigonz/MassanaLab/myfile/data/clean):
```
grep ">" coassembly_subset/coassembly_output/scaffolds.fasta | wc -l # 786187	
```
 
```
awk '(NR==FNR) { toRemove[$1]; next } /^>/ { p=1; for(h in toRemove) if (h == $0) p=0 } p' qbt_subset/tiara/tiara_out/nodes_to_remove coassembly_subset/coassembly_output/scaffolds.fasta > coassembly_subset/coassembly_output/scaffolds_filtered.fasta
``` 
 	
```
grep ">" coassembly_subset/coassembly_output/scaffolds_filtered.fasta | wc -l # 786151
```

Create script 10.1.2-quast_busco_tiara.sh and execute it (from /home/ameigonz/MassanaLab/myfile): 
``` 	
sbatch scripts/10.1.2-quast_busco_tiara.sh
```

### Contigs (>=1000bp)
Create script 10.2.1-quast_busco_tiara_min1000bp.sh and execute it (from /home/ameigonz/MassanaLab/myfile): 
```
sbatch scripts/10.2.1-quast_busco_tiara_min1000bp.sh
```

**Removing bacteria and archaea contigs from qbt_subset (min1000bp)**

Keep second column with all names less eukarya, including its name of the first column respectively (/home/ameigonz/MassanaLab/myfile/data/clean/qbt_subset/tiara/min1000bp):
```
awk '$2 ~ /^(archaea|bacteria|organelle|prokarya|unknown)$/ {print $1}' tiara_output > nodes_to_remove
### Open 'nodes_to_remove' and add '>' at the beggininng of each line
```

Remove from 'scaffolds_min1000bp.fasta' the nodes which belong to archaea, bacteria, etc (/home/ameigonz/MassanaLab/myfile/data/clean):
```
grep ">" coassembly_subset/coassembly_output/scaffolds_min1000bp.fasta | wc -l # 5430
```

```
awk '(NR==FNR) { toRemove[$1]; next } /^>/ { p=1; for(h in toRemove) if (h == $0) p=0 } p' qbt_subset/tiara/tiara_out/nodes_to_remove coassembly_subset/coassembly_output/scaffolds_min1000bp.fasta > coassembly_subset/coassembly_output/scaffolds_min1000bp_filtered.fasta
```

```
grep ">" coassembly_subset/coassembly_output/scaffolds_min1000bp_filtered.fasta | wc -l # 5394
```

Create script 10.2.2-quast_busco_tiara_min1000bp.sh and execute it (from /home/ameigonz/MassanaLab/myfile): 
```
sbatch scripts/10.2.2-quast_busco_tiara_min1000bp.sh
```

### BUSCO genes list
Copy busco_ids.txt (/home/ameigonz/MassanaLab/myfile/data/clean):
```
cp quast_busco_tiara/busco/P1_17_02957AAE_GAGAATGGTT-TTGCTGCCGA/run_eukaryota_odb10/busco_sequences/busco_ids.txt qbt_subset1/busco/min1000bp/busco_output/run_eukaryota_odb10/busco_sequences
```

Copy script generate_busco_list.sh and execute it:
```
cp quast_busco_tiara/busco/P1_17_02957AAE_GAGAATGGTT-TTGCTGCCGA/run_eukaryota_odb10/busco_sequences/generate_busco_list.sh qbt_subset1/busco/min1000bp/busco_output/run_eukaryota_odb10/busco_sequences
```

Create script generate_busco_list.sh and execute it (from /home/ameigonz/MassanaLab/myfile/data/clean/qbt_subset1/busco/min1000bp/busco_output/run_eukaryota_odb10/busco_sequences):
```
bash generate_busco_list.sh
``` 

Copy files from remote to local to visualize them in Excel: 
```
scp -r ameigonz@marbits.cmima.csic.es:/home/ameigonz/MassanaLab/myfile/data/clean/qbt_subset1/busco/min1000bp/busco_output/run_eukaryota_odb10/busco_sequences/busco_list.txt .	#Inside SALAMANDRA
scp -P 33001 albamei@salamandra.cmima.csic.es:/home/albamei/busco_list.txt .
```

### Reports
Create script 10.3.2-report_quast_busco_tiara.sh and execute it (from /home/ameigonz/MassanaLab/myfile): 
```
bash scripts/10.3.2-report_quast_busco_tiara.sh
```

Create script 10.4.2-report_quast_busco_tiara_min1000bp.sh and execute it (from /home/ameigonz/MassanaLab/myfile): 
```
bash scripts/10.4.2-report_quast_busco_tiara_min1000bp.sh
```

Copy files from remote to local to execute R script in my laptop with RStudio:
```
scp -r ameigonz@marbits.cmima.csic.es:/home/ameigonz/MassanaLab/myfile/data/clean/qbt_subset1/all_reports .	#Inside SALAMANDRA
scp -P 33001 -r albamei@salamandra.cmima.csic.es:all_reports .
```

## 11. Join quast-busco-tiara reports 

Open RStudio and preprocess the Quast, BUSCO and Tiara reports generated in last steps with the script reports.R