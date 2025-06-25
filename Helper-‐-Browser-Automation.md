# Overview

This library provides a structured and extensible framework for browser automation using Selenium WebDriver. It includes standardized browser driver creators and a rich set of helper functions for interacting with web elements, making it ideal for robust automation and testing workflows.

## Browser

This module defines the foundational architecture for browser automation. It introduces a base class for shared browser logic and specialized subclasses for Chrome, Firefox, and Edge. It also includes a context manager to streamline browser session management.

### Key Features

- Unified interface for launching and managing Selenium WebDriver sessions.
- Supports usage of Firefox, Edge, and Chrome
- Support for browser-specific configurations via JSON-style dictionaries.
- Context manager (Browser) for automatic setup and teardown of browser sessions.
- Seamless integration with interaction utilities from interactions.py.

## Interactions

This module provides a comprehensive suite of helper classes and methods for interacting with web elements using Selenium WebDriver. It supports both locator-based and direct WebElement-based interactions.

### Key features

- Screenshots are automatically captured on exceptions and saved to a predefined directory (P:/Python/RPA/Execution Error Screenshots).
- All exceptions are logged with contextual information to aid debugging.
- Includes a WebDriverWait call in each function to allow optional wait configurations.

# Usage

## Typical Usage

```
from wcp_library.browser_automation.browser import Browser, Firefox

options: {"timeouts": "implicit": 5000, "pageLoad": 30000}
with Browser(Firefox, options) as driver:
    driver.go_to("https://example.com")
```

## Available Browser Options

| Browser      | Description                               | JSON Configuration                                | Possible Permutations                      |
| ------------ | ----------------------------------------- | ------------------------------------------------- | ------------------------------------------ |
| All Browsers | Set browser timeouts (in ms)              | `{"timeouts": {"implicit": 5000, ...}}`         | implicit, pageLoad, script                 |
| All Browsers | Name of the browser (e.g., 'chrome', ...) | `{"browserName": "chrome"}`                     | chrome, firefox, edge, safari              |
| All Browsers | Specific version of the browser to use.   | `{"browserVersion": "latest"}`                  | latest, 91.0, 90.0                         |
| All Browsers | OS platform (e.g., 'Windows 10', 'Linux') | `{"platformName": "Windows 10"}`                | Windows 10, Linux, macOS                   |
| All Browsers | Strategy for page loads: normal, eager... | `{"pageLoadStrategy": "normal"}`                | normal, eager, none                        |
| All Browsers | Accept self-signed or invalid certs       | `{"acceptInsecureCerts": true}`                 | true, false                                |
| Firefox      | Set download folder list                  | `{"prefs": {"browser.download.folderList": 2}}` | 1(Download folder), 2(User set directory)  |
| Firefox      | Set download directory                    | `{"prefs": {"browser.download.dir": "/tmp"}}`   | /tmp                                       |
| Firefox      | Run Firefox in headless mode              | `{"args": ["-headless"]}`                       | -headless                                  |
| Firefox      | Set Firefox log level                     | `{"log": {"level": "trace"}}`                   | trace, debug, info, warn, error            |
| Firefox      | Set Firefox profile                       | `{"profile": "/path/to/profile"}`               | /path/to/profile                           |
| Firefox      | Set path to Firefox binary                | `{"binary": "/path/to/firefox"}`                | /path/to/firefox                           |
| Firefox      | Launch in private browsing mode           | `{"args": ["-private"]}`                        | -private                                   |
| Chrome       | Run browser in headless mode              | `{"args": ["--headless"]}`                      | --headless                                 |
| Chrome       | Disable GPU acceleration                  | `{"args": ["--disable-gpu"]}`                   | --disable-gpu                              |
| Chrome       | Set experimental options                  | `{"prefs": {"download.default_directory":...}}` | profile.default_content_settings.popups... |
| Chrome       | Set path to Chrome binary                 | `{"binary": "/path/to/chrome"}`                 | /path/to/chrome                            |
| Chrome       | Set Chrome extensions                     | `{"extensions": ["/path/to/extension"]}`        | /path/to/extension                         |
| Chrome       | Exclude switches                          | `{"excludeSwitches": ["enable-automation"]}`    | enable-automation                          |
| Chrome       | Use automation extension                  | `{"useAutomationExtension": false}`             | true, false                                |
| Edge         | Run Edge in headless mode                 | `{"args": ["--headless"]}`                      | --headless                                 |
| Edge         | Set path to Edge binary                   | `{"binary": "/path/to/edge"}`                   | /path/to/edge                              |
| Edge         | Use Chromium-based Edge                   | `{"useChromium": true}`                         | true, false                                |
| Edge         | Set Edge Chromium driver                  | `{"edgeChromiumDriver": "/path/to/driver"}`     | /path/to/driver                            |
| Chrome/Edge  | Set initial window size                   | `{"args": ["--window-size=1920,1080"]}`         | --window-size=int,int                      |

