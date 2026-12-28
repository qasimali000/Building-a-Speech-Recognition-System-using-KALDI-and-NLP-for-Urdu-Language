# Project Overview
This project focuses on building a speech recognition system using KALDI and NLP to detect specific words in telephonic call data.
The call recordings and reports it was tested on are not included, because they contain personal data. To run the pipeline, add your own audio under `Files/wav/`.

### Requirements:
A properly configured KALDI setup and Python 3 or above.

### Repository Structure
The repository follows a Flask Application structure.
The `Files` folder holds the trained intent models. Recordings and generated reports go there too, and Git ignores them.

#### Branch Structure
This repository has three branches, this **main** contains the Python Flask project config whereas branch **data** contains all the data used for Speech recognition model training in Kaldi which has its own branch named **kaldi**.

### Package Requirements
Use the **requirement.txt** file to install all necessary Python packages.
