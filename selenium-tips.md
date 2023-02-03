# Primer
## How to run selenium in unit test case

```
import unittest
from selenium import webdriver

class GoogleTestCase(unittest.TestCase):

    def setUp(self):
        self.browser = webdriver.Firefox()
        self.addCleanup(self.browser.quit)

    def test_page_title(self):
        self.browser.get('http://www.google.com')
        self.assertIn('Google', self.browser.title)

if __name__ == '__main__':
    unittest.main(verbosity=2)
```
## How to run selenium server

1. download web driver and put them into the folder in PATH environment variables
<html>
<body>
<!--StartFragment-->

Chrome: | https://chromedriver.chromium.org/downloads
-- | --
Edge: | https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/
Firefox: | https://github.com/mozilla/geckodriver/releases
Safari: | https://webkit.org/blog/6900/webdriver-support-in-safari-10/

<!--EndFragment-->
</body>
</html>

2. download selenium grid server , and start it in standalone mode
```
wget https://github.com/SeleniumHQ/selenium/releases/download/selenium-4.8.0/selenium-server-4.8.0.jar
java -jar selenium-server-4.8.0.jar standalone
```
## How to run selenium in docker
* start docker image
```
docker run -d -p 4444:4444 -v /dev/shm:/dev/shm selenium/standalone-chrome
```

* run test script

```
from selenium import webdriver

options = webdriver.ChromeOptions()
options.add_argument('--ignore-ssl-errors=yes')
options.add_argument('--ignore-certificate-errors')

driver = webdriver.Remote(
command_executor='http://localhost:4444/wd/hub',
options=options
)
driver.get("https://www.fanyanin.com/")
driver.find_element_by_link_text("tao").click()
driver.close()
driver.quit()
print("done")
```

## How to download and install web driver automatically
The answer is `chromedriver_autoinstaller`, refer to this example - search something by baidu

```
#!/usr/bin/env python3
import chromedriver_autoinstaller
chromedriver_autoinstaller.install()

from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.support import expected_conditions
from selenium.webdriver.support.wait import WebDriverWait
from selenium.common.exceptions import NoSuchElementException
from selenium.common.exceptions import StaleElementReferenceException
from bs4 import BeautifulSoup

#driver = webdriver.Firefox()
driver = webdriver.Chrome()
driver.get("http://www.baidu.com")

assert "百度" in driver.title
query_text = "WebRTC"
input_box = driver.find_element(By.ID, "kw")
input_box.clear()
input_box.send_keys(query_text)

submit_btn = driver.find_element(By.ID, "su")
submit_btn.click()

ignored_exceptions = (NoSuchElementException, StaleElementReferenceException,)
try:
    WebDriverWait(driver, 10, ignored_exceptions=ignored_exceptions) \
                .until(expected_conditions.title_contains(query_text))
except:
    pass

# Using beautifulsop to parse search results
bsobj = BeautifulSoup(driver.page_source, features="html.parser")

# Get search results queue
search_results = bsobj.find_all('div', {'class': 'c-container'})
print("result count: {}".format(len(search_results)))
# For each search result
for search_item in search_results:
    if search_item.h3 and search_item.h3.a:
        # Get all text for the title of each search result
        text = search_item.h3.a.get_text(strip=True)
        print(text)

driver.close()

```
## How to run selenium grid by docker

```
version: "3"
services:
  chrome:
    image: selenium/node-chrome:4.8.0-20230123
    shm_size: 2gb
    depends_on:
      - selenium-hub
    environment:
      - SE_EVENT_BUS_HOST=selenium-hub
      - SE_EVENT_BUS_PUBLISH_PORT=4442
      - SE_EVENT_BUS_SUBSCRIBE_PORT=4443
    volumes:
      - ${PWD}/video:/home/seluser/video
  edge:
    image: selenium/node-edge:4.8.0-20230123
    shm_size: 2gb
    depends_on:
      - selenium-hub
    environment:
      - SE_EVENT_BUS_HOST=selenium-hub
      - SE_EVENT_BUS_PUBLISH_PORT=4442
      - SE_EVENT_BUS_SUBSCRIBE_PORT=4443
    volumes:
      - ${PWD}/video:/home/seluser/video
  firefox:
    image: selenium/node-firefox:4.8.0-20230123
    shm_size: 2gb
    depends_on:
      - selenium-hub
    environment:
      - SE_EVENT_BUS_HOST=selenium-hub
      - SE_EVENT_BUS_PUBLISH_PORT=4442
      - SE_EVENT_BUS_SUBSCRIBE_PORT=4443
    volumes:
      - ${PWD}/video:/home/seluser/video
  selenium-hub:
    image: selenium/hub:4.8.0-20230123
    container_name: selenium-hub
    ports:
      - "4442:4442"
      - "4443:4443"
      - "4444:4444"
```

# Reference
* https://pypi.org/project/selenium/