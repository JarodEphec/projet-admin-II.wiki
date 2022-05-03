# Créer la base de donnée MariaDB #

## 1. Créer le container mariaDB et s'y connecter ##

Maintenant on créer le container mariaDB nommé dbWoodyToys 

`docker run --detach --name dbWoodyToys --env MARIADB_USER=test-user --env MARIADB_PASSWORD=woody --env MARIADB_ROOT_PASSWORD=woody  mariadb:latest`

Pour se connecter à la DB via mySQL/mariaDB rentrer la commande:

`docker exec -it dbWoodyToys mysql -u root -p`

## 2. Configurer la base de données ##

Créer la database nommé woodyToys:
``` MySQL
CREATE DATABASE woodyToys;
```

Créer maintenant un utilisateur et donné lui les droits:
``` MySQL
CREATE USER 'admin'@'127.0.0.1' IDENTIFIED BY 'validerSVP';
GRANT SELECT ON woodyToys.* TO 'admin'@'127.0.0.1';
--recharge la db
FLUSH PRIVILEGES;
```

Accéder maintenant dans la db grâce à `USE woodyToys;´ et créer 3 tables:

### La table "domains" ###

Qui permet de gérer les différents dommaines qui recevront des mails

``` MySQL
CREATE TABLE `domains` (
  `id` int(11) NOT NULL auto_increment,
  `domain_name` varchar(50) NOT NULL,
  PRIMARY KEY (`id`)
);
```

### La table "users" ###

Qui de toutes évidences va stocker tous nos utilisateurs et leur adresse mails:
``` MySQL
CREATE TABLE `users` (
  `id` int(11) NOT NULL auto_increment,
  `domain_id` int(11) NOT NULL,
  `password` varchar(106) NOT NULL,
  `email` varchar(100) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `email` (`email`),
  FOREIGN KEY (domain_id) REFERENCES domains(id) ON DELETE CASCADE
);
```
### La table "aliases" ###

Qui permettra de lié deux emails ensemble:
```MySQL
CREATE TABLE `aliases` (
  `id` int(11) NOT NULL auto_increment,
  `domain_id` int(11) NOT NULL,
  `source` varchar(100) NOT NULL,
  `destination` varchar(100) NOT NULL,
  PRIMARY KEY (`id`),
  FOREIGN KEY (domain_id) REFERENCES domains(id) ON DELETE CASCADE
);
```

## Insérer des données ##

Insérer les premières données dans votre db grâce à:
```MySQL
INSERT INTO domains (domain_name) 
VALUES ('m1-2.ephec-ti.be');

INSERT INTO users (domain_id, password , email) 
VALUES ('1', 'CenClair', 'user1@m1-2.ephec-ti.be');

INSERT INTO users (domain_id, password , email) 
VALUES ('1', 'pasHash', 'user2@m1-2.ephec-ti.be');

```

Vérifier que tous c'est bien passé avec:
```MySQL
SELECT * FROM domains;
```
et
```MySQL
SELECT * FROM users;
```

# Créer le service postfix #

## 1. Créer le container mail et installer postfix ## 

Pour commencer créer un simple containeur ubuntu nommé "mail" grâce à la commande:

`docker run -it -d --name mail -p 25:25 ubuntu`

Rendez-vous ensuite dans le container grâce à la commande:

`docker exec -it mail bash`

Mettez ensuite tous à jour avec:

`apt-get update`

Et installer postfix grâce à:

`apt install postfix postfix-mysql`

Pendant l'installation, il vous serra demandé d'accepter quelque chose donc entrer 'y'.
Ensuite sélectionnez le type de configuration "internet site" donc entrer '2'.
Enfin lorsqu'on vous demande "System mail name" entrer 'm1-2.ephec-ti.be'


## 2. Configurer postfix ##

Remplacer le fichier "main.cf" par:
```
# See /usr/share/postfix/main.cf.dist for a commented, more complete version

# Debian specific:  Specifying a file name will cause the first
# line of that file to be used as the name.  The Debian default
# is /etc/mailname.
#myorigin = /etc/mailname

smtpd_banner = $myhostname ESMTP $mail_name (Ubuntu)
biff = no

# appending .domain is the MUA's job.
append_dot_mydomain = no

# Uncomment the next line to generate "delayed mail" warnings
#delay_warning_time = 4h

readme_directory = no

# See http://www.postfix.org/COMPATIBILITY_README.html -- default to 2 on
# fresh installs.
compatibility_level = 2

# TLS parameters
smtpd_tls_cert_file=/etc/letsencrypt/live/m1-2.ephec-ti.be/fullchain.pem
smtpd_tls_key_file=/etc/letsencrypt/live/m1-2.ephec-ti.be/privkey.pem
smtpd_use_tls=yes
smtpd_tls_auth_only = yes
smtp_tls_security_level = may
smtpd_tls_security_level = may
smtpd_sasl_security_options = noanonymous, noplaintext
smtpd_sasl_tls_security_options = noanonymous

# Authentication
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes

# See /usr/share/doc/postfix/TLS_README.gz in the postfix-doc package for
# information on enabling SSL in the smtp client.

# Restrictions
smtpd_helo_restrictions =
        permit_mynetworks,
        permit_sasl_authenticated,
        reject_invalid_helo_hostname,
        reject_non_fqdn_helo_hostname
smtpd_recipient_restrictions =
        permit_mynetworks,
        permit_sasl_authenticated,
        reject_non_fqdn_recipient,
        reject_unknown_recipient_domain,
        reject_unlisted_recipient,
        reject_unauth_destination
