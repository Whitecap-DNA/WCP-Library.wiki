# Common Extra Uses

Outlined below are some common uses for portions of the library that don't fall into the outline of each module.

## application_path

application_path is a variable setup inside the library that gives the root directory the project is located. It works both for frozen executables, and from running inside virtual environments. 

### Creating download directory paths

Likely the most common thing this will be used for is creating download directory paths, that are relative to where you are running the program from. This being universal it means we don't need to hardcode and continuously change paths depending on where the program is deployed. 

```
from wcp_library import application_path

download_dir = application_path / "downloads"
download_dir.mkdir(parents=True, exist_ok=True)
```