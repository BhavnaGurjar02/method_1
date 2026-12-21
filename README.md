## Git And Github setup:

# Git--> offline work(work with Local System) --> ex. pdf into Mobile

# Github --> online work(work with Cloud) --> ex. pdf into Google drive

1. Git Setup:(one time setup)
--> download git
--> open git bash and run below command
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

2. upload project on github:
--> create a repo on github (readme.md --> off)

--> copy the command

git add origin <link> (link local project to gihub repo)

--> open terminal and run the below code

git init (add git folder into project folder)
git add origin <link> (paste copy command)
git add .(add all files and folder to github)
git commit -m "msg" (give a msg with uploaded files and folders)
git push origin <branch name> (push code to github)

 