min 7:26   

 betty clona el repo a su local environment.

            **(betty)$ git clone git@github.com:betty-remote/netauto.git**

            **(betty)$ cd netauto**

           ** netauto (betty)$ git config --local user.name "betty"**

           ** netauto (betty)$ git config --local user.email "betty@email.com"**

 aqui ya quedó configurado el local repo.

y como resultado  de esta operacion ya quedó listo el primer Git Remote. 

[mi apunte: porque? porque al hacer el       git clone se creo el origin/master y 

la palabra origin , indica o significa que hay un folder desde donde se origina el LOCAL Y

se le dá el nombre de ORIGIN, como está en un server lejano se le dice que es un remote.]

min 8:19 con git remote muestra los remotes que betty tiene hasta ahora

   ** netauto (betty)$ git remote **

    output :

origin

betty tiene ahora un single remote llamado origin.

after git clone ORIGIN is the default name for our first remote.


      