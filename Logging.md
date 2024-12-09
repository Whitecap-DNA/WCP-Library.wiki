# Logging

This is the do-all log manager for WCAP development

## Methods
### - create_log

```
def create_log(file_level: int, console_level: int, iterations: int, project_name: str, mode: str = "w",
               format: str = "%(asctime)s:%(levelname)s:%(module)s:%(filename)s:%(lineno)d:%(message)s"):
```

Creates log file(s) with the WCAP standard formatting.

Log levels: CRITICAL, ERROR, WARNING, INFO, DEBUG, NOTSET

format help: https://docs.python.org/3/library/logging.html#logrecord-attributes

:param file_level: Logging level to output to log file.

:param console_level: Logging level to output to console.

:param iterations: Number of log files to keep.

:param project_name: Name of the project. (Used as the log file name)

:param mode: Mode to open the log file. (Default: "w")

:param format: Log Format (Default: "%(asctime)s:%(levelname)s:%(module)s:%(filename)s:%(lineno)d:%(message)s")

```
import logging

from wcp_library.logging import create_log

...

create_log(file_level=logging.DEBUG, console_level=logging.INFO, iterations=3, project_name="Test")
```
