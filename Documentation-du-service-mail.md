# Arborescence des différents services #
## Postfix ##
est responsable de l'envoies des mails grâce à SMTP.
```
|-- dynamicmaps.cf
|-- dynamicmaps.cf.d
|-- main.cf
|-- main.cf.orig
|-- main.cf.proto
|-- makedefs.out -> /usr/share/postfix/makedefs.out
|-- master.cf
|-- master.cf.proto
|-- mysql-virtual-alias-maps.cf
|-- mysql-virtual-email2email.cf
|-- mysql-virtual-mailbox-domains.cf
|-- mysql-virtual-mailbox-maps.cf
|-- post-install
|-- postfix-files
|-- postfix-files.d
|   `-- mysql.files
|-- postfix-script
`-- sasl
```
## Dovecot ##
est responsable de la réception des mails grâce à Imap et Pop3.
```
|-- conf.d
|   |-- 10-auth.conf
|   |-- 10-director.conf
|   |-- 10-logging.conf
|   |-- 10-mail.conf
|   |-- 10-master.conf
|   |-- 10-ssl.conf
|   |-- 10-tcpwrapper.conf
|   |-- 15-lda.conf
|   |-- 15-mailboxes.conf
|   |-- 20-imap.conf
|   |-- 20-lmtp.conf
|   |-- 20-pop3.conf
|   |-- 90-acl.conf
|   |-- 90-plugin.conf
|   |-- 90-quota.conf
|   |-- auth-checkpassword.conf.ext
|   |-- auth-deny.conf.ext
|   |-- auth-dict.conf.ext
|   |-- auth-master.conf.ext
|   |-- auth-passwdfile.conf.ext
|   |-- auth-sql.conf.ext
|   |-- auth-static.conf.ext
|   `-- auth-system.conf.ext
|-- dovecot-dict-auth.conf.ext
|-- dovecot-dict-sql.conf.ext
|-- dovecot-sql.conf.ext
|-- dovecot.conf
`-- private
    |-- dovecot.key -> /etc/ssl/private/ssl-cert-snakeoil.key
    `-- dovecot.pem -> /etc/ssl/certs/ssl-cert-snakeoil.pem
```
## MariaDB ##
Les tables utilisé par les services mail se trouve dans la DB nommé woodyToys et sont:
- "domains"
- "users"
- "aliases"

# Ajout de données dans la base de données #
Tout d'abord entrer `docker exec -it dbWoodyToys mysql -u root -p`
Ensuite entrer le mdp: woody
Enfin entrer la commande `USE woodyToys;` pour accéder à la DB woodyToys.
La suite dépend de se que vous voulez faire.

## Ajout d'un utilisateur ##
```MySQL
INSERT INTO users (domain_id, password , email) 
VALUES ('ID_DU_DOMAINE', 'MOT_DE_PASS', 'NOM_DE_L'UTILISATEUR@NOM_DU_DOMAIN');
```