
# Classic example:

By default, the pipeline looks for FastQ files in the current directory. 

    cd data_directory_with_fastq_files
    sequana_fastqc

This step prepares the pipeline. If everything went well, you should follow the instructions to execute the pipeline:

    cd fastqc
    sh fastqc.sh

If you do a local run, the last command will execute a snakemake pipeline locally. If you are on a SLURM cluster, the script *fastqc.sh* should already incorporate the slurm command and you just need to type:

    cd fastqc
    srun -c 1 fastqc.sh  
    # or sbatch -c 1 --wrap "sh fastqc.sh"

# Change the input and output directory.

    sequana_fastqc --input ~/data/project1 --output ~/my_fastqc/project1_qc
    cd project1_qc
    sh fastqc.sh

Once done, go to the output directory and open the **summary.html** file. If everything is fine, you can clean up the directory:

    make clean
