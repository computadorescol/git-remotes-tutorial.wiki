min 12:20  

asi Git incorrectly believes that ORIGIN/MASTER is on the first commit still.

para hallar el estado **real**  y estar actualizados usamos  el comando GIT FETCH 

**netauto(betty)$ git fetch origin**

el comando fetch encuentra un nuevo commit y lo descarga asi :
  

output:

>remote counting objects,3. done.

>remote compressing

>remote total 3.

>unpacking objects

>from github.com:betty-remote/netauto

>f8ac0bc...fe224fd  master -> origin/master

   fin del output


ahora, miramos como esta el repo 

**` **netauto(betty)$ git status**`**

output :

>on branch master(en local)

>your branch in behind 'ORIGIN/MASTER' by 1 commit and can be fast-forwarded.

>nothing to commit.

fin del output

aqui ya vemos que la branch de betty esta 1 commit detrás del ORIGIN/MASTER


que es lo que realmente es.

  