## Optional parameters

There are a few optional function parameters to ease the usage of the backend Selenium functions

### locator

The HTML locator used to find a web element on a page

- **css**: *(Default)* Selects elements using CSS selectors.
- **id**: Selects an element by its unique ID attribute.
- **name**: Selects elements by the value of their 'name' attribute.
- **class**: Selects elements by their class name.
- **tag**: Selects elements by their HTML tag name.
- **xpath**: Selects elements using XPath expressions.
- **link_text**: Selects anchor elements whose visible text matches exactly.
- **partial_link_text**: Selects anchor elements whose visible text contains the specified substring.

### Expected condition (when interacting with a single element)

- **clickable**: *(Default)* Waits until the element is both visible and enabled so that it can be clicked.
- **present**: Waits until the element is present in the DOM, regardless of its visibility.
- **visible**: Waits until the element is visible on the page (i.e., it is not only present in the DOM but also displayed).
- **selected**: Waits until the element is selected (useful for checkboxes, radio buttons, etc.).
- **frame_available**: Waits until the specified frame is available.

### Expected condition (When interacting with multiple elements)

- **present**: Waits until all the elements are present in the DOM, regardless of their visibility.
- **visible**: Waits until all the elements are visible on the page (i.e., it is not only present in the DOM but also displayed).

### Expected conditions (when interacting directly with a WebElement)

- **clickable**: *(Default)* Waits until the element is both visible and enabled so that it can be clicked.
- **visible**: Waits until the element is present in the DOM and visible (i.e., its height and width are greater than 0).
- **selected**: Waits until the element is selected (useful for checkboxes, radio buttons, etc.).
- **staleness**: Waits until the element is no longer attached to the DOM.

### Wait time

By default it will use the implicit timeout set in the options but can be overwritten for specific purposes.

# Functions

## Browser Interactions

### go_to

`go_to(self, url: str | URL)`

Navigate to the specified URL.

```
go_to(url)
```

### get_url

`get_url(self)`

Get the current URL of the page.

```
get_url()
```

### get_title

`get_title(self)`

Get the title of the current page.

```
get_title()
```

### switch_to_window

`switch_to_window(self, window_handle: Optional[str])`

Switches the browser context to a new window. If none is specified, it will switch to the next opened window.

```
switch_to_window(window_handle=window_handle)
```

### close_window

`close_window(self, window_handle: Optional[str])`

Closes a browser window. If none is specified, the window with current focus will be closed.

```
close_window(window_handle=window_handle)
```

### take_screenshot

`take_screenshot(self, file_path: str)`

Take a screenshot of the current page and save it to the specified file path.

```
take_screenshot(file_path)
```

## HTML locator interactions

### get_element

`get_element(self, element_value: str, locator: Optional[str], expected_condition: Optional[str], wait_time: Optional[float])`

Get a single WebElement based on the expected condition, locator, and element_value.

```
get_element(element_value, locator=locator, expected_condition=expected_condition, wait_time=wait_time)
```

### get_multiple_elements

`get_multiple_elements(self, element_value: str, locator: Optional[str], expected_condition: Optional[str], wait_time: Optional[float])`

Get a list of WebElements based on the expected condition, locator, and element_value.

```
get_multiple_elements(element_value, locator=locator, expected_condition=expected_condition, wait_time=wait_time)
```

### get_text

`get_text(self, element_value: str, locator: Optional[str], expected_condition: Optional[str])`

Get the text of the WebElement based on the locator and expected condition.

```
get_text(element_value, locator=locator, expected_condition=expected_condition)
```

### get_table

`get_table(self, element_value: str, locator: Optional[str], expected_condition: Optional[str])`

Get the data from a table element.

```
get_table(element_value, locator=locator, expected_condition=expected_condition)
```

### get_value

`get_value(self, element_value: str, locator: Optional[str], expected_condition: Optional[str])`

Get the value attribute of the WebElement based on the locator and expected condition.

```
get_value(element_value, locator=locator, expected_condition=expected_condition)
```

### press_button

`press_button(self, element_value: str, locator: Optional[str], expected_condition: Optional[str])`

Click on the WebElement based on the locator and expected condition.

```
press_button(element_value, locator=locator, expected_condition=expected_condition)
```

### enter_text

`enter_text(self, text: str, element_value: str, locator: Optional[str], expected_condition: Optional[str])`

Populate the text field with the provided text.

```
enter_text(text, element_value, locator=locator, expected_condition=expected_condition)
```

