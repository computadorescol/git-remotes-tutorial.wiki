

(estas lineas son de otra wiki..luego las copio para no borrarlas..continue leyendo ..abajo los conceptos .La guia  del usuario es un area importante de la aplicacion ya que muchas personas que van a 
interactuar se van a beneficiar de estos conceptos. es el  punto donde se ingresa a lo que el site
 puede  hacer, inicialmente para los site manager que son los que van a configurar el site a su medida.)

          ##  conceptos basicos de Git ..

leidos de ..https://git-scm.com/docs/git-commit

**git-add**        Add file contents to the index

This command updates the index using the current content found in the working tree, to prepare the

content staged for the next commit. It typically adds the current content of existing paths as a    

whole  This command **can be performed multiple times before a commit**. It only adds the content of 

the     specified file(s) at the time the add command is run.



This command updates the index using the current content found in the working tree, to prepare the 

content staged for the next commit. It typically adds the current content of existing paths as a whole, 

but with some options it can also be used to add content with only part of the changes made to the 

working tree files applied, or remove paths that do not exist in the working tree anymore.

The "index" holds a snapshot of the content of the working tree, and it is this snapshot that is taken 

as the contents of the next commit. Thus after making any changes to the working tree, and before 

running the commit command, you must use the add command to add any new or modified files to the index.



`git-commit -m " escribir mensaje "`          ...>   Record changes to the repository



  

   ....[git remotes](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)(https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)

**Pushing to Your Remotes**

When you have your project at a point that you want to share, you have to push it upstream. The command 

for this is simple: git push <remote> <branch>. If you want to push your master branch to your origin 

server (again, cloning generally sets up both of those names for you automatically), then you can run 

this to push any commits you’ve done back up to the server:

            $ git push origin master

This command **works only** if you cloned from a server to which you have write access and if nobody 

has pushed in the meantime. If you and someone else clone at the same time and they push upstream and 

then you push upstream, your push will rightly be rejected. You’ll have to fetch their work first and 

incorporate it into yours before you’ll be allowed to push.


**Showing Your Remotes**

     $ git remote -v

**Adding Remote Repositories**

   $ git remote add pb https://github.com/paulboone/ticgit

**Fetching and Pulling from Your Remotes**

    $ git fetch <remote>

 

The command goes out to that remote project and pulls down all the **data** from that remote project 

that you don’t have yet. After you do this, you should have references to all the branches from that 

remote,

 which you can merge in or inspect at any time.

If you clone a repository, the command automatically adds that remote repository under the name 

“origin”. So, git fetch origin fetches any new work that has been pushed to that server since you 

cloned (or last fetched from) it. It’s important to note that the git fetch command only downloads the

 data to your local repository — it doesn’t automatically merge it with any of your work or modify what


 you’re currently working on. You have to merge it manually into your work when you’re ready.



If your current branch is _set up to track_ a remote branch (see the next section and Git Branching for 

more information), you can use the **git pull** command to automatically fetch and then merge that 

remote branch into your current branch. This may be an easier or more comfortable workflow for you; and 

by 

default, the git clone command automatically sets up your local master branch to track the remote 

master branch (or whatever the default branch is called) on the server you cloned from. Running git 

pull generally fetches data from the server you originally cloned from and automatically tries to merge 

it into the code you’re currently working on.

**Renaming and Removing Remotes**

You can run git remote rename to change a remote’s shortname. For instance, if you want to rename pb to paul, you can do so with git remote rename:

`  $ git remote rename pb paul`

  `$ git remote`

  `origin`

  `paul`

**git pull**

Incorporates changes from a remote repository _into_ the current branch. In its default mode, git pull 

is    shorthand for **git fetch** followed by **git merge** FETCH_HEAD.

   bien explicado  en [leer remotes branch](https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches)
