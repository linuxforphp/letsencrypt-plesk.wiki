## Dovecot
Create a new config file `/etc/dovecot/conf.d/10-ssl.conf` with the following content:
```
ssl = yes
ssl_cert = </usr/local/psa/var/modules/letsencrypt/etc/live/ekazakov.ru/fullchain.pem
ssl_key = </usr/local/psa/var/modules/letsencrypt/etc/live/ekazakov.ru/privkey.pem
```
Where `ekazakov.ru` should be replaced with your domain name

Restart the service: `service dovecot restart`

## Postfix
Open the config file `/etc/postfix/main.cf` and append these lines:
```
smtpd_tls_cert_file = /usr/local/psa/var/modules/letsencrypt/etc/live/ekazakov.ru/fullchain.pem
smtpd_tls_key_file = /usr/local/psa/var/modules/letsencrypt/etc/live/ekazakov.ru/privkey.pem
```

Make sure to comment out the original lines.
```
# smtpd_tls_cert_file = /etc/postfix/postfix_default.pem
# smtpd_tls_key_file = $smtpd_tls_cert_file
smtpd_tls_cert_file = /usr/local/psa/var/modules/letsencrypt/etc/live/ekazakov.ru/fullchain.pem
smtpd_tls_key_file = /usr/local/psa/var/modules/letsencrypt/etc/live/ekazakov.ru/privkey.pem
```

Where `ekazakov.ru` should be replaced with your domain name

Restart the service: `service postfix restart`
