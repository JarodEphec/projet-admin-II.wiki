# Besoins techniques

Il faut fournir une adresse E-mail pour chaque employer de l'entreprise avec le nom.prenom terminé par @woodytoys.be <br><br>
Il faut également crée 2 adresse générique dont contact@woodytoys.be, qui redirige vers le secrétariat ainsi que b2b@woodytoys.be, qui redirige vers les commerciaux.

Chaque emploie doit pouvoir:
* consulter leur courrier 
* envoyer des mails

Tout ça ce passe avec un client mail (lourd), mais ils doivent aussi pouvoir accéder à leur mail en déplacement ou à la maison.

# Identification et comparaison des solutions possibles

## SMTP
C'est un protocole de transfert de mail, qui est utiliser par plusieurs services dont:
* Postfix: Ce protocole est très rependu ce qui nous permet d'avoir accès a une documentions de qualité et abondante. Le protocole est axé sécurité et il réussi bien son job en étant l'un des meilleurs au niveau sécurité. Il est facile a configurer . Par contre il est difficile a customiser. 
* Exim
* SendMail