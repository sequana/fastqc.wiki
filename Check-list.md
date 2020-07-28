# Before launching the pipeline

1. check the content of the script **fastqc.sh**, especially on a SLURM cluster to check the slurm options. 

# After the pipeline has finished:

1. check that the file **summary.html** exists. If not, it means something went wrong in creating the HTML file. If so, check whether the file multiqc/multiqc_report.html exists