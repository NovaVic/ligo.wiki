The following installation instructions are for general users assuming they are pulling docker images from dockerhub instead of building any images from source code.  

1) Make a directory like ligo_app by executing something like (depends on OS) the following:

mkdir ligo_app

2) Go to the ligo_app directory

cd  ligo_app

3) git clone https://github.com/NovaVic/ligo.git

Once the pull is completed go to step 4

4) cd ligo

5) To spin up the containers (minimum four needed to run do the following from command prompt 

 docker-compose up 

6) Once you see feedback like this on screen
 
 <FIXME: add the image>
 at that point go to #7.

7) Open a browser and in the address bar type localhost:8002 and then load the page

8) Select "sign in" from top right hand side and use the automatically populated common user credential (baseuser/Pass12345678) to log into the system.

9) Once you are done playing with the system and you want to stop the containers
press control C twice on the command prompt.

Next time if you want to run the app *with the state you were in previously* just do step #2, #5, #6, #7, #8 


There will be more instructions on how to start from a clean state (by removing containers as well as docker images).
But that is not absolutely essential for basic installation.