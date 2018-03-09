Welcome to the sequenceTools wiki!
Hi! I have installed the sequenceTools suite using haskell but when I try to run the pileupCaller I get the following error: hPutStr: illegal operation (handle is closed). Do you have any insight on what may be causing this error? I am using a MacOSx operating systemand haskell was installed using homebrew. Full command used was as follows:

samtools mpileup -R -B -q30 -Q20 -l pileup_files/pos_list.txt -f ~/Data_analyses/Ref-seqs/hg19-25chr-rCRS.mod.fa BAMfiles/PI_51.all.merged.uniq.rmdup.rescaled.bam | \
pileupCaller --sampleNames PI_51 --samplePopName PR -f ref.snp -o EigenStrat -e PI_51.ref >  PI_51.ref.geno

Any help would be much appreciated!

Thank you,

Maria
