min 22:17 

ahora para efectos del ejercicio agregamos un new commit to betty's master branch

nos vamos al LOCAL development de betty 

**(betty) git status**

output 

on branch master

your branch is up -to-date with ORIGIN/MASTER

untracked files 

****    S2****

fin output

entonces agregamos el S2 y hacemos el commit

`****netauto(betty) git add S2**`**

**netauto(betty) git commit --m "added S2  "**

y con el comando graph

**netauto(betty) graph**

output 

38c4f6b   (HEAD->master) added S2

a4472a1 (  ORIGIN/MASTER, ORIGIN/HEAD) new managment ip

fe224fd create S1

f8ac0bc initial commit

fin output


aqui vemos que betty's  LOCAL master branch has moved up.

vemos que la branch master en LOCAL environment de betty esta 1 commit adelante. arriba.

entonces podemos hacer un push hacia el repo de betty en github. desde LOCAL al Github (remote)

min 23:31  

**netauto(betty) git push origin master**

y 

verificamos con graph

**netauto(betty) graph**

output

38c4f6b   (HEAD->master, ORIGIN/MASTER, ORIGIN/HEAD) added S2

a4472a1 new managment ip

fe224fd create S1

f8ac0bc initial commit

fin output

vemos que el hash es el mismo de la pagina anterior 38c4f6b y en ese estan alineados

**HEAD->master, ORIGIN/MASTER, ORIGIN/HEAD**

lo que indica que  el LOCAL ya esta sync con el remote (el de betty)













