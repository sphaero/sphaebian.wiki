# SOGO instructions

`apt install nano sogo`

/etc/sogo/sogo.conf:
```
{
  WOPort = 20000;
  WOWorkersCount = 8;
  SOGoProfileURL = "mysql://sogo:secret@192.168.1.1:3306/sogo/sogo_user_profile";
  OCSFolderInfoURL = "mysql://sogo:secret@192.168.1.1:3306/sogo/sogo_folder_info";
  OCSSessionsFolderURL = "mysql://sogo:secret@192.168.1.1:3306/sogo/sogo_sessions_folder";
  OCSEMailAlarmsFolderURL = "mysql://sogo:secret@192.168.1.1:3306/sogo/sogo_alarms_folder";
  SOGoTimeZone = "Europe/Amsterdam";
  SOGoLanguage = English;
  SOGoAppointmentSendEMailNotifications = YES;
  SOGoMailingMechanism = smtp;
  SOGoSMTPServer = 192.168.1.1;
  SOGoMailDomain = "example.org";
  SOGoTimeZone = UTC;
  SOGoSentFolderName = Sent;
  SOGoTrashFolderName = Trash;
  SOGoDraftsFolderName = Drafts;
  SOGoIMAPServer = "imaps://192.168.1.1:143/?tls=YES";
  SOGoSieveServer = "sieve://192.168.1.1:4190/?tls=YES";
  SOGoIMAPAclConformsToIMAPExt = YES;
  SOGoVacationEnabled = NO;
  SOGoForwardEnabled = NO;
  SOGoSieveScriptsEnabled = NO;
  SOGoFirstDayOfWeek = 0;
  SOGoMailMessageCheck = manually;
  SOGoMailAuxiliaryUserAccountsEnabled = NO;
  SOGoMemcachedHost = 127.0.0.1;
  SOGoMailCustomFromEnabled = YES;
  SOGoCalendarDefaultRoles = (
        PublicViewer,
        ConfidentialDAndTViewer
    );
  SOGoSuperUsernames = (foo);
  SOGoUserSources = (
    {
        type = ldap;
        CNFieldName = cn;
        IDFieldName = uid;
        UIDFieldName = uid;
        IMAPHostFieldName = mailHost;
        baseDN = "ou=users,dc=example,dc=org";
        bindDN = "cn=admin,dc=example,dc=org";
        bindPassword = "secret";
        canAuthenticate = YES;
        displayName = "LDAP Users";
        hostname = "ldap://192.168.1.1:389";
        id = public;
        isAddressBook = NO;
    },
  );
}
```

Mysql/mariadb
```
CREATE DATABASE sogo;
ALTER SCHEMA `sogo`  DEFAULT CHARACTER SET utf8;
GRANT ALL ON sogo.* TO 'sogo'@'%' IDENTIFIED BY 'secret';
FLUSH PRIVILEGES;
```