smtpd_sender_restrictions =
        permit_mynetworks,
        permit_sasl_authenticated,
        reject_non_fqdn_sender,
        reject_unknown_sender_domain
smtpd_relay_restrictions =
        permit_mynetworks,
        permit_sasl_authenticated,
        defer_unauth_destination

# See /usr/share/doc/postfix/TLS_README.gz in the postfix-doc package for
# information on enabling SSL in the smtp client.

myhostname = m1-2.ephec-ti.be
alias_maps = hash:/etc/aliases
alias_database = hash:/etc/aliases
mydomain = m1-2.ephec-ti.be
myorigin = $mydomain
mydestination = localhost
relayhost =
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
mailbox_size_limit = 0
recipient_delimiter = +
inet_interfaces = all
inet_protocols = all

# Handing off local delivery to Dovecot's LMTP, and telling it where to store mail
virtual_transport = lmtp:unix:private/dovecot-lmtp

# Virtual domains, users, and aliases
virtual_mailbox_domains = mysql:/etc/postfix/mysql-virtual-mailbox-domains.cf
virtual_mailbox_maps = mysql:/etc/postfix/mysql-virtual-mailbox-maps.cf
virtual_alias_maps = mysql:/etc/postfix/mysql-virtual-alias-maps.cf,
        mysql:/etc/postfix/mysql-virtual-email2email.cf

# Even more Restrictions and MTA params
disable_vrfy_command = yes
strict_rfc821_envelopes = yes
#smtpd_etrn_restrictions = reject
#smtpd_reject_unlisted_sender = yes
#smtpd_reject_unlisted_recipient = yes
smtpd_delay_reject = yes
smtpd_helo_required = yes
smtp_always_send_ehlo = yes
#smtpd_hard_error_limit = 1
smtpd_timeout = 30s
smtp_helo_timeout = 15s
smtp_rcpt_timeout = 15s
smtpd_recipient_limit = 40
minimal_backoff_time = 180s
maximal_backoff_time = 3h

# Reply Rejection Codes
invalid_hostname_reject_code = 550
non_fqdn_reject_code = 550
unknown_address_reject_code = 550
unknown_client_reject_code = 550
unknown_hostname_reject_code = 550
unverified_recipient_reject_code = 550
unverified_sender_reject_code = 550
```

Créez maintenant les fichier permettant à postfix de se connecter à la db:
### mysql-virtual-mailbox-domains.cf ###
```
cuser = admin
password = validerSVP
hosts = 172.17.0.3
dbname = woodyToys
query = SELECT 1 FROM domains WHERE domain_name='%s'
```
### mysql-virtual-mailbox-maps.cf ###
```
user = admin
password = validerSVP
hosts = 172.17.0.3
dbname = woodyToys
query = SELECT 1 FROM users WHERE email='%s'
```
### mysql-virtual-alias-maps.cf ###
```
user = admin
password = validerSVP
hosts = 172.17.0.3
dbname = woodyToys
query = SELECT destination FROM aliases WHERE source='%s'
```
### mysql-virtual-email2email.cf ###
```
user = admin
password = validerSVP
hosts = 172.17.0.3
dbname = woodyToys
query = SELECT email FROM users WHERE email='%s'
```

Enfin modifier le fichier "master.cf" pour que le début de ce dernier ressemble à celà:
```
#
# Postfix master process configuration file.  For details on the format
# of the file, see the master(5) manual page (command: "man 5 master" or
# on-line: http://www.postfix.org/master.5.html).
#
# Do not forget to execute "postfix reload" after editing this file.
#
# ==========================================================================
# service type  private unpriv  chroot  wakeup  maxproc command + args
#               (yes)   (yes)   (yes)    (never) (100)
# ==========================================================================
smtp      inet  n       -       n       -       -       smtpd
#smtp      inet  n       -       -       -       1       postscreen
#smtpd     pass  -       -       -       -       -       smtpd
#dnsblog   unix  -       -       -       -       0       dnsblog
#tlsproxy  unix  -       -       -       -       0       tlsproxy
submission inet n       -       y      -       -       smtpd
  -o syslog_name=postfix/submission
  -o smtpd_tls_security_level=encrypt
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_sasl_type=dovecot
  -o smtpd_sasl_path=private/auth
  -o smtpd_reject_unlisted_recipient=no
  -o smtpd_client_restrictions=permit_sasl_authenticated,reject
  -o milter_macro_daemon_name=ORIGINATING
smtps     inet  n       -       -       -       -       smtpd
  -o syslog_name=postfix/smtps
  -o smtpd_tls_wrappermode=yes
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_sasl_type=dovecot
  -o smtpd_sasl_path=private/auth
  -o smtpd_client_restrictions=permit_sasl_authenticated,reject
  -o milter_macro_daemon_name=ORIGINATING
  ...
```
# Créer le service dovecot #

## 1. Installer dovecot ## 

Aller dans le container mail grâce à:

`docker exec -it mail bash`

Installer maintenant docker grâce à:

`apt install dovecot-core dovecot-imapd dovecot-pop3d dovecot-lmtpd dovecot-mysql`

## 2. configurer dovecot ##

Dans le fichoer "dovecot.conf" après
```
# Enable installed protocols
!include_try /usr/share/dovecot/protocols.d/*.protocol
```
rajoutez:
```
protocols = imap pop3 lmtp
postmaster_address = postmaster at example.com
```
Dans `/etc/dovecot/conf.d/10-mail.conf` trouver la variable "mail_location" et remplacez la ligne par:
```
mail_location = maildir:/var/mail/vhosts/%d/%n/
```