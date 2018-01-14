Welcome to the sphaebian wiki!

LDAP SERVER
-----------

Mostly from the [Debian Wiki](https://wiki.debian.org/LDAP/OpenLDAPSetup)

`sudo apt install slapd ldap-utils ldapscripts`

Reconfigure the database and set your options (MDB backend):

`sudo dpkg-reconfigure -plow slapd`

Configure the server through an LDIF file:

```
# SSL support
dn: cn=config
# CA only needed when using custom CA (not provided by debian)
add: olcTLSCACertificateFile
olcTLSCACertificateFile: /etc/ssl/certs/server-intermediate.pem
-
add: olcTLSCertificateKeyFile
olcTLSCertificateKeyFile: /etc/ssl/private/server-key.pem
-
add: olcTLSCertificateFile
olcTLSCertificateFile: /etc/ssl/certs/server-cert.pem
```
Add these changes:

`ldapmodify -Y EXTERNAL -H ldapi:/// -f ./config.ldif`

Create containers for the users and groups and a user group
```
# users, example.org
dn: ou=users,dc=example,dc=org
objectClass: organizationalUnit
objectClass: top
ou: users
# groups, example.org
dn: ou=groups,dc=example,dc=org
objectClass: organizationalUnit
objectClass: top
ou: groups
# users, groups, example.org
dn: cn=users,ou=groups,dc=example,dc=org
objectClass: top
objectClass: posixGroup
cn: users
gidNumber: 1000
```
Add these containers:

`ldapadd -xWvD "cn=admin,dc=example,dc=org" -H ldapi:/// -f containers.ldif`

Configure ldapscripts through /etc/ldapscripts/ldapscripts.conf, set BINDDN and other options you need. Then set the secret file:

```
echo -n 'secret' > /etc/ldapscripts/ldapscripts.passwd`
chmod 600 /etc/ldapscripts/ldapscripts.passwd
```

Now you can add users and groups:
* Add user: `sudo ldapadduser george pro`
* Change user's Password: `sudo ldapsetpasswd george`
* Delete user: `sudo ldapdeleteuser george`
* Add group: `sudo ldapaddgroup testgroup`
* Add user to a group: `sudo ldapaddusertogroup george testgroup`
* Remove user from a group: `sudo ldapdeleteuserfromgroup george testgroup`

## LDAP Client

Just install libpam-ldapd it should ask all details, you might also want to install nslcd