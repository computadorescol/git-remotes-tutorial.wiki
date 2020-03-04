ahora pregunta : que pasa cuando hay updates en el upstream de betty ? como hace BOB para mantener al dia su LOCAL 

REPO Y el FORK ?

min 21:26   sync with UPSTREAM

vamos a explicar como hacer el update del UPSTREAM .

al hacer el comando graph 

vemos 3 commits asi .

(bob) graph 

output:

a4472a1 (HEAD->master , ORIGIN/MASTER, ORIGIN/HEAD) new managment ip

fe224fd  create S1

f8ac0bc initial commit


fin output

our LOCAL system and our origin are at the same commit. 

hasta aqui no tenemos REMOTE-TRACKING branch para la new remote named upstream .ver pag. 1715

para eso hacemos el comando 

(bob) git fetch upstream 

output .

from github.com:betty-remote/netauto

* [new branch] master -> upstream / master

fin output

verificamos como quedó y corremos el comando graph

(bob) graph 

output

a4472a1 (HEAD->master , UPSTREAM/MASTER , ORIGIN/MASTER, ORIGIN/HEAD) new managment ip

fe224fd  create S1

f8ac0bc initial commit

fin output

aqui ya aparece la **_new tracking branch_**  llamada upstream /master

upstream /master refleja el state of betty's MASTER branch in github.

ORIGIN/MASTER  refleja el state of MASTER branch in BOB's FORK.

the job of this remote-tracking branch is tell us what MASTER branch looks like


   






