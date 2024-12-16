# CredentialManager

The Credential Management in the library is built upon the PasswordState API. 

It's initiated by passing along the PasswordState (the Vault) API key for the desired credentials list.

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

## Methods
### get_credentials

`def get_credentials(self, username: str) -> dict:`

Get credentials returns the credentials for the requested username (schema).

The return is a dictionary containing:
* PasswordID
* UserName
* Password
* Host
* Port
* Service
* SID

```
credentials = CredentialsManager.get_credentials(<oracle username>)
```

### update_credential

`def update_credential(self, credentials_dict: dict) -> bool:`

Update credentials is used to update existing entries in Password State (the Vault), with whatever is passed to the function.

The return boolean is an indicator on successful update with the Vault. 

```
existing_credentials = CredentialsManager.get_credentials(<oracle username>)

new_credentials = copy.deepcopy(existing_credentials)
new_credentials['Password'] = "Test-Example"

success_state = CredentialsManager.update_credential(new_credentials)

if success_state == True:
    print("The password was successfully updated.")
else:
    print("The password update failed.")
```

### new_credentials

`def new_credentials(self, credentials_dict: dict) -> bool:`

New credentials creates a new password entry within Password State (the Vault)

The credentials_dict parameter is required to have the following key/value pairs:
* UserName
* Password
* Host
* Port
* Service or SID

It's essentially easier to get an existing credential using [get_credential()](https://github.com/Whitecap-DNA/WCP-Library/wiki/Oracle-Credentials#get_credentials) and modifying it to contain the new passwords information.

The return boolean is an indicator on successful entry with the Vault. 

```
existing_credentials = CredentialsManager.get_credentials(<oracle username>)

new_credentials = copy.deepcopy(existing_credentials)
new_credentials['UserName'] = "Test-User-Example"
new_credentials['Password'] = "Test-Pass-Example"
new_credentials['Notes'] = "This is a test connection for the wiki"

success_state = CredentialsManager.new_credential(new_credentials)

if success_state == True:
    print("The password was successfully saved in the Vault.")
else:
    print("The password entry failed.")
```

# AsyncOracleCredentialManager

The AsyncOracleCredentialManager is an async credential manager for the Oracle credentials used at Whitecap.

It's initiated by passing along the PasswordState (the Vault) API key for the OracleDB credentials list.

```
from wcp_library.credentials.oracle import AsyncOracleCredentialManager

CredentialsManager = AsyncOracleCredentialManager(<API_KEY>)
```

## Methods
### get_credentials

`async def get_credentials(self, username: str) -> dict:`

Get credentials returns the credentials for the requested username (schema).

The return is a dictionary containing:
* PasswordID
* UserName
* Password
* Host
* Port
* Service
* SID

```
credentials = await CredentialsManager.get_credentials(<oracle username>)
```

### update_credential

`async def update_credential(self, credentials_dict: dict) -> bool:`

Update credentials is used to update existing entries in Password State (the Vault), with whatever is passed to the function.

The return boolean is an indicator on successful update with the Vault. 

```
existing_credentials = await CredentialsManager.get_credentials(<oracle username>)

new_credentials = copy.deepcopy(existing_credentials)
new_credentials['Password'] = "Test-Example"

success_state = await CredentialsManager.update_credential(new_credentials)

if success_state == True:
    print("The password was successfully updated.")
else:
    print("The password update failed.")
```

### new_credentials

`async def new_credentials(self, credentials_dict: dict) -> bool:`

New credentials creates a new password entry within Password State (the Vault)

The credentials_dict parameter is required to have the following key/value pairs:
* UserName
* Password
* Host
* Port
* Service or SID

It's essentially easier to get an existing credential using [get_credential()](https://github.com/Whitecap-DNA/WCP-Library/wiki/Oracle-Credentials#get_credentials-1) and modifying it to contain the new passwords information.

The return boolean is an indicator on successful entry with the Vault. 

```
existing_credentials = await CredentialsManager.get_credentials(<oracle username>)

new_credentials = copy.deepcopy(existing_credentials)
new_credentials['UserName'] = "Test-User-Example"
new_credentials['Password'] = "Test-Pass-Example"
new_credentials['Notes'] = "This is a test connection for the wiki"

success_state = await CredentialsManager.new_credential(new_credentials)

if success_state == True:
    print("The password was successfully saved in the Vault.")
else:
    print("The password entry failed.")
```