## Getting started

All of the following installations will include all packages required to make your life easier when exploring data in Python. This includes things like Jupyter notebook extensions and many data science packages that are not explicitely called in the code in this repo. If you don't want all of that then take a look at setup/environment.yml to pick what packages you want to install. 

You should be able to run all of the code locally except for the code in the automl folder. To be able to properly run automl, models must be registered through Microsoft Azure and associated with whatever compute instance you have running through them. I looked into this briefly and didn't find a way to get the models to run on a non-Azure compute. If you find a way to run these models either from the model pickle files or from the jupyter notebooks please let me know as I would be very interested in being able to do this. 

If you're really new or just need a refresher on the tools being used here, here's some documentation on [using the terminal](https://help.ubuntu.com/community/UsingTheTerminal) (take a look at the part about Files & Directory Commands) and [cloning git repositories](https://help.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository).

Keep in mind that this installation is specifically for MacOS. Installation will be similar for Linux, and sorry to Windows users but I'm not sure what the best method for getting this code running would be. 

***


The first thing that you'll have to do is install the latest distribution of Anaconda, which can be found [here](https://www.anaconda.com/distribution/). Anaconda is an easy way to get started on data science in Python and allows for easier package management when all you want to do is focus on the data. Install the Anaconda version for Python 3.*; this repo uses Python 3.6 but newer distributions of Anaconda should be backwards compatible.

![Anaconda installer](https://tristangarry.github.io/sea-lice-forecasting/imgs/anaconda_download_image.png)


Check that the Anaconda installation went smoothly by running the following command in a terminal:

```
conda -V
```

You should get some output similar to:

```
conda 4.7.12
```

***


Next, you'll want a copy of this repository on your computer. Open up a terminal (sorry Windows folks this setup is for UNIX users) and navigate to the directory that you would like to copy this repo to. Copy the following command into terminal to clone (copy) the repo to your current directory:

```
git clone https://github.com/TristanGarry/sea-lice-forecasting.git && cd sea-lice-forecasting
```

***

Now you should have Anaconda installed and a directory named sea-lice-forecasting containing all my code. The last step is to install the packages necessary to run deep learning models in Python. From the sea-lice-forecasting directory, run the following command:

```
sh setup/env_setup.sh
```

It'll prompt you on whether you want to continue; if you do, type "y" or "Y". The script should now create a virtual environment that contains everything required to run deep learning models and perform data analysis in Python. If something went wrong here, check out [Anaconda's documentation](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html) on creating virtual environments from .yml files. 

***

You should now be ready to dive in, start up your virtual environment and open up a Jupyter notebook by running:

```
conda activate sealice-env
jupyter notebook
```

Navigate to evaluate_all_models.ipynb to explore the results, or go into one of the model directories to look at a specific model.


***

### Things to keep in mind

We're using a virtual environment to keep track of all of our packages here, this means that the environment must be activated in order to use the packages installed inside of it. The code above starts the virtual environment before starting up your Jupyter notebook, don't forget to do that when you want to use all the packages you just installed!

If you plan on diving into Jupyter notebooks I highly recommend configuring your notebooks using the third-party [Jupyter Notebook extensions](https://towardsdatascience.com/jupyter-notebook-extensions-517fa69d2231) (They are already installed in your virtual environment if everything above went smoothly). If you're new to Python for data science, [this](https://towardsdatascience.com/a-beginners-guide-to-python-for-data-science-60ef022b7b67) Medium article does a good job of describing some important beginner information.