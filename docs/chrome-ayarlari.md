# Configuring Chrome with Selenium

In this article I show how to launch Google Chrome with Selenium and how to customize its behavior with `ChromeOptions`.

## 1. Launching Chrome

The simplest script opens Chrome, visits a page, maximizes the window and closes the browser:

```python
import time
from selenium import webdriver

driver = webdriver.Chrome()
driver.get("https://www.github.com")
driver.maximize_window()
time.sleep(5)
driver.quit()
```

| Line | What it does |
|---|---|
| `webdriver.Chrome()` | Starts a new Chrome window controlled by Selenium |
| `driver.get(url)` | Opens the given web page |
| `maximize_window()` | Maximizes the browser window |
| `time.sleep(5)` | Waits 5 seconds so you can see the result |
| `driver.quit()` | Closes the browser and ends the session |

> Since Selenium 4.6, **Selenium Manager** downloads the matching ChromeDriver automatically — you only need Chrome installed.

## 2. Customizing Chrome with options

```python
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

options = Options()
options.add_argument("--start-maximized")  # open maximized
options.add_argument("--incognito")        # private window
# options.add_argument("--headless=new")   # run without a visible window

driver = webdriver.Chrome(options=options)
```

Useful arguments:

- `--start-maximized` – start with a maximized window
- `--incognito` – use a private browsing session
- `--headless=new` – run in the background, ideal for servers and automated tests

## Summary

Starting Chrome takes a single line, and `ChromeOptions` lets you control how the browser behaves before any automation begins.