### set_checkbox_state

`set_checkbox_state(self, state: bool, element_value: str, locator: Optional[str], expected_condition: Optional[str])`

Set the state of a checkbox.

```
set_checkbox_state(state, element_value, locator=locator, expected_condition=expected_condition)
```

### set_select_option

`set_select_option(self, option: str, element_value: str, select_type: str, locator: Optional[str], expected_condition: Optional[str])`

Select an option from a dropdown. select_type can be specified

- **value**: *(Default)* Selects the option based on the value of its `value` attribute.
- **visible_text**: Selects the option that displays the specified text to the user.
- **index**: Selects the option based on its position (zero-based index) in the dropdown list.

```
set_select_option(option, element_value, select_type=select_type, locator=locator, expected_condition=expected_condition)
```

### web_page_contains

`web_page_contains(self, element_value: str, locator: Optional[str], expected_condition: Optional[str], wait_time: Optional[float])`

Determine whether a web element is present on the page based on

```
web_page_contains(element_value, locator=locator, expected_condition=expected_condition, wait_time=wait_time)
```

### text_is_present

`text_is_present(self, text: str, element_value: str, locator: Optional[str], text_location: Optional[str], wait_time: Optional[float])`

Checks whether the specified text is present within a web element. text_location can be specified.

- **anywhere**: *(Default)* Checks if the specified text appears anywhere within the element. 
- **attribute**: Checks if the specified text is present in a specific attribute of the element.
- **value**: Checks if the specified text matches the value attribute of the element.


```
text_is_present(text, element_value, locator=locator, text_location=text_location, wait_time=wait_time)
```

### wait_for_element

`wait_for_element(self, element_value: str, locator: Optional[str], expected_condition: Optional[str], wait_time: Optional[float])`

Wait for an element to be present based on the locator and expected condition.

```
wait_for_element(element_value, locator=locator, expected_condition=expected_condition, wait_time=wait_time)
```

## WebElement interactions

### wait_for_element_we

`wait_for_element_we(self, web_element: WebElement, expected_condition: Optional[str], wait_time: Optional[float])`

Wait for an element to be present directly using WebElement and expected condition.

```
wait_for_element_we(web_element, expected_condition=expected_condition, wait_time=wait_time)
```

### get_text_we

`get_text_we(self, web_element: WebElement, expected_condition: Optional[str], wait_time: Optional[float])`

Get the text of the WebElement directly.

```
get_text_we(web_element, expected_condition=expected_condition, wait_time=wait_time)
```

### get_table_we

`get_table_we(self, web_element: WebElement, expected_condition: Optional[str], wait_time: Optional[float])`

Get the data from a table element directly.

```
get_table_we(web_element, expected_condition=expected_condition, wait_time=wait_time)
```

### get_value_we

`get_value_we(self, web_element: WebElement, expected_condition: Optional[str], wait_time: Optional[float])`

Get the value attribute of the WebElement directly.

```
get_value_we(web_element, expected_condition=expected_condition, wait_time=wait_time)
```

### press_button_we

`press_button_we(self, web_element: WebElement, expected_condition: Optional[str], wait_time: Optional[float])`

Click on the WebElement directly.

```
press_button_we(web_element, expected_condition=expected_condition, wait_time=wait_time)
```

### enter_text_we

`enter_text_we(self, text: str, web_element: WebElement, expected_condition: Optional[str], wait_time: Optional[float])`

Populate the text field with the provided text directly.

```
enter_text_we(text, web_element, expected_condition=expected_condition, wait_time=wait_time)
```

### set_checkbox_state_we

`set_checkbox_state_we(self, state: bool, web_element: WebElement, expected_condition: Optional[str], wait_time: Optional[float])`

Set the state of a checkbox directly.

```
set_checkbox_state_we(state, web_element, expected_condition=expected_condition, wait_time=wait_time)
```

### set_select_option_we

`set_select_option_we(self, option: str, web_element: WebElement, select_type: str, expected_condition: Optional[str], wait_time: Optional[float])`

Select an option from a dropdown directly. select_type can be specified

- **value**: *(Default)* Selects the option based on the value of its `value` attribute.
- **visible_text**: Selects the option that displays the specified text to the user.
- **index**: Selects the option based on its position (zero-based index) in the dropdown list.

```
set_select_option_we(option, web_element, select_type=select_type, expected_condition=expected_condition, wait_time=wait_time)
```

### web_page_contains_we

`web_page_contains_we(self, web_element: WebElement, expected_condition: Optional[str], wait_time: Optional[float])`

Check if the web page contains an element directly using WebElement

```
web_page_contains_we(web_element, expected_condition=expected_condition, wait_time=wait_time)
```
