The following installation instructions are for general users assuming they are pulling docker images from dockerhub instead of building any images from source code.  

1) Make a directory like ligo_app by executing something like (depends on OS) the following:

md ligo_app

2) Go to the ligo_app directory

cd  ligo_app

3) Open a browser and put the following in address bar:
https://raw.githubusercontent.com/NovaVic/ligo/master/docker-compose.yml 

And press CTRL+s (on Windows) to save the file locally 

You would see an option to save file - instead of saving as text files select all files and save.

Now you have the docker-compose file locally.
  

4) To spin up the containers (minimum four needed to run do the following from command prompt 

 docker-compose up 

5) Once you see feedback like this on screen (there is no more changes on screen/ system seems to be halted).
 <FIXME: add the image>
 at that point go to #6.

6) Open a browser and in the address bar type localhost:8002 and then load the page.

7) Select "sign in" from top right hand side and use the automatically populated common user credential (baseuser/Pass12345678) to log into the system.

Please have a look at Ligo App user guide <Fixme: add wiki page> regarding how to use the app.

8) Once you are done playing with the system and you want to stop the containers
press control C twice on the command prompt.

Next time if you want to run the app *with the state you were in previously* just do step #1, #2, #4, #5, #6, #7, #8. 


Trouble shooting guide: <Fix me> 