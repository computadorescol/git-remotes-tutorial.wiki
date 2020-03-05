let's sync them now.

Para poner al dia, es decir, actualizar , update los repos de BOB 

se hace un git merge 

estando en LOCAL se trae la upstream branch remota, 

con esto se lleva el commit 38c4fcb que está en en el repo upstream en github

al LOCAL master de BOB

min 24:27

**netauto(bob) git merge upstream/master**

output

updating a4472a1...38c4f6b

fast-forward  

s2  ¬ 10 ++++++

1 file changed, 10 insertions

create mode 100644

fin output





y luego verificamos con graph

netauto(bob) graph

output

38c4f6b (HEAD->master , upstream/master ) S2

a4472a1 (, origin/master, origin/head) new managment ip

fe224fd create S1

f8ac0bc initial commit

fin output

ahora el LOCAL master is at the new commit where upstream/master is.

se observa que estan en la misma linea.

the only thing lagging (rezagado) behind  is BOB's FORK represented by origin/master.

que lo vemos en la linea de abajo.

para update o actulaizar el FORK hacemos un git push desde LOCAL al FORK.

**netauto(BOB) git push origin/master**

output 

counting objects, 3, done.

compressing objects, 3/3, done.

writing objects 3/3 , 370 kib, done.

to github.com:bob-remote/netauto.git

fin output

en este output vemos que el destino del push es  el remote FORK , bob-remote/netauto.git

ahora, hacemos un graph 

**netauto(bob) GRAPH**

output

38c4f6b (HEAD->master , upstream/master, origin/master, origin/head ) S2

a4472a1     new managment ip

fe224fd     create S1

f8ac0bc      initial commit

fin output

todo esto en una sola linea.

aqui observamos que los 3 repos estan **sync** , que son : 

     upstream/master   ,  el remoto de betty

     origin/master     , que es el FORK

     origin /HEAD      , que es el.... (explicar esto)

el HEAD->master nos indica que el apuntador, el cursor, esta en la branch MASTER del LOCAL.
















