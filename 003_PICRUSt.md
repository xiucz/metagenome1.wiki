PICRUSt v1.0.0
normalize_by_copy_number.py -i output/otu_table.biom -o output/otu-norm.biom
predict_metagenomes.py -i output/otu-norm.biom -o output/picrust.biom
categorize_by_function.py -i output/picrust.biom -c KEGG_Pathways -l 3 -o l3-kegg.biom
biom convert -i l3-kegg.biom -o l3-kegg.txt --to-tsv

0.5% abundance filter (QIIME):
filter_otus_from_otu_table.py -i l3-kegg.biom -o kegg.filt.biom --min_count_fraction 0.005
biom convert -i l3-kegg.biom -o kegg.txt --to-tsv
normalise:
normalize_table.py -i l3-kegg.biom -o kegg-norm.biom
ANOVA
group_significance.py -i kegg-norm.biom -m qiime_mapping.txt -c Description -o kegg-norm.anova.txt -s ANOVA