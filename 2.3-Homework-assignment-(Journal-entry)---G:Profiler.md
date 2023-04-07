# Overview
Goal: Run a g profiler enrichment analysis and explore the tool

Time estimated: 2 hours

Actual time spent: 2 hours

# Instructions given on Quercus
Use this list of genes: [genelist.txt](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) as your query set and run a [g:profiler](https://biit.cs.ut.ee/gprofiler/gost) enrichment analysis with the following parameters:
* Data sources: Reactome, Go biological process, and Wiki pathways
* Multiple hypothesis testing - Benjamini hochberg

# Procedure 
The following steps follow the last 10 minutes of the BCB420 lecture7_annotations_and_ORA recording by Ruth Isserlin 
* went to [g:profiler](https://biit.cs.ut.ee/gprofiler/gost)
* copied and pasted the genes in [genelist.txt](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) to the query input space under g:GOSt (default option)
* Under "Advanced options" switch to Benjamini-Hochberg FDR, select "All Results" so we also see non-significant results 
* Under "Data sources", click "clear all", then select Reactome, Go biological process, and Wiki pathways. Also selected "No electronic GO annotation"
* Clicked Run Query 
* Obtained results
* Some gene names mapped to multiple ensemble IDs  
    ![image](https://user-images.githubusercontent.com/48389380/224566982-ac426b63-39c3-4ba0-bda5-2a52dfce670a.png)
    * Click "Select the Ensembl ID with the most GO annotations (for all; first if the same)" and rerun query

Results
    ![image](https://user-images.githubusercontent.com/48389380/224567263-00c75b52-ba7d-46f1-b02a-23ac40021505.png)

# Questions to answer 
1. What is the top term returned in each data source?

    * For GO:BP - immune system process
    
    * For REAC - immune system

    * For WP - allograft rejection 

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

    * GO BP - immune system process: 2014
    * REAC - immune system: 2041
    * WP - allograft rejection: 88

3. How many genes from our query are found in the above genesets?

    * GO BP - immune system process: 255
    * REAC - immune system: 220
    * WP -  allograft rejection: 32

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

    Yes, the top term for GO BP is now regulation of leukocyte proliferation, and the top term of REAC is now immunoregulatory interactions between a Lymphoid and non-Lymphoid cell

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

    Likely the immunoreactive subtype as the top terms are related to the immune system. 