## API

```
from wcp_library.credentials.api import APICredentialManager

CredentialsManager = APICredentialManager(<API_KEY>)
```

### Expected Dictionary

The following dictionary is what is expected as a return from:
* get_credentials
* get_credential_from_id

as well as a parameter for:
* update_credential
* new_credentials

Dictionary:
* PasswordID (not needed in new_credentials method)
* UserName
* Password
* API KEY
* Authentication Header

## FTP/SFTP

```
from wcp_library.credentials.ftp import FTPCredentialManager

CredentialsManager = FTPCredentialManager(<API_KEY>)
```

### Expected Dictionary

The following dictionary is what is expected as a return from:
* get_credentials
* get_credential_from_id

as well as a parameter for:
* update_credential
* new_credentials

Dictionary:
* PasswordID (not needed in new_credentials method)
* UserName
* Password
* Host
* Port
* FTP/SFTP (boolean flag)

## Internet

```
from wcp_library.credentials.internet import InternetCredentialManager

CredentialsManager = InternetCredentialManager(<API_KEY>)
```

### Expected Dictionary

The following dictionary is what is expected as a return from:
* get_credentials
* get_credential_from_id

as well as a parameter for:
* update_credential
* new_credentials

Dictionary:
* PasswordID (not needed in new_credentials method)
* UserName
* Password

## Oracle
```
from wcp_library.credentials.oracle import OracleCredentialManager

CredentialsManager = OracleCredentialManager(<API_KEY>)
```

### Expected Dictionary

The following dictionary is what is expected as a return from:
* get_credentials
* get_credential_from_id

as well as a parameter for:
* update_credential
* new_credentials

Dictionary:
* PasswordID (not needed in new_credentials method)
* UserName
* Password
* Host
* Port
* Service
* SID

## Postgres
```
from wcp_library.credentials.postgres import PostgresCredentialManager

CredentialsManager = PostgresCredentialManager(<API_KEY>)
```

### Expected Dictionary

The following dictionary is what is expected as a return from:
* get_credentials
* get_credential_from_id

as well as a parameter for:
* update_credential
* new_credentials

Dictionary:
* PasswordID (not needed in new_credentials method)
* UserName
* Password
* Host
* Port
* Database