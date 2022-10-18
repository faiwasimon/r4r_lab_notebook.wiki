* Go to https://de.cyverse.org/
* Click  
![image](https://user-images.githubusercontent.com/70337534/195723877-7dbdca8f-d2d9-4e72-b6d3-ca2ede66812c.png) 
to launch cloud shell
* Version Control with Git = https://swcarpentry.github.io/git-novice/
* 
![image](https://user-images.githubusercontent.com/70337534/195725208-17fd7748-0c04-4bec-b9af-00455921490c.png)
![image](https://user-images.githubusercontent.com/70337534/195725305-bc49caf2-23c9-4437-89c4-b07c06750776.png)
* scrolling in git -- carlos says "You can also do a:   “command -option | more” or  git —help | more
which git -- also helps with something
* the ls -a will show new .git folder --> this tracks changes
* ls only shows visible content 
* ls -a will also show folders with a dot. Dot folder is a hidden folder

https://swcarpentry.github.io/git-novice/02-setup/index.html
* what we did so far-- create git folder (to track changes) using these two credentials (which will be connected to github later on)
* btw I did username = wasimon, email = tosurata@gmail.com btw -- not sure if they have to be the same as github's


https://swcarpentry.github.io/git-novice/03-create/index.html
* nano mars.txt
* ^o to save 
* enter
* ^ x to enter

* git add mars.txt
* git status
* git commit -m "created mars.txt"
![image](https://user-images.githubusercontent.com/70337534/195727408-649bade6-d5ad-44f5-8ded-b569fcbcd1f8.png)
![image](https://user-images.githubusercontent.com/70337534/195727525-c1c55688-6f8a-48af-b0d9-24225132dbff.png)
--- tells you on this time, this person commit this file

https://nano-editor.org/dist/latest/nano.html
* cd .
* cd ..
* cd planets/

![image](https://user-images.githubusercontent.com/70337534/195728827-b707ea25-9222-4e6c-a253-edbfee0b7568.png)

![image](https://user-images.githubusercontent.com/70337534/195729117-90f049ba-6d62-4c6f-a10a-b3805312cb99.png)

go to your repositories on github
- add a new one, can see commit 
![image](https://user-images.githubusercontent.com/70337534/195730374-075ff8db-9732-46d8-bd73-32ce7dd8b9b9.png)

copy 
![image](https://user-images.githubusercontent.com/70337534/195730751-e7ce3c3b-2339-4cac-b8a5-8e6a058757a3.png)

![image](https://user-images.githubusercontent.com/70337534/195731197-df01ab86-2fae-4da8-aa31-7b5b784785d1.png)

move mars.txt from above (..) to here (.)

![image](https://user-images.githubusercontent.com/70337534/195731570-bf076ef5-a2a4-4476-ad6c-31995cf39562.png)
this is when we pushed mars.txt to github i think
ah yes
![image](https://user-images.githubusercontent.com/70337534/195731786-0264ec29-2cf9-4680-af73-e9dba9a7b7ea.png)

![image](https://user-images.githubusercontent.com/70337534/195731987-59e37b50-4233-449f-98bd-2378410ed571.png)

git status
git pull
git add
git commit
git push

tina: An explanation of the diff between Git and GitHub from someone in the AM session:  git is the software that does the version control on your computer; GitHub is a service that hosts central repository

**Question:** what if I edit mars.txt on github. how do i merge the two (git and github) versions?
also, do I just leave git??

**Template** for site from Gift+Greg 
* https://academicpages.github.io
* https://gregtchism.netlify.app/
* https://github.com/hugo-apero/

**goal for next week:** start with a template, launch a skeleton of a website, play with a few sections
