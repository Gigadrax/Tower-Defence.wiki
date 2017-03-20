## How to use Git or more like how we're going to be using git because it's easier but in a professional environment we probably shouldn't use git this way:

First you need to have Git installed maybe you also need a Github account I'm not sure.

### Thing 1. get the repository. 

A repository is kinda' like a suppository if a repository was medicine you put up your butt.

Open a command window or the git bash in the directory you want the files to be in and write in the following command:

```git clone https://github.com/Gigadrax/Tower-Defence.git```

### Thing 2. push the files onto Github

Keep in mind you need to be in the ```Tower-Defence``` directory to use most Git commands, which isn't the same directory as where you cloned it, it'll be one down. Anyways, say you've made some changes that you want to upload onto Github. This is kinda of a multi parter. First you need to add the files you may have added into the project to the stuff you're going to commit to your local repository:

```git add .```

That should add all the files in the project. you can replace ```.``` with a filename to add them one at a time. If you've deleted any files that we don't need anymore use:

```git rm <filename>```

Then you'll want to commit the changes to your local copy of the repository

```git commit -m '<write a message about your commit or don't, I don't care>'```

If you use just ```git commit``` it'll open int in vi(I think?) and you'll have write your message there outside of the ```#``` symbols and then to quit hit ```esc``` and then type ```:wq``` and hit ```return``` which is a pain in the ass. Keep in mind the message can't be empty.

And once you've committed it to your local repository you'll have to push it onto Github. Since you copied the repository off of Github originally it should know where you want to push it to, so just:

```git push origin```

This is pushing straight onto the master copy and is generally regarded as bad practice because of collisions and stuff, but we're 3 people so we can probably handle it. If we're working on it all at the same time we may want to edit a branch and then merge it later instead.


### Thing 3. pull

Now say someone else has pushed some new stuff onto the project and you want to work with it. You're going to want to use the command:

```git pull origin```

Simple as that, but if there's a collision on your end it will replace it on your end. Again, branches and merging. But also backups.

