To build the phylogenetic tree perform the following commands (substitute NAME with the name of your project): 

# 1. Preliminaries

```
mkdir NAME/data NAME/analysis NAME/scripts
```

## 1.1 Download initial FASTA files from Drive folder: 

The inital files are query.fa, frame.fa and outgroup.fa.fas

https://drive.google.com/drive/folders/1PEmV2jZ3BcI41YKpzMlBSXhTKz7Dolxp?usp=share_link

## 1.2 Remove environmental sequences

### Join frame.fa and outgroup.fa.fas:

```
cat data/frame.fa data/outgroup.fa.fas > data/frame_outgroup.fa
```
### Isolate sequences which are going to be eliminated in a .txt (two options):

1. Download from https://drive.google.com/drive/folders/1PEmV2jZ3BcI41YKpzMlBSXhTKz7Dolxp?usp=share_link the file eliminated.txt.
1. Create your own file with IDs of sequence to be eliminated.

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

From https://drive.google.com/drive/folders/1PEmV2jZ3BcI41YKpzMlBSXhTKz7Dolxp download Bigelowiella_longifila.fasta, Bigelowiella_natans.fasta and Norrisiella_sphaerica.fasta in data folder.  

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
vsearch -sortbylength data/frame_outgroup_eliminated2.fa -output analysis/NAME.sorted.fa -minseqlength 64
vsearch -cluster_smallmem analysis/NAME.sorted.fa -id 0.99 -centroids analysis/NAME.clustered.fa -uc analysis/NAME.clustered.uc
```

Join cluster + query.fa:

```
cat data/query.fa >> analysis/NAME.clustered.fa 
```
			
# 3. Align these sequences using online mafft 
```
mafft --auto analysis/NAME.clustered.fa > analysis/NAME.aligned.fa
```

# 4. Check your alignment using AliView or SeaView
```
aliview
```

# 5. Remove hypervariable using trimal
```
trimal -in analysis/NAME.aligned.fa -out analysis/NAME.trim.fa -gt 0.3 -cons 30 
```
	
# 6. Check your alignment using AliView or SeaView
```
aliview
```
	
# 7. Build the tree using fasttree
```
fasttree -gtr -nt analysis/NAME.trim.fa > analysis/NAME_fasttree.tre 	#Unthreaded
```
	
Check the tree:
```	
figtree
```

# 8. Build the tree using RaxML
```
cd analysis		#The following command cannot present the character "/", so we must go into the folder
raxmlHPC-PTHREADS-SSE3 -T 3 -m GTRCAT -p 31415 -x 20398 -d -f a -N 1000 -n NAME_raxML.tre -s NAME.trim.fa
```