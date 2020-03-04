la opcion que tiene BOB es hacer un FORK 

FORK es una copia del un repo , y que permaneceria en github, en remoto.

asi podria hacer los cambios deseados a este nuevo repo .

como hacer el FORK?

BOB se logea en github  como bob-remote, que es como se llama la cuenta de BOB, y busca   netauto en github. ya 

con este 

logeo ,  pulsa el boton verde FORK y el boton 

hace la tarea de realizar la copia del repo de netauto de betty  y llevar esta copia a la cuenta de BOB-remote

que pasa luego del FORK?

cuando BOB hace el FORK , esta es una copia del repo, se queda en github es decir, en servidor remoto.

debe traer o descargar a su local esta copia

para eso usa git clone.

en el terminal de su laptop, BOB hace 

(bob) git clone git@github.com:betty.....

min 19:40

BOB hace git remotes para ver sus repo remotos.

git remotes -v

ahora viene lo bueno y nuevo ,

para BOB poder hacer cambios en el repo de betty y obtener sus commits 

BOB agrega el repo de betty

git remote add upstream git@github.com:betty-remote/netauto.git

BOB vuelve a hacer el comando _git remote_ para ver los nuevos repos .
y aparecen 2 nuevos repos asi :

(bob) git remote -v 

output

origin git@github.com:bob-remote/netauto.git (fetch)

origin git@github.com:bob-remote/netauto.git (push)

upstream git@github.com:betty-remote/netauto.git(fetch)

upstream git@github.com:betty-remote/netauto.git(push)


fin output

los 2 repos son : origin y upstream 

y cada uno tiene para fetch y push.

el ORIGIN es el que clonó del FORK.

el UPSTREAM es el betty.

[mi apunte: si uno se pregunta :para que 2 repos , si betty solo tiene un repo?

voy aqui a dar una explicacion que depronto es adelantada ya que faltan elementos para entender, pero quiero 

dejarla aqui para que a mi mismo no se me pase..BOB quiere acceder al repo de betty..pero no puede...la manera 

que Git propone es 

1. hacer una copia del repo , esto es el FORK,

2.  este FORK llevarlo al LOCAL , para esto usó git clone,

3. en esta copia , es donde BOB va a hacer los cambios que despues subira al FORK, remote server,github.

4. pero , ademas  BOB necesita conocer que commits se han hecho en el remoto de betty, este es el UPSTREAM ,

   entonces, debe agregar este repo , para  eso el comando ****git remote add upstream git@github.com:betty-**

   **remote/netauto.git **** y  desde alli hacer **git fetch**.

5. luego de que tiene el output de ese fetch lo agrega a su LOCAL environment. para asi tener los commits de 

      betty **_mas_** los cambios que BOB ha hecho.

6. ya con esto listo, procede a hacer un Pull Request (PR) desde el FORK, el github. esa es la manera que Git 

    propone para que BOB pueda hacer cambios en el repositorio de betty.

    fin de mi apunte ]

  