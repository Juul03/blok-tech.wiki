# Version Control
## When do I use branches?
For bigger code changes or troubleshooting, I use branches. This ensures that my current version remains intact and that I can continue working without losing my work. EXAMPLES:

## Commit messages
I commit often so I can keep track of the slightest bit of changes. This works to my advantage, because if I make a mistake that prevents the code from merging properly, I can easily roll it back to the previous version. In addition, I can see exactly when I have changed something and therefore keep an overview. In the commit message I describe the current edit, because this is always about 1 topic, this is a short sentence that consists of keywords and is appropriate for all file changes that have been made at that time.

ADD SCREENSHOT OF COMMITS

## When do I commit?
Whenever I finished a task. It could be working on my wiki, fixing a html file, fixing css, etcetera. Even when I am not finished with the task, but my work day is over, I commit my changes so I can keep track of my progress.

## How I commit my changes?
I have downloaded git bash on my laptop to push or pull my changes. I prefer to edit my wiki on github, because it is easier when I forget some specific tags in markdown. The toolbar really comes in hand there.
![toolbar-github](https://user-images.githubusercontent.com/118166691/236636584-7d31976f-c69b-4df6-9eb4-a888cb8cbb7a.png)

After editing my wiki on github, I pull my changes with the command line to my computer locally. Outside of my wiki, I use visual studio code to edit my code, create files, etc. For me this works quickly and clearly. In the command line I still find it difficult to get exactly where I want to quickly and then create the correct file type, hence the choice to do this in visual studio code. It also has a nice overview with all files.

I then push these changes back to github via the command line with the following code:
```bash
git add --all
```
```bash
git commit -m "added html form"
```
```bash
git push
```

## Using Github
I am using a personal SSH code to connect to my github. If you ask me now, I have no idea how I did it exactly, I followed the step by step plan from github. 

An classmate also taught me that you can push and pull changes out of visual studio code immediately. This didn't work with my reposetory in the beginning, so I had to do it with the command line Git Bash. This thought me the commands pretty quickly and now I am used to it. Still using the command line for my changes!

I have had some issues with merging in the beginning. I forgot to push my changes or pull them. This resulted in a situation whereby changes were made locally as well as on github in my wiki. I could compare the conflicts on github and choose which one I prefered. After that, I pushed and pulled my changes more regularly and checked if my work was up-to-date before editing it again to prefent these situations.




Write about how you version control your application.

* Do you use different branches for different features?
* How do you write your commit messages?
* When do you commit? 

Additionally you can explain how you use GitHub.

* Do you use the commandline and what commands do you typically use?
* Do you use a GUI or the version control build into your code editor?

Did you encouter any problems while setting up GitHub?

* Are you using SSH or personal access token?
* Did you have any merge conflicts or problems when merging?