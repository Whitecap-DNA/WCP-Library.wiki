This portion of the library is a standardized selenium driver creator, it also offers helper functions that can be useful during development..

This class uses [webdriver_manager](https://pypi.org/project/webdriver-manager/) as it's backbone for chrome drivers. Alternatively, it uses [get-gecko-driver](https://pypi.org/project/get-gecko-driver/) as the backbone for firefox drivers.

It's initiated by passing along the optional arguments: headless (bool) and download_path (pathlib.Path) to the init.

Headless will make the chrome instance headless (invisible), and the download path will set that chrome instances default download directory to whatever is specified.

```
from pathlib import Path

from wcp_library.selenium.selenium_helper import ChromeSeleniumHelper

selenium_helper = ChromeSeleniumHelper(headless=False, download_path=Path("./Downloads/"))
selenium_driver = selenium_helper.driver
```
or
```
from pathlib import Path

from wcp_library.selenium.selenium_helper import FirefoxSeleniumHelper

selenium_helper = FirefoxSeleniumHelper(headless=False, download_path=Path("./Downloads/"))
selenium_driver = selenium_helper.driver
```

## Methods
### find_button_by_text

`def find_button_by_text(self, text: str) -> WebElement:`

Finds a button WebElement using visible text.

```
button_element = selenium_helper.find_button_by_text("Test_Button")
button_element.click()
```

### find_span_by_text

`def find_span_by_text(self, text: str) -> WebElement:`

Finds a span WebElement using visible text.

```
span_element = selenium_helper.find_span_by_text("Test_Span")
```

### wait_until_element_visible

`def wait_until_element_visible(self, css_element: Optional[str] = None, link_text: Optional[str] = None, timeout: int = 30) -> None:`

Waits for an element to load onto the page. This is often useful to slow down the program and prevent trying to create references to elements that don't yet exist.

Requires input of either a [CSS element](https://selenium-python.readthedocs.io/locating-elements.html#locating-elements-by-css-selectors) or [Link Text](https://selenium-python.readthedocs.io/locating-elements.html#locating-hyperlinks-by-link-text).

```
selenium_helper.wait_until_element_visible(css_element="div[class=test-group] a")
```

### wait_until_clickable

`def wait_until_clickable(self, css_element: Optional[str] = None, link_text: Optional[str] = None, timeout: int = 30) -> None:`

Waits for an element on the page to be clickable.

Requires input of either a [CSS element](https://selenium-python.readthedocs.io/locating-elements.html#locating-elements-by-css-selectors) or [Link Text](https://selenium-python.readthedocs.io/locating-elements.html#locating-hyperlinks-by-link-text).

```
selenium_helper.wait_until_clickable(css_element="div[class=test-group] a")
```