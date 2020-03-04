para terminar esta parte con betty veamos como betty puede hacer cambios en su LOCAL environment y enviarlos a su REMOTE ORIGIN (github)

min 15:10

**netauto(betty) vi  S1**

**netauto(betty)git add S1**

**netauto(betty)git commit -a -m "new managment ip  "**

**netauto(betty) graph **

output 

a4472a1 (HEAD->master) new managment ip 

fe224fd (ORIGIN/MASTER, ORIGIN/HEAD) create S1

f8ac0bc initial commit

fin output

el comando graph nos muestra que en nuestra LOCAL branch , la MASTER está arriba de ORIGIN/MASTER por 1 commit.

la ORIGIN/MASTER es la tracking-branch .

usamos el comando git status para ver 

**netauto(betty) git status**

output

on branch master

your branch is ahead of ORIGIN/MASTER by 1 commit.

fin output