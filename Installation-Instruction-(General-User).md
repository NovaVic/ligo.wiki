The following installation instructions are for general users assuming they are pulling docker images from 
dockerhub instead of building any images from source code.
  
1) Install docker-compose. 
For windows user docker-compose comes with docker. So installing docker brings docker-compose on your system.
To do so use the instructions for Windows CE for docker from this page: 
https://www.docker.com/community-edition to download Docker. 

After the download follow instructions from here: 
https://store.docker.com/editions/community/docker-ce-desktop-windows
 
2) Make a directory like ligo_app by executing something like (depends on OS) the following:
md ligo_app

3) Go to the ligo_app directory:
cd  ligo_app

4) Under this directory add directories files/media/datasets and files/media/linking with read and write 
permissions by group and other (bit too flexible).

5) Put the files that you want to de-duplicate and link under files/media/datasets. 

6) Open a browser and put the following in address bar:
https://raw.githubusercontent.com/NovaVic/ligo/master/docker-compose.yml 

And press CTRL+S (on Windows) to save the file locally. 

You would see an option to save file - instead of saving as text files select all files and save.
Now you have the docker-compose file locally.
  

7) To spin up the containers (minimum four are needed to run do the following from command prompt.): 

 docker-compose up 

8) Once you see feedback like this on screen (there is no more changes on screen/ system seems to be halted).

 at that point go to #9.

9) Open a browser like Edge/Firefox/Chrome and in the address bar type localhost:8002 and then load the page.

10) Select "sign in" from top right hand side and use the automatically populated common user credential (baseuser/Pass12345678) to log into the system.

The system is ready for your use and now you can use it for Linking and Deduplication.
Use it to your heart's content.

11) Once you are done playing with the system and you want to stop the containers.
press control C twice on the command prompt.

Next time if you want to run the app *with the state you were in previously* just do step #3, #4, #5, 
#7, #8, #9, #10, #11. 

