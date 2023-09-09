To build the phylogenetic tree perform the following commands: 

# 1. Preliminaries

```
mkdir tree/data tree/analysis tree/scripts
```

## 1.1 Download initial FASTA files from [phylogeny18S/data](https://github.com/amgonzalezg/master_thesis/tree/main/phylogeny18S/data): 

The inital files are query.fa, frame.fa and outgroup.fa.fas

## 1.2 Remove environmental sequences

### Join frame.fa and outgroup.fa.fas:

```
cat data/frame.fa data/outgroup.fa.fas > data/frame_outgroup.fa
```
Isolate sequences which are going to be eliminated in a .txt:

### Count numbers of sequences in frame_outgroup.fa:
To see the initial number. 
```
grep -c ">" data/frame_outgroup.fa
```
		
### Remove environmental sequences from frame_outgroup.fa:		
```
awk '(NR==FNR) { toRemove[$1]; next } /^>/ { p=1; for(h in toRemove) if (h == $0) p=0 } p' analysis/eliminated.txt data/frame_outgroup.fa > analysis/frame_outgroup_eliminated.fa
```
			
### Count numbers of sequences in frame_outgroup_eliminated.fa:
```
grep -c ">" analysis/frame_outgroup_eliminated.fa 
```
The number should decreased.

## 1.3 Join missing species in one file

```
cat data/Bigelowiella_longifila.fasta data/Bigelowiella_natans.fasta data/Norrisiella_sphaerica.fasta > analysis/missing_sequences.fa
```
**NOTE**: Guttulinopsis_vulgaris.fasta is not included because it disturbs the tree

### Join 'missing_sequences.fasta' to 'frame_outgroup_eliminated.fa ':
```
cat analysis/frame_outgroup_eliminated.fa analysis/missing_sequences.fa > data/frame_outgroup_eliminated2.fa
```
# 2. usearch clustering frame_outgroup_eliminated2.fa
```
vsearch -sortbylength data/frame_outgroup_eliminated2.fa -output analysis/tree.sorted.fa -minseqlength 64
vsearch -cluster_smallmem analysis/tree.sorted.fa -id 0.99 -centroids analysis/tree.clustered.fa -uc analysis/tree.clustered.uc
```

Join cluster + query.fa:

```
cat data/query.fa >> analysis/tree.clustered.fa 
```
			
# 3. Align these sequences using online mafft 
```
mafft --auto analysis/tree.clustered.fa > analysis/tree.aligned.fa
```

# 4. Check your alignment using AliView or SeaView
```
aliview
```

# 5. Remove hypervariable using trimal
```
trimal -in analysis/tree.aligned.fa -out analysis/tree.trim.fa -gt 0.3 -cons 30 
```
	
# 6. Check your alignment using AliView or SeaView
```
aliview
```
	
# 7. Build the tree using fasttree
```
fasttree -gtr -nt analysis/tree.trim.fa > analysis/tree_fasttree.tre 	
```
	
Check the tree:
```	
figtree
```

# 8. Build the tree using RaxML
```
cd analysis		#The following command cannot present the character "/", so we must go into the folder
raxmlHPC-PTHREADS-SSE3 -T 3 -m GTRCAT -p 31415 -x 20398 -d -f a -N 1000 -n tree_raxML.tre -s tree.trim.fa
```