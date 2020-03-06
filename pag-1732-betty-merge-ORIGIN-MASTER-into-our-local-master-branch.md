min 13:29

para _**agregar**  los cambios en la LOCAL master branch de betty

**netauto(betty)$ git merge origin master**

con este comando estamos uniendo el commit referenciado by ORIGIN/MASTER into our local master branch

output:

updating F8ac0bc...fe224fd

fast- forward

S1 10 ++++

1 file changed , 10 insertions+

create mode 100644 S1


fin output

ahora hacemos una lista de los files

netauto(betty)$ ls

      output

    Readme.md    

    S1

     fin output

el comando ls muestra que ahora tenemos el file **S1** en el working tree.

veamos el comando graph 

**netauto(betty)$ graph**

output:

fe224fd (HEAD ->master, ORIGIN/MASTER, ORIGIN/HEAD)  create S1

F8ac0bc  initial commit

fin output

aqui vemos que our LOCAL master branch and MASTER branch at ORIGIN are at same place.

min 13:50 

mi apunte: hasta aqui hemos resuelto la pregunta ..que pasa? de la pag. 1729 , cuando hay un commiten ORIGIN  en 

github.
