![CryoEM SciLifelab](https://github.com/delarosatrevin/scipion-session/wiki/images/scilifelab-cryoem.png)

As part of the computational infrastructure of the SciLifeLab Cryo-EM Facility, we have implemented a simple tracking system to have kind of electronic notebook of each microscope session. It is very **IMPORTANT** that all users go through the provided Session-Wizard, independently if one plans to use Scipion for streaming processing or not. This wizard will do for you: 
1. Create the required folders to store acquired images
2. Create the text file required by Stefan (maybe removed in the future)
3. Setup the Scipion project if using the streaming processing.

## 1. Launch the wizard from the command line

includegraphics[scale=1]{images/session-titan.png}

This step should be done even before saving the images from EPU. The above example is for the Titan, there is an equivalent \textbf{session-talos}.

## 2. Setup the parameters in the Session-Wizard GUI

\includegraphics[scale=0.75]{images/wizard1.png}


The first tab should already grab the information of the user that is assigned to that day (the information is take from the Booking System). In case that it is not correct, you can change to another user. The Facility operators could also select the correspoding CEM000XX project. In the second tab (see figure below) you can choose if you want to use Scipion streaming processing or not. If yes, you can quickly select some protocols to be used.

\includegraphics[scale=0.75]{images/wizard2.png}


## 3. Execute Scipion streaming pipeline

If you have selected to use Scipion for streaming pre-processing, then you should get a newly created Scipion project. You can then go through each protocol, provide input parameters for each protocol and execute them. If everything went fine, you should have now running protocols (yellow boxes) as shown below:
