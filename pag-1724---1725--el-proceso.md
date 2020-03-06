ya planteado el escenario vamos al LOCAL DE  BOB.

creamos la nueva branch 

**netauto(bob)  git checkout -b "edit-S2"**

y vemos todas las branch que tiene BOB 

**netauto(bob) git branch **

output

*edit-s2*
 master

fin output

vemos la nueva branch "edit-S2" y nota : este comando git branch no muestra las REMOTE-TRACKING branches.

para ver los LOCAL y REMOTE tracking branch usamos el comando git branch -a 

**netauto(bob) git branch -a **

output

*edit-S2
  master
remotes/origin/head -> origin/master
remotes/origin/master
remotes/upstream/master

si solo se quiere ver los remotes branch usamos el comando git branch -R

**netauto(bob) git branch -R **

output 

remotes/origin/head -> origin/master
remotes/origin/master
remotes/upstream/master

fin output

so far, we don't have a REMOTE-TRACKING branch for "edit-S2".

y no la tenemos porque "edit-S2" aun no está en github.

( ahora ya si lo tengo entendido)

min 28:05

ahora hacemos un cambio, una edicion, una modificacion a un file en la branch "edit-S2"

se hace el git add y luego git commit (no lo escribo porque ya sabemos )

y vamos al comando alias graph

**netauto(bob) graph**

output

9706c62  ( HEAD -> editS2 )  update S2

38c4f6b (  upstream/master, origin/master, origin/HEAD, master ) add S2

a4472a1 ( origin/master, origin/head) new managment ip

fe224fd create S1

f8ac0bc initial commit

fin output

with this output command graph , we see our NEW commit and our NEW branch pointing to that commit.


























