# Using Selenium WebDriver

In this article I explain the basics of **Selenium WebDriver** — the component that lets Python control a real web browser.

## Required imports

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
```

## What they do

| Import | Purpose |
|---|---|
| `webdriver` | Starts and controls the browser (open pages, click, type, close) |
| `By` | Tells Selenium *how* to find HTML elements — e.g. `By.ID`, `By.NAME`, `By.CLASS_NAME`, `By.XPATH` |

## Basic example

```python
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()          # start Chrome
driver.get("https://www.github.com") # open a page

element = driver.find_element(By.TAG_NAME, "h1")  # find an element
print(element.text)

driver.quit()                        # close the browser
```

## Key points

- Always finish with `driver.quit()` so the browser and driver process are closed.
- Use `By` locators instead of hard-coded positions — they make scripts more reliable.
