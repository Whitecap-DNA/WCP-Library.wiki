# FTPCredentialManager

The FTPCredentialManager is a credential manager for the FTP/SFTP credentials used at Whitecap.

It's initiated by passing along the PasswordState (the Vault) API key for the FTP/SFTP credentials list.

```
from wcp_library.credentials.ftp import FTPCredentialManager

CredentialsManager = FTPCredentialManager(<API_KEY>)
```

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
* FTP/SFTP (indicator on which the service is)

```
credentials = CredentialsManager.get_credentials(<ftp username>)
```

### get_crednetial_from_id

`def get_credential_from_id(self, password_id: int) -> dict:`

Get credentials returns the credentials for the requested password ID.

The return is a dictionary containing:
* PasswordID
* UserName
* Password
* Host
* Port
* FTP/SFTP (indicator on which the service is)

```
credentials = CredentialsManager.get_credentials_by_id(<passwordID>)
```

### update_credential

`def update_credential(self, credentials_dict: dict) -> bool:`

Update credentials is used to update existing entries in Password State (the Vault), with whatever is passed to the function.

The return boolean is an indicator on successful update with the Vault. 

```
existing_credentials = CredentialsManager.get_credentials(<ftp username>)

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
* FTP/SFTP (indicator on which this password is, either "FTP" or "SFTP" as a string)

It's essentially easier to get an existing credential using [get_credential()](https://github.com/Whitecap-DNA/WCP-Library/wiki/FTP-SFTP-Credentials#get_credentials) and modifying it to contain the new passwords information.

The return boolean is an indicator on successful entry with the Vault. 

```
existing_credentials = CredentialsManager.get_credentials(<ftp username>)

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
