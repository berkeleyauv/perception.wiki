# Installing Dependencies
Please follow the instructions in the [README](https://github.com/berkeleyauv/perception) to install dependencies. For those who are new to conda environments, conda environments are like Python ```virtualenv```s in that they help isolate projects in terms of dependencies. This will be very useful, as one may have projects involving multiple versions of OpenCV, numpy, etc. Make sure that when you use a conda environment, you are always in that environment when running your project (otherwise errors or other behaviors may occur). 

According to the tutorial, always use ```conda activate urobotics``` before running any code for this project. If installing any other dependencies, make sure to also be in the environment of choice. 

# Using Vis 
In order to use Vis, please look at the [README](https://github.com/berkeleyauv/perception) and the [Wiki](https://github.com/berkeleyauv/perception/wiki/How-to-use-the-debugging-GUI) to see what the arguments are and how to start up Vis. 

## Checkpoint #0:
Be able to run Vis with webcam or other video from the test dataset on the README with an algorithm listed in this [file](https://github.com/berkeleyauv/perception/blob/master/perception/__init__.py).

[Next Page](https://github.com/berkeleyauv/perception/wiki/Task-1:-Detecting-A-Brightly-Colored-Object)