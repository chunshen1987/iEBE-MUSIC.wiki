On the Open Science Grid (OSG), simulations are most efficiently performed through the Singularity container. Please follow the following instructions to set up simulations.

# Set up

Log in to the OSG using `ssh [UserName]@login04.osgconnect.net` (The login node could be different for different users). The OSG requires one to specify the project. Once you log in, you can type `connect project` to select your project account. You can add this command in your .bashrc so that it is executed when you log in. 

Once you log in to the OSG, 


- Download the iEBE-MUSIC framework code under your home directory,
```
    git clone https://github.com/chunshen1987/iEBE-MUSIC
```

- Download Singularity image in your public folder (/public/[UserName]/singularity_repos/),
```
   mkdir -p /public/[UserName]/singularity_repos/
   cd /public/[UserName]/singularity_repos/
   singularity pull docker://chunshen1987/iebe-music:main
```
Here you need to replace [UserName] with your username. It is a good practice to add a tag to the singularity image file so that one can distinguish different versions of the image files over time.

Note: Please make sure you have a folder `log` under your home directory (`mkdir -p ~/log`) to store the job output and error log files. Without this folder set properly, all the jobs on OSG will *FAIL*.


# Running Simulations

To generate and run a batch of simulations, you need to start from your home directory,

```
    cd ~
    mkdir [iEBEMUSICTestRun]
    cd [iEBEMUSICTestRun]
    cp ../iEBE-MUSIC/config/parameters_dict_user_IPGlasma.py ./
```

You can call your run folder `[iEBEMUSICTestRun]` any name you think is appropriate. There are a few example parameter files in the `iEBE-MUSIC/config/` folder for different running modes. Then you can generate the job submission scripts using the script `generate_submission_script.py` under the `iEBE-MUSIC/Cluster_supports/OSG` folder,

```
    python3 ../iEBE-MUSIC/Cluster_supports/OSG/generate_submission_script.py 10 1 1 /public/[UserName]/singularity_repos/iebe-music_main.sif parameters_dict_user_IPGlasma.py [JobName]

```
Here you need to replace [UserName] with your username, and give a [JobName]. 

The syntax of generate_submission_script.py can be printed out on screen by calling this script without any additional argument,

```
    python3 ../iEBE-MUSIC/Cluster_supports/OSG/generate_submission_script.py

    Usage: generate_submission_script.py Njobs Nevents_per_job N_threads SingularityImage ParameterFile jobId [bayesFile]
```

If you have a parameter file for Bayesian Analysis, you can pass it to the script as the last optional argument.


After running this script, two files will be generated under your job folder, `run_singularity.sh` and `singularity.submit`. You can then submit the job to OSG by

```
    condor_submit singularity.submit
```

While the jobs are running, you can type `condor_q` to check the progress.

# Collecting Results

After the jobs finish, you can use the following utility scripts to merge individual hdf5 files into one. To collect these hdf5 events, please make sure the `h5py` is available in the system. If not, one can do `module load py-h5py` to load it. It is recommended to perform this merging results under the /public/[UserName] folder as follows,

```
    cd /public/[UserName]
    cp ~/iEBE-MUSIC/Cluster_supports/OSG/collect_results.sh .
    cp ~/iEBE-MUSIC/Cluster_supports/OSG/combine_multiple_hdf5.py .
    ./collect_results.sh ~/[iEBEMUSICTestRun]
```

Here `iEBEMUSICTestRun` represents your job running folder under your home directory. Because you only have 50 GB of disk space under your home directory, you can run the collecting script while the jobs are running. The script will collect the finished events. You can run the same command again later to continue to collect the events together.

After all the simulation events are finished and merged to a single hdf5 file, you can transfer it from OSG to your local computer for final-stage data analysis. You can execute the following command on your *LOCAL* terminal,

```
    scp -pr [UserName]@login04.osgconnect.net:/public/[UserName]/[iEBEMUSICTestRun] .
```

# Analyzing simulation data locally
After merging the .hdf5 files into one and transferring it to your PC, the merged h5 file needs to be analyzed.
On the OSGConnect terminal, copy average_event_spvn_h5_minimumbias.py to /public to transfer it to your PC.
```
    cd /public/$USER
    cp /home/$USER/iEBE-MUSIC/codes/hadronic_afterburner_toolkit_code/ebe_scripts/average_event_spvn_h5_minimumbias.py .
```
Use your local terminal to transfer the [simulationRun] folder and the average_event_spvn_h5_minimumbias.py file to your PC.
```
    scp -pr $USER@login04.osgconnect.net:/public/$USER/average_event_spvn_h5_minimumbias.py .
    scp -pr $USER@login04.osgconnect.net:/public/$USER/[iEBEMUSICTestRun] .
```
Create a folder locally for the data from the observables collected and run the analysis.
```
    mkdir -p observableFolder
    ./average_event_spvn_h5_minimumbias.py [simulationRun/simulationRun.h5] observableFolder > log 2>&1 &
```
