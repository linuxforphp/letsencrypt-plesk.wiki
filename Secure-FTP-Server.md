## ProFTPd

Open the config file `/etc/proftpd.conf` and edit these lines:
```
TLSRSACertificateFile /usr/local/psa/admin/conf/httpsd.pem
TLSRSACertificateKeyFile /usr/local/psa/admin/conf/httpsd.pem
```
To look like this:
```
TLSRSACertificateFile /usr/local/psa/var/modules/letsencrypt/etc/live/example.org/fullchain.pem
TLSRSACertificateKeyFile /usr/local/psa/var/modules/letsencrypt/etc/live/example.org/privkey.pem
```

Where `example.org` should be replaced with your domain name.

Restart the service: `/etc/init.d/xinetd restart`