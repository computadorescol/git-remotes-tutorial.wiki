min 10:59 

ahora creamos un file llamado S1 en el remote de betty en GitHub

ojo con esto, betty hace una modificacion, crea un nuevo file el S1

entonces , que pasa ahora?

en el LOCAL de betty , no sabe que hay un nuevo file . un nuevo commit.

vamos al LOCAL  de betty  a ver ..

> **netauto(betty)$ git status**> 

y aqui viene lo bueno..

output:

on branch master

your branch is up to date. with ORIGIN/MASTER

NOTHING TO COMMIT.

fin output

El output dice que betty esta al dia , updated, pero nosotros SABEMOS QUE NO ES ASI,

porque se creó el file S1.

Pero más aún, el comando GRAPH  también nos engaña , o esta equivocado.

**`netauto(betty)$ graph`**

output:

 `f8ac0bc (HEAD->master, origin/master, origin/HEAD ) initial commit`

es decir, nos dice que esta al dia , porque HEAD->master y  origin/master estan en la misma lineas,

en el mismo commit f8ac0bc .


