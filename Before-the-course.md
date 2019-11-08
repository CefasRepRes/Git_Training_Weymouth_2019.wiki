
To ensure that all runs smoothly on the day, please read and follow this advice on how to prepare for the course and install the necessary software.

## I - Create a GitHub Account

If you don't yet have one, create a [free account](https://github.com/pricing) on GitHub. This will allow you to create private or public repositories of your own code.


## II - Install git software

You will need to bring a laptop to the Git training course. Please make sure to **install the [git software](https://git-scm.com/download/) on your laptop** before the course. You shouldn't need administrator rights.

### IMPORTANT: 
In the Windows instalation wizard accept all the default settings **except for the default text editor**. If you are not familiar with any of the editors **choose Notepad++**. 


## III - Test the instalation

1. Start the command line. In Windows this is done by starting "git Bash or "git CMD" from the start menu. In macOS and linux just start the terminal.

2. Issue the command `git --version`. If git is working correctly you should see something like this
`git version x.y.z`
where x.y.z. is the version you installed.

3. Provide git with your GitHub username and password (copy+paste, replacing with your own details): 
```
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com 
```

4. Test that the your editor of choice is correctly setup correctly. The following command should point towards your chosen editor program e.g. `C:/Program Files/Notepad++/notepad++.exe`
```
git config core.editor
```

The default program is usually [vi](https://en.wikipedia.org/wiki/Vi) - if you haven't used this before, we recommend changing to something more "user friendly". 

To change the associated editor for several operting systems please see the [following instructions](https://help.github.com/en/articles/associating-text-editors-with-git).

Finally, to test everything is working, run the following test on the command line (copy+paste).
```
mkdir deleteme
cd  deleteme
git init
touch temp
git add temp
git commit
```

Note: if you haven't completed step 3 above, the commit step might fail or ask for your user details. 

This should bring up your editor.

## IV - WiFi access

If you don't have access to the 'Cefas' WiFi network then an alternative is to connect to 'Cefas_Guest'.

## V - Bring code/projects you want to track

In the last session of the day we will be challenging the students to organise some of their existing code into a repository and to put it online on a GitHub repository. Think ahead of what will be your first repository!


## Optional software: GitHub Desktop

The course will focus on using git commands from the command line. However, if you think that you might prefer to use a GUI after the course, there are a couple of options to consider. 

[GitHub Desktop](https://desktop.github.com/) is a graphical user interface (GUI) specifically designed to interface with repositories hosted on GitHub.com (macOS and Windows versions only). We will provide some introductory notes on how to use  this for your workflow. 

If you are an RStudio user it is also possible to do basic git operations from the IDE. See these instructions on [how to integrate git with RStudio](https://support.rstudio.com/hc/en-us/articles/200532077-Version-Control-with-Git-and-SVN).
