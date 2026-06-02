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
