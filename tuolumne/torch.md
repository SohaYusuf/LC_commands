node allocation:
```
flux alloc -N 1 -q pdebug -t 1h
```
load torch env:
```
module load gcc
module load python/3.12
conda activate /usr/workspace/yusuf1/env_name
```
install torch geometric:
```
/usr/workspace/yusuf1/env_name/bin/python -m pip install torch_geometric
```
confirm the path:
```
module unload python
hash -r
conda activate /usr/workspace/yusuf1/env_name
```

try this:
```
cd /usr/workspace/yusuf1/
source ~/.bashrc
flux alloc -N 1 -q pdebug -t 1h
conda deactivate
module load python/3.12
module load rocm/7.1.1
conda activate /usr/workspace/yusuf1/env_name
export PATH="/usr/workspace/yusuf1/env_name/bin:$PATH"
hash -r
which python
python -c "import sys; print(sys.executable); print(sys.prefix)"
python -c "import torch; print(torch.__version__); print(torch.version.hip)"
export HIP_VISIBLE_DEVICES="$ROCR_VISIBLE_DEVICES"
unset ROCR_VISIBLE_DEVICES
chmod +x run_grl_amg.flux
```
Run the script on tuolumne:
```
flux queue list
flux resource list
flux jobs -A
flux batch -N 1 -n 1 -g 1 -t 30m ./run_grl_amg.flux
flux jobs -A
```
tuolumne workspace paths:
```
/g/g90/yusuf1
    dotfiles, shell startup files, tiny helper scripts only

/usr/workspace/yusuf1
    active code repositories
    conda/env directories
    small notebooks/scripts

/p/lustre5/yusuf1
    datasets
    checkpoints
    Ray outputs/temp
    model outputs
    large logs
    archived inactive projects
    VS Code server
```
