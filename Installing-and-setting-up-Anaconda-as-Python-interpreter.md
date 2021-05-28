If you don't have any Python interpreter installed, Anaconda is the interpreter I use, but I think you can use any.

# Download
https://www.anaconda.com/products/individual

# Setting up
## Creating the project environment
Once the Anaconda suite is installed, you will need an environment to avoid any conflicts between package versions.

1. Open a terminal window or the Anaconda Command Prompt in Windows.
2. Type ``conda config --prepend channels conda-forge`` and press enter, when it asks if you want to proceed, type ``y`` and press enter. This adds the conda-forge channel for downloading packages.
3. Type ``conda create -n osm2terrn`` and press enter. This creates a new environment for this project. 
4. Type ``conda install -n osm2terrn -c conda-forge osmnx`` and press enter, when asked if you want to proceed, type ``y`` and press enter. This will install the osmnx package into the project environment.
5. If you need any other package to use with Anaconda Navigator (Spyder, Jupyter), use the same command as point 4. changing "osmnx" to the package you want to install. 
``conda install -n osm2terrn -c conda-forge spyder``
``conda install -n osm2terrn -c conda-forge jupyter-notebook``
``conda install -n osm2terrn -c conda-forge <pkg>``. 
Make sure the package name matches the [conda-forge package repo](https://anaconda.org/conda-forge/repo). If you do not find the package you want in the conda-forge repo, use the pip commands.
6. Type ``conda update --all`` and press enter, when prompted to proceed, type ``and`` and press enter. This will update all packages to the latest version without creating any conflicts.

Now, you are ready to contribute to the project.