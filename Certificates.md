# Certificates

## Certbot

This the easiest to get free certificates

`apt install certbot certbot-apache`

From the certbot package:
```
For instance, if you want to obtain a cert for ``example.com``,
``www.example.com``, and ``other.example.net``, using the Apache plugin to both
obtain and install the certs, you could do this::

  ./certbot --apache -d example.com -d www.example.com -d other.example.net

(The first time you run the command, it will make an account, and ask for an
email and agreement to the Let's Encrypt Subscriber Agreement
```

So to request a certificate for home.example.org we can issue:

`certbot --apache -d home.example.org`

If you get an error like:

`Client with the currently selected authenticator does not support any combination of challenges that will satisfy the CA`

This means the certbot package is too old. You could try to run certbot standalone (i.e. without apache). Stop apache then run the following command:

`certbot certonly --standalone -d home.example.org`

Make sure you DNS points to the machine you are running from!