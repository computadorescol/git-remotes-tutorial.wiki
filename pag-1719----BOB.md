min 23:50 

ahora vamos al LOCAL environment de BOB y observemos que pasa allí

**netauto(bob) graph**

output 

a4472a1 (HEAD->master, upstream/master, origin/master, origin/head)  new managment ip

fe224fd create S1

f8ac0bc initial commit

fin output

aqui observamos que BOB no tiene el ultimo commit el 38c4f6b de betty.

para ver que tiene el repo de betty , o lo que es igual, para tener ese commit usa git fetch.

**netauto(bob) git fetch upstream** 

output

remote : counting object, 3.done.

remote : compressing ojects, done.

remote :total 3.

from github.com:betty-remote/netauto

a4472a1...-> upstream/master

fin output.

y hacemos graph

**netauto(bob) graph**

output 

38c4f6b  (upstream/master, ) S2

a4472a1 (HEAD->master,  origin/master, origin/head)  new managment ip

fe224fd create S1

f8ac0bc initial commit

fin output

min  24:12

vemos que la TRACKING-branch se ha movido hacia arriba. aparece en primer lugar.

y alli está el commit 38c4f6b .

entonces al comparar los repos , observamos que tanto el LOCAL DE BOB Y el FORK de BOB , remote , en github 

no tienen  el commit 38c4f6b , y por lo tanto estan_** out of sync **_from betty's github repo.

recordemos que all principio  de esta pagina hacemos un git fetch upstream , es decir, nos traemos los commits 

que hay en el repo de betty y ese output es el que comparamos con el local y el fork.


















