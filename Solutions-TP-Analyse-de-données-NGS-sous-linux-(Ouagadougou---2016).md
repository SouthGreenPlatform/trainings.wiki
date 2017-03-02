### Auteur : C. Tranchant

# SUMMARY
* [Transfert des données et mise en place de l'arborescence](#prerequisites)
* [Visualiser les fichiers fastq](#fastq)
* [Mise en place de l'arborescence](#arbo)
* [Lancement fastqc](#fastqc)
* [Lancement cutadapt](#cutadapt)
* [Lancement du mapping avec bwa](#bwa)

# <a name="prerequisites"></a>Transfert des données et mise en place de l'arborescence
* Transférer le dossier Illumina.zip de votre ordinateur sur le serveur dans le Dossier Data - _filezilla_

* Après s'être connecter sur le serveur via putty, aller dans le répertoire Data

<pre>
bioinfo@bioinfo[bioinfo] pwd                              
/home/bioinfo
bioinfo@bioinfo[bioinfo] cd Data                                    
bioinfo@bioinfo[Data] ls                                             
100_transcrits  Autres  Fasta  Illumina.zip  ProjetAB  ProjetBB  Sample_Data
</pre>

* Dézipper le dossier Illumina contenant les données utilisées pour le TP

<pre>bioinfo@bioinfo[Data] unzip Illumina.zip                              
Archive:  Illumina.zip
   creating: Illumina/
  inflating: Illumina/all_seq_1.fastq
  inflating: Illumina/all_seq_2.fastq
  inflating: Illumina/reference.fasta
  inflating: Illumina/Solexa_mRNA_primers.txt
bioinfo@bioinfo[Data] ls                                             
100_transcrits  Fasta     Illumina.zip  ProjetAB  Sample_Data
Autres          Illumina  __MACOSX      ProjetBB
</pre>

* Lister le contenu du répertoire Illumina 

<pre>
bioinfo@bioinfo[Data] ls -R Illumina                                 
Illumina:
all_seq_1.fastq  all_seq_2.fastq  reference.fasta  Solexa_mRNA_primers.txt

</pre>

# <a name="fastq"></a>Visualiser les fichiers fastq
* Visualiser le début des 2 fichiers fastq 

<pre>
bioinfo@bioinfo[Data] cd Illumina
bioinfo@bioinfo[Illumina] ls
all_seq_1.fastq  all_seq_2.fastq  reference.fasta  Solexa_mRNA_primers.txt
</pre>

<pre>
bioinfo@bioinfo[Illumina] head *fastq 
==> all_seq_1.fastq <==
@RC10_HWUSI-EAS454_0006:1:99:16639:1487#TAGCTT/1
TTCTTGTGTAGATTGGGAAATTTCAGTTGGACTGCATCAATGGGGATCCCCTAGTTGGCCTCAGCAAGTGTGGAAG
+
GGGEGFGGGBGFGGGGGGGDGFGGEGGGGGFGFGGGFGFFGCFGFGAFGGFFFGFGGAGD?FFFFBAEAEBECCBE
@RC10_HWUSI-EAS454_0006:1:110:8483:17695#TAGCTT/1
GAAAAGTGCATCCACACTTGCTGAGGCCAACTAGGGGATCCCCATTGATGCAGTCCAACTGAAATTTCCCAATCTA
+
GGGGGFGDGGGGGGGGGGGGGGGGGGGGGGFEFFEGFFGFGGGG?GFFGGGEGGDFEGEEGEGEFEEDGFB=EBEF
@RC10_HWUSI-EAS454_0006:1:25:5030:7161#TAGCTT/1
NTCAATTCTTGTGTAGATTGGGAAATTTCAGTTGGACTGCATCAATGGGGATCCCCTAGTTGGCCTCAGCAAGTGA

==> all_seq_2.fastq <==
@RC10_HWUSI-EAS454_0006:1:99:16639:1487#TAGCTT/2
TCCACACTTGCTGAGGCCAACTAGGGGATCCCCATTGATGCAGTCCAACTGAAATTTCCCAATCTACACAAGAAAG
+
GFGGGGGFFGGGEGF:FFFFGDA?GDFFFFBEFEFGFFGGFEGGGE=FDFEE:EEFGFGGF:EBGFGADECEB3AD
@RC10_HWUSI-EAS454_0006:1:110:8483:17695#TAGCTT/2
CTCAATTCTTGTGTAGATTGGGAAATTTCAGTTGGACTGCATCAATGGGGATCCCCTAGTTGGCCTCAGCAAGTGT
+
GGGGGGGGGGGGFGGGGGGGGGDGDEFDGGGGGGGGGGGGGFGGFGBGGGF=EGGEGDGEEDFBFBFFFFGGG:FB
@RC10_HWUSI-EAS454_0006:1:25:5030:7161#TAGCTT/2
CACTTGCTGAGGCCAACTAGGGGATCCCCATTGATGCAGTCCAACTGAAATTTCCCAATCTACACAAGAATTGAGA
</pre>

* Visualiser la fin des fichiers fastq

<pre>
bioinfo@bioinfo[Illumina] tail *fastq
==> all_seq_1.fastq <==
+
**+*)'24'3/1/*%%0-/)*$/2*&0.3/$-'*2'*4%,.-#+)12,-0,%*$/$0(3$41)'1%-,$&0&((#'
@Random_Sequence498
TGAGCAACACCCATGTTGGCGAGTTCAAGCCAGACAAGGAAGGGATCGCAGACCAAACACCGAGATGTCCGTTACA
+
32%042/-(*/'3#,%#,-('3,).2-$'./1%/%$2$4&4%%'.0*%'(#//1.1#3/.-+.41&-2,,0$+#-#
@Random_Sequence499
GCTGGTATGAGCGGATACATCTGGACTTTGGCCGAGGCGGAAATTGGCCACTGAGAACGATGTTCGTTCACGACCT
+
4-#2((&.,+,+,%0/0)10+3($*&*-)*44$24,/%1-%#%$20*($/.&+$0'/'+'*0-',++$%%.44044

==> all_seq_2.fastq <==
+
&%*4+.$(%00(/**12+)(4'32010-'/)1.*-,-&(0*$$((4%4*0($'01+#&)*+'%%,/(.#)3$('0.
@Random_Sequence498
CCACCGTGGCTATGGTAAAGGATTCAGTTTCACCCCCAACGGAATGTAGCCCAAATATTACGTGTATGCATTTGCT
+
&21+#2$,'(1,&%'20,0,,,04%-.3.3,2-,#+&$0#1/3#2(4).3/*/0(/('2/)3%1%/&$,&%1*'44
@Random_Sequence499
CGCCCTGTAAACATTGTGAGCGCCCTGCTTTACGTTAGAAGCACATGACACTCCGACCAATAGTCCGTTACGATCC
+
104)-*,&.()+(-33$*'.2,(4$4$43$'2&,4)1)4&3&1)-,-,4$,*2,+3+,$*2,.4#.0*&#)%01)'
bioinfo@bioinfo[Illumina]
</pre>

# <a name="arbo"></a>Mise en place de l'arborescence
* Vérifier qu'il y a le même nombre de séquences dans les 2 fichiers

<pre>
bioinfo@bioinfo[Illumina] wc -l *fastq                                                                                                       
  221748 all_seq_1.fastq
  221748 all_seq_2.fastq
  443496 total
bioinfo@bioinfo[Illumina]
</pre>

* Mise en place de l'arborescence du TP 
(pour éviter d'avoir tous les fichiers au même endroit)

> Répertoire 0_fastq 
<pre>
bioinfo@bioinfo[Illumina] mkdir 0_fastq    
bioinfo@bioinfo[Illumina] pwd            
/home/bioinfo/Data/Illumina
bioinfo@bioinfo[Illumina] cp *fastq 0_fastq                                        
bioinfo@bioinfo[Illumina] ls 0_fastq          
all_seq_1.fastq  all_seq_2.fastq
bioinfo@bioinfo[Illumina] ls -l                                                                                
total 16
drwxrwxr-x 2 bioinfo bioinfo 4096 Nov 18 10:29 0_fastq
-rw-r--r-- 1 bioinfo bioinfo 6632 Sep 12  2013 reference.fasta
-rw-r--r-- 1 bioinfo bioinfo  445 Sep 11  2013 Solexa_mRNA_primers.txt
bioinfo@bioinfo[Illumina] rm -f all_seq_*                        
bioinfo@bioinfo[Illumina] ls -l        
total 16
drwxrwxr-x 2 bioinfo bioinfo 4096 Nov 18 10:29 0_fastq
-rw-r--r-- 1 bioinfo bioinfo 6632 Sep 12  2013 reference.fasta
-rw-r--r-- 1 bioinfo bioinfo  445 Sep 11  2013 Solexa_mRNA_primers.txt
bioinfo@bioinfo[Illumina]
</pre>

> Répertoire Bank

<pre>
bioinfo@bioinfo[Illumina] mkdir Bank                      
bioinfo@bioinfo[Illumina] cp reference.fasta Bank                                                        
bioinfo@bioinfo[Illumina] ls Bank                  
reference.fasta
bioinfo@bioinfo[Illumina] ls                   
0_fastq  Bank  reference.fasta  Solexa_mRNA_primers.txt
bioinfo@bioinfo[Illumina] rm reference.fasta                
rm: remove regular file ‘reference.fasta’? y
bioinfo@bioinfo[Illumina] ls                  
0_fastq  Bank  Solexa_mRNA_primers.txt
bioinfo@bioinfo[Illumina]
</pre> 

# <a name="fastqc"></a>Lancement fastqc
Lancement de fastqc

<pre>
bioinfo@bioinfo[Illumina] ls    
0_fastq  Bank  Solexa_mRNA_primers.txt
bioinfo@bioinfo[Illumina] mkdir 1_fastqc               
bioinfo@bioinfo[Illumina] ls                          
0_fastq  1_fastqc  Bank  Solexa_mRNA_primers.txt
</pre>

<pre>
bioinfo@bioinfo[Illumina] cd 0_fastq                    
bioinfo@bioinfo[0_fastq] fastqc -o ../1_fastqc *fastq                                                                       
Started analysis of all_seq_1.fastq
Approx 5% complete for all_seq_1.fastq
Approx 10% complete for all_seq_1.fastq
Approx 15% complete for all_seq_1.fastq
Approx 20% complete for all_seq_1.fastq
Approx 25% complete for all_seq_1.fastq
Approx 30% complete for all_seq_1.fastq
Approx 35% complete for all_seq_1.fastq
Approx 40% complete for all_seq_1.fastq
Approx 45% complete for all_seq_1.fastq
Approx 50% complete for all_seq_1.fastq
Approx 55% complete for all_seq_1.fastq
Approx 60% complete for all_seq_1.fastq
Approx 65% complete for all_seq_1.fastq
Approx 70% complete for all_seq_1.fastq
Approx 75% complete for all_seq_1.fastq
Approx 80% complete for all_seq_1.fastq
Approx 85% complete for all_seq_1.fastq
Approx 90% complete for all_seq_1.fastq
Approx 95% complete for all_seq_1.fastq
Approx 100% complete for all_seq_1.fastq
Analysis complete for all_seq_1.fastq
Started analysis of all_seq_2.fastq
Approx 5% complete for all_seq_2.fastq
Approx 10% complete for all_seq_2.fastq
Approx 15% complete for all_seq_2.fastq
Approx 20% complete for all_seq_2.fastq
Approx 25% complete for all_seq_2.fastq
Approx 30% complete for all_seq_2.fastq
Approx 35% complete for all_seq_2.fastq
Approx 40% complete for all_seq_2.fastq
Approx 45% complete for all_seq_2.fastq
Approx 50% complete for all_seq_2.fastq
Approx 55% complete for all_seq_2.fastq
Approx 60% complete for all_seq_2.fastq
Approx 65% complete for all_seq_2.fastq
Approx 70% complete for all_seq_2.fastq
Approx 75% complete for all_seq_2.fastq
Approx 80% complete for all_seq_2.fastq
Approx 85% complete for all_seq_2.fastq
Approx 90% complete for all_seq_2.fastq
Approx 95% complete for all_seq_2.fastq
Approx 100% complete for all_seq_2.fastq
Analysis complete for all_seq_2.fastq
bioinfo@bioinfo[0_fastq] ls            
all_seq_1.fastq  all_seq_2.fastq
bioinfo@bioinfo[0_fastq] ls ../1_fastqc                     
all_seq_1_fastqc  all_seq_1_fastqc.zip  all_seq_2_fastqc  all_seq_2_fastqc.zip
bioinfo@bioinfo[0_fastq]
</pre>

# <a name="fastqc"></a>Lancement cutadapt
9 - Lancement de cutadapt

<pre>
bioinfo@bioinfo[0_fastq] cd ..              =
bioinfo@bioinfo[Illumina] pwd                  =
/home/bioinfo/Data/Illumina
bioinfo@bioinfo[Illumina] ls                =
0_fastq  1_fastqc  Bank  Solexa_mRNA_primers.txt
bioinfo@bioinfo[Illumina] mkdir 2_cutadapt                      =
bioinfo@bioinfo[Illumina] ls         
0_fastq  1_fastqc  2_cutadapt  Bank  Solexa_mRNA_primers.txt
</pre>

<pre>
bioinfo@bioinfo[Illumina] cutadapt -O 7 -b GATCGTCGGACTGTAGAACTCTGAAC -B GATCGTCGGACTGTAGAACTCTGAAC -q 30,30 -m 35 -o 2_cutadapt/all_seq_1.CUTADAPT.fastq -p 2_cutadapt/all_seq_2.CUTADAPT.fastq 0_fastq/all_seq_1.fastq 0_fastq/all_seq_2.fastq    

Command line parameters: -O 7 -b GATCGTCGGACTGTAGAACTCTGAAC -B GATCGTCGGACTGTAGAACTCTGAAC -q 30,30 -m 35 -o 2_cutadapt/all_seq_1.CUTADAPT.fastq -p 2_cutadapt/all_seq_2.CUTADAPT.fastq 0_fastq/all_seq_1.fastq 0_fastq/all_seq_2.fastq
Trimming 2 adapters with at most 10.0% errors in paired-end mode ...
Finished in 2.07 s (37 us/read; 1.61 M reads/minute).

=== Summary ===

Total read pairs processed:             55,437
  Read 1 with adapter:                      23 (0.0%)
  Read 2 with adapter:                      28 (0.1%)
Pairs that were too short:              14,362 (25.9%)
Pairs written (passing filters):        41,075 (74.1%)

Total basepairs processed:     8,426,424 bp
  Read 1:     4,213,212 bp
  Read 2:     4,213,212 bp
Quality-trimmed:               2,118,031 bp (25.1%)
  Read 1:     1,078,014 bp
  Read 2:     1,040,017 bp
Total written (filtered):      5,995,894 bp (71.2%)
  Read 1:     2,969,988 bp
  Read 2:     3,025,906 bp

=== First read: Adapter 1 ===

Sequence: GATCGTCGGACTGTAGAACTCTGAAC; Type: variable 5'/3'; Length: 26; Trimmed:                                                                                         23 times.
20 times, it overlapped the 5' end of a read
3 times, it overlapped the 3' end or was within the read

No. of allowed errors:
0-9 bp: 0; 10-19 bp: 1; 20-26 bp: 2

Overview of removed sequences (5')
length  count   expect  max.err error counts
7       8       3.4     0       8
8       11      0.8     0       11
10      1       0.1     1       0 1


Overview of removed sequences (3' or within)
length  count   expect  max.err error counts
9       1       0.2     0       0 1
10      2       0.1     1       0 2

=== Second read: Adapter 2 ===

Sequence: GATCGTCGGACTGTAGAACTCTGAAC; Type: variable 5'/3'; Length: 26; Trimmed:                                                                                         28 times.
26 times, it overlapped the 5' end of a read
2 times, it overlapped the 3' end or was within the read

No. of allowed errors:
0-9 bp: 0; 10-19 bp: 1; 20-26 bp: 2

Overview of removed sequences (5')
length  count   expect  max.err error counts
7       5       3.4     0       5
8       20      0.8     0       20
10      1       0.1     1       0 1


Overview of removed sequences (3' or within)
length  count   expect  max.err error counts
10      1       0.1     1       0 1
11      1       0.0     1       0 1
</pre>

<pre>
bioinfo@bioinfo[Illumina] ls 2_cutadapt
all_seq_1.CUTADAPT.fastq  all_seq_2.CUTADAPT.fastq
bioinfo@bioinfo[Illumina] tail 2_cutadapt/*fastq  
==> 2_cutadapt/all_seq_1.CUTADAPT.fastq <==
+
GGGGDGEGGEGGEGGGEGGGFGGFEBEBCEEEEBEABEE@EEBEEECEFFEFDBEFFBEGGEFF?EFEDEGDGBBD
@RS9_HWI-ST584_0072:6:2104:2875:94627#ACTTGA/1
CAGAGTCACAACCATTAAGGAATTGTATCACAAAACTCGTCCCCGCCAGTCAGGCTCTTATTTATCTGGGTCTCGT
+
GFGFGDHHHHGEEFGFDEGGFFHHF@EDCEFFEE?GDGECEEHEFDFFHDFBECCCFDFACEDD<HCEEEDFFFCD
@RS9_HWI-ST584_0072:6:2106:16614:4852#ACTTGA/1
CAAGAACCGCCCCTGCAAGGTTGTTGAGGTTTCAACCTCTAAAACTGGGAAGCACGGTCACGCCAAGTGCCACTTT
+
GGGGGGGGGGFEGEFGGGGGEGCGGEEEE>FGGGFGGGGEGGGGGGEE<GFGFGFGFGBFGFFGFCEDGGBBEFEE

==> 2_cutadapt/all_seq_2.CUTADAPT.fastq <==
+
HHHHHGGGHGEBFGGHHGGEGHHHEHHHHHGDGHFEHBGFGHHGHHHHHGAC=DCGGGHDFGFGGDDFFFDFF=FA
@RS9_HWI-ST584_0072:6:2104:2875:94627#ACTTGA/2
TTTCACCTTAAGCACACAATCCAACTCCACAATGAAAGTTACTACCAAATACCCAAAGGGTTAACAAAACGTCTAG
+
HHHHHHHHHHGEGGEEGGEGHHHFHGHHGHHHHHEHHH?EFGGIFHHHHEEG@<DFFFDEBGGBGFFFEEEAEDFE
@RS9_HWI-ST584_0072:6:2106:16614:4852#ACTTGA/2
ACCTTAAGCACACAATCCAACTCCACAATGAAAGTTACTACCAAATACCCAAAGGGTTAACAA
+
DDCDEHAHCHFFHHEEHFFBCC6BCEBEED4DA=64.,78A=@@:EDE?DD=AD:<9ECCDCC
bioinfo@bioinfo[Illumina]

</pre>


# <a name="bwa"></a>Lancement du mapping avec bwa

Indexation de la référence
<pre>
bioinfo@bioinfo[Illumina] cd Bank                                               
bioinfo@bioinfo[Bank] ls         
reference.fasta

bioinfo@bioinfo[Bank] bwa index reference.fasta    
[bwa_index] Pack FASTA... 0.00 sec
[bwa_index] Construct BWT for the packed sequence...
[bwa_index] 0.00 seconds elapse.
[bwa_index] Update BWT... 0.00 sec
[bwa_index] Pack forward-only FASTA... 0.00 sec
[bwa_index] Construct SA from BWT and Occ... 0.00 sec
[main] Version: 0.7.12-r1039
[main] CMD: bwa index reference.fasta
[main] Real time: 0.355 sec; CPU: 0.006 sec

bioinfo@bioinfo[Bank] ls              
reference.fasta  reference.fasta.amb  reference.fasta.ann  reference.fasta.bwt  reference.fasta.pac  reference.fasta.sa
bioinfo@bioinfo[Bank]      
</pre>

Lancement du logiciel bwa aln

<pre>
bioinfo@bioinfo[Illumina] ls
0_fastq  1_fastqc  2_cutadapt  Bank  Solexa_mRNA_primers.txt
bioinfo@bioinfo[Illumina] mkdir 3_bwa
bioinfo@bioinfo[Illumina] ls
0_fastq  1_fastqc  2_cutadapt  3_bwa  Bank  Solexa_mRNA_primers.txt
bioinfo@bioinfo[Illumina] bwa aln -f 3_bwa/all_seq_1.CUTADAPT.sai Bank/reference.fasta 2_cutadapt/all_seq_1.CUTADAPT.fastq                    
[bwa_aln] 17bp reads: max_diff = 2
[bwa_aln] 38bp reads: max_diff = 3
[bwa_aln] 64bp reads: max_diff = 4
[bwa_aln] 93bp reads: max_diff = 5
[bwa_aln] 124bp reads: max_diff = 6
[bwa_aln] 157bp reads: max_diff = 7
[bwa_aln] 190bp reads: max_diff = 8
[bwa_aln] 225bp reads: max_diff = 9
[bwa_aln_core] calculate SA coordinate... 0.80 sec
[bwa_aln_core] write to the disk... 0.00 sec
[bwa_aln_core] 41075 sequences have been processed.
[main] Version: 0.7.12-r1039
[main] CMD: bwa aln -f 3_bwa/all_seq_1.CUTADAPT.sai Bank/reference.fasta 2_cutadapt/all_seq_1.CUTADAPT.fastq
[main] Real time: 0.926 sec; CPU: 0.860 sec

bioinfo@bioinfo[Illumina] bwa aln -f 3_bwa/all_seq_2.CUTADAPT.sai Bank/reference.fasta 2_cutadapt/all_seq_2.CUTADAPT.fastq                   
[bwa_aln] 17bp reads: max_diff = 2
[bwa_aln] 38bp reads: max_diff = 3
[bwa_aln] 64bp reads: max_diff = 4
[bwa_aln] 93bp reads: max_diff = 5
[bwa_aln] 124bp reads: max_diff = 6
[bwa_aln] 157bp reads: max_diff = 7
[bwa_aln] 190bp reads: max_diff = 8
[bwa_aln] 225bp reads: max_diff = 9
[bwa_aln_core] calculate SA coordinate... 0.81 sec
[bwa_aln_core] write to the disk... 0.00 sec
[bwa_aln_core] 41075 sequences have been processed.
[main] Version: 0.7.12-r1039
[main] CMD: bwa aln -f 3_bwa/all_seq_2.CUTADAPT.sai Bank/reference.fasta 2_cutadapt/all_seq_2.CUTADAPT.fastq
[main] Real time: 0.949 sec; CPU: 0.875 sec
bioinfo@bioinfo[Illumina] bwa sampe -f 4_bwa/all_seq.sam Bank/reference.fasta 3_bwa/all_seq_1.CUTADAPT.sai 3_bwa/all_seq_2.CUTADAPT.sai 2_cutadapt/all_seq_1.CUTADAPT.fastq 2_cutadapt/seq.2.cleaned.fastq
[bwa_sai2sam_pe] fail to open file '4_bwa/all_seq.sam' : No such file or directory
bioinfo@bioinfo[Illumina] bwa sampe -f 3_bwa/all_seq.sam Bank/reference.fasta 3_bwa/all_seq_1.CUTADAPT.sai 3_bwa/all_seq_2.CUTADAPT.sai 2_cutadapt/all_seq_1.CUTADAPT.fastq 2_cutadapt/seq.2.cleaned.fastq
[bwa_seq_open] fail to open file '2_cutadapt/seq.2.cleaned.fastq' : No such file or directory
bioinfo@bioinfo[Illumina] bwa sampe -f 3_bwa/all_seq.sam Bank/reference.fasta 3_bwa/all_seq_1.CUTADAPT.sai 3_bwa/all_seq_2.CUTADAPT.sai 2_cutadapt/all_seq_1.CUTADAPT.fastq 2_cutadapt/all_seq_2.CUTADAPT.fastq
[bwa_sai2sam_pe_core] convert to sequence coordinate...
[infer_isize] (25, 50, 75) percentile: (133, 197, 263)
[infer_isize] low and high boundaries: 76 and 523 for estimating avg and std
[infer_isize] inferred external isize from 40391 pairs: 206.994 +/- 89.455
[infer_isize] skewness: 0.784; kurtosis: 0.293; ap_prior: 3.25e-05
[infer_isize] inferred maximum insert size: 634 (4.77 sigma)
[bwa_sai2sam_pe_core] time elapses: 0.30 sec
[bwa_sai2sam_pe_core] changing coordinates of 0 alignments.
[bwa_sai2sam_pe_core] align unmapped mate...
[bwa_paired_sw] 73 out of 105 Q17 singletons are mated.
[bwa_paired_sw] 0 out of 466 Q17 discordant pairs are fixed.
[bwa_sai2sam_pe_core] time elapses: 0.02 sec
[bwa_sai2sam_pe_core] refine gapped alignments... 0.06 sec
[bwa_sai2sam_pe_core] print alignments... 0.25 sec
[bwa_sai2sam_pe_core] 41075 sequences have been processed.
[main] Version: 0.7.12-r1039
[main] CMD: bwa sampe -f 3_bwa/all_seq.sam Bank/reference.fasta 3_bwa/all_seq_1.CUTADAPT.sai 3_bwa/all_seq_2.CUTADAPT.sai 2_cutadapt/all_seq_1.CUTADAPT.fastq 2_cutadapt/all_seq_2.CUTADAPT.fastq
[main] Real time: 1.116 sec; CPU: 0.775 sec

</pre>

Lancement du logiciel bwa sampe

