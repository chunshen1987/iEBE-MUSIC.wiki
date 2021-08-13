Welcome to the iEBE-MUSIC wiki!
# Generating Simulation Jobs
## Initialize interactive node
`srun -q debug -N 1 -n 4 --mem=16G -t 24:0:0 --pty bash`
## Generate jobs
`./generate_jobs.py -w folder_name -c wsugrid -n 64 -n_hydro 16 -n_urqmd 4 --n_threads 4 -par parameters_dict_user_IPGlasma.py --nocopy`
## Submit generated jobs
`./submit_all_jobs.sh folder_name/ requeue`
## Collect results
`./collect_events.sh file_name/ ../results/`
## Analyze result and run in background
`./average_event_spvn_h5_minimumbias.py ../results/file_name/file_name.h5 ../spvn > log 2>&1 &`
## Zipping files
-
