# Expected Dictionaries

The following dictionary is what is expected from/for:
* get_credentials         (**return** value)
* get_credential_from_id  (**return** value)
* update_credential       (**parameter** value)
* new_credentials         (**parameter** value)

## API

Dictionary:
* PasswordID (not needed in new_credentials method)
* UserName
* Password
* API KEY
* Authentication Header

## FTP/SFTP

Dictionary:
* PasswordID (not needed in new_credentials method)
* UserName
* Password
* Host
* Port
* FTP/SFTP (boolean flag)

## Internet

Dictionary:
* PasswordID (not needed in new_credentials method)
* UserName
* Password

## Oracle

Dictionary:
* PasswordID (not needed in new_credentials method)
* UserName
* Password
* Host
* Port
* Service
* SID

## Postgres

Dictionary:
* PasswordID (not needed in new_credentials method)
* UserName
* Password
* Host
* Port
* Database