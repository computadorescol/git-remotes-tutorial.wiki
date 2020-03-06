now, let's upload our work to BOB's FORK in github usando git push.

**netauto(bob) git push origin master edit-S2**

aqui, estamos subiendo la NEW  branch llamada  "edit-S2"  al FORK  de BOB.

we are pushing the new branch named edit-s2 up to origin.

revisamos con el alias graph

**netauto(bob)  graph**

output

9706c62 ( HEAD -> editS2 , origin/edit-S2) update S2

38c4f6b ( upstream/master, origin/master, origin/HEAD, master ) add S2

a4472a1 ( origin/master, origin/head) new managment ip

fe224fd create S1

f8ac0bc initial commit
 
fin output

the graph alias shows that now we have a remote TRACKING-BRANCH named ORIGIN/edit-S2.

[mi apunte: trato de explicar un poco : el hash 9706c62 muestra que el HEAD esta apuntando a la nueva branch

edit-S2 , es decir, ahi está iniciado el proceso en la nueva branch, como quien dice : mire estoy en la nueva 

branch edit-S2 , y ahi mismo muestra la nueva remote-tracking branch origin/edit-s2.

ORIGIN indica que es un repo remoto ( en este caso en github) , y edit-s2 es el nombre de la branch.

como es una nueva branch , es alli donde se va a conectar desde el LOCAL, o mejor, el LOCAL se va sincronizar con 

este ORIGIN/edit-S2....fin mi apunte]

it is at the same commit 9706c62 as our local edit-S2 branch.

en este punto estamos en github ya que BOB hizo el push al FORK y ahora desde este FORK puede 

solicitar el PULL REQUEST (PR).

min 30:50

Luego de enviar el PULL REQUEST , Betty receives a notification y ella puede :

-comentar

- preguntar a otros

- aceptar el PR

-negar el PR

.cerrar el PR.

fin del tutorial








