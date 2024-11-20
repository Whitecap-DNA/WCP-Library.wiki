# Emailing

The emailing section of the library is multi-faceted. Primarily for use as a monitoring tool, but also for sending out automated emails when needed. 

## Methods
### send_email

`send_email(sender: str, recipients: list, subject: str, message: str=None) -> None:`

Sends an email to the the list of recipients.

```
from wcp_library.emailing import send_email

send_email(sender="Python@wcap.ca", recipients=['Test1@wcap.ca', 'Test2@wcap.ca'], subject="This is a test subject", message="this is a test message")
```

### email_reporting

`def email_reporting(subject: str, message: str) -> None:`

Sends an email to the reporting queue

```
import traceback

from wcp_library.emailing import email_reporting

logger = logging.getLogger(__name__)

...

exception Exception as e:
    error = traceback.format_exc()
    logger.error(error)
    email_reporting(subject="Test Project has encountered an error", message=error)
```

### email_with_attachments

`def email_with_attachments(sender: str, recipients: list, subject: str, message: str=None, attachments: list[Path]=None) -> None:`

This emails a list of attachments to the listed recipients.

The attachments must be Path objects from pathlib.

```
from pathlib import Path

from wcp_library.emailing import email_with_attachments

attachments = Path("./Test-Attachment-Dir/").iterdir()
email_with_attachments(sender="Python@wcap.ca", recipients=['Test1@wcap.ca', 'Test2@wcap.ca'], subject="This is a test subject", message="this is a test message", attachments=attachments)
   
```