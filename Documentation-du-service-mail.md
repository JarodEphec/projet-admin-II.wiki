# Arborescence des différents services #
## Postfix ##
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