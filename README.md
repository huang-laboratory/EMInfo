# EMInfo

## 📄 Overview
Deciphering Protein Secondary Structures and Nucleic Acids in Cryo-EM Maps Using Deep Learning

<a href="#"><img src="https://img.shields.io/badge/Linux-Tested-yellow?logo=Linux&style=for-the-badge"/></a>   <a href="https://www.gnu.org/licenses/gpl-3.0.en.html#license-text"><img src="https://img.shields.io/badge/GPL%20License-v3.0-purple.svg?logo=GNU&style=for-the-badge"/></a>

<a href="https://pytorch.org/"><img src="https://img.shields.io/badge/PyTorch-v2.0-red.svg?logo=PyTorch&style=for-the-badge"/></a>   <a href="https://developer.nvidia.com/cuda-toolkit"><img src="https://img.shields.io/badge/CUDA-v11.7-green.svg?logo=Nvidia&style=for-the-badge"/></a>   <a href="https://python.org"><img src="https://img.shields.io/badge/python-v3.9-blue.svg?logo=python&style=for-the-badge"/></a>

Copyright (C) 2025 Hong Cao, Jiahua He, Tao Li, Sheng-You Huang and Huazhong University of Science and Technology

<img src='assets/workflow.jpg' width='800'>



## ✨ Requirements

**Platform**: Linux (Mainly tested on CentOS 7).

**GPU**: A GPU with >10 GB memory is required, advanced GPU like A100 is recommended.



## ⚡ Installation

#### 1. Download EMInfo
Download EMInfo via github
```
git clone https://github.com/huang-laboratory/EMInfo.git
cd EMInfo
```

### 2. Create conda environment
```
conda env create -f environment.yml
```
If conda fails, you could install the packages youself. Basically. you can first create an environment named **eminfo_env** by `conda create -n eminfo_env python=3.9`, then install the packages listed in environment.yml using conda or pip.

### 3. Set the EMInfo.sh
Set **"EMInfo_home"** to the root directory of EMInfo, for example, if EMInfo is unzipped to "/home/data/EMInfo", set `EMInfo_home="/home/data/EMInfo"`

Set **"active"** to path of conda activator, for example
```
activate="/home/data/anaconda3/bin/activate
```

set **"EMInfo_env"** to name of the python conda virtual environment that have all the required packages installed. An conda environment named "eminfo_env" will be created using the quick installation command, so `EMInfo_env="eminfo_env"`. If the environment is built with a different name, users should modify **"EMInfo_env"** accordingly.



## 🎯 Usage
Running EMInfo is very straight forward with one command like
```
EMInfo.sh in_map.mrc contour [Options]
```

Required arguments:
```     
in_map.mrc:  File name of input EM density map in MRC2014 format.
contour:   The contour level of input EM density map file (0 was used for the simulated maps).
```

Options:
```
-f  Fold:  Select which fold of the EXP model to use (None means using all folds). (default: None)
-g  GPU_ID:  ID(s) of GPU devices to use. e.g. '0' for GPU #0, and '2,3,6' for GPUs #2, #3, and #6. (default: '0')
-s  STRIDE:  The step of the sliding window for cutting the input map into overlapping boxes. Its value should be an integer within [12,48]. (default: 12)
-b  BATCH_SIZE:  Number of boxes input into EMInfo in one batch. (default: 16)
-p  PDB_PATH:  Input the path of pdb file for evaluate. (default: None)
--evaluate:  Evaluate the F1-score and Q4-accuracy of annotated map
--use_cpu:  Run EMInfo on CPU instead of GPU
```

<br>

**Notes:**
1.  Users can adjust the stride of the sliding window by option `-s` to control the number of overlapping boxes to be calculated. The larger the stride is, the fewer the overlapping boxes need to be calculated, and vice versa The size of the overlapping boxes is fixed to 48×48×48, so the maximum value of stride is 48. However, the stride should not be too large, otherwise some inconsistencies among sliding boxes will be introduced to the processed map. In most cases, the default value (12) is recommended. For larger density maps, a stride value of 24 is a decent choice.
2. By default, EMInfo will run on GPU(s). Users can adjust the batch size according to the available VRAM of their GPU by option -b. Empirically, an NVIDIA A100 with 40 GB VRAM can afford a batch size of about 96. Users can also run EMInfo on the cpu using option `--use_cpu`. But this may take extremely long time for large density maps.



## 📝 Citation

If you find our work useful, please cite our related paper:
```
@article{EMInfo2025,
    title = {Deciphering Protein Secondary Structures and Nucleic Acids in Cryo-EM Maps Using Deep Learning},
    author = {Cao H, He J, Li T, Huang SY},
    journal = {J Chem Inf Model},
    year = {2025},
    volume = {65},
    number = {3},
    pages = {1641-1652},
    doi = {10.1021/acs.jcim.4c01971}
}
```