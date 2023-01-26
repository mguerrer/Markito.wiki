## Documentation

### `public class MarkitoWebApp extends MarkitoBaseUtils implements WebDriver, WebElement`

Generic interface to drive browsers in desktop and mobile devices. Marcos Guerrero: 12-01-2023

### `public boolean isIOSDriver() throws Exception`

Indicates whether an specific driver session is to an iOS device.

### `public boolean isAndroidDriver() throws Exception`

Indicates whether an specific driver session is to an Android device.

### `@SuppressWarnings("unchecked") public IOSDriver<WebElement> getIosDriver()`

Cast the current webdriver session to IOSDriver<WebElement>

 * **Returns:** 

### `@SuppressWarnings("unchecked") public AndroidDriver<WebElement> getAndroidDriver()`

Cast the current webdriver session to AndroidDriver<WebElement>

 * **Returns:** 

### `@SuppressWarnings("unchecked") public MobileDriver<WebElement> getMobileDriver()`

Cast the current webdriver session to MobileDriver<WebElement>

 * **Returns:** 

### `public void setAutomaticDriverDownload(Boolean automaticDriverDownload)`

For local execution download/update needed drivers for current installed browser version. This method allows to do (true) or not (false). This uses WebDriverManager. See https://github.com/bonigarcia/webdrivermanager

 * **Parameters:** `automaticDriverDownload:` — true or false

### `public Boolean getAutomaticDriverDownload()`

Get AutomaticDriverDownload flag value.

 * **Returns:** true or false.

### `public void setBrowserstackProjectInformation(String projectName, String buildName, String testName)`

Setup of BrowserStack dashboard parameters to organize test results.

 * **Parameters:**
   * `projectName:` — Your project name.
   * `buildName:` — The build name you are using. E.g. v0.1.2
   * `testName:` — Name of the test.

### `public WebDriver openBrowserSessionInDevice(Browser browser, Device device) throws Exception`

Open a webbrowser session in a device.

 * **Parameters:**
   * `browser` — 
   * `device` — 
 * **Returns:** 
 * **Exceptions:** `Exception` — 

### `public void closeWebSessionInDevice() throws Exception`

Close current webdriver session and collects possible garbage.

 * **Exceptions:** `Exception` — 

### `@Override public WebElement findElement(By by)`

Find an element in DOM using By locator using webdriver. When debug mode is ON highlights the element to help visual debug.

 * **Parameters:** `by` — 
 * **Returns:** WebElement

### `public WebElement findElementByClassName(String className)`

Find an element using Class name using Appium.

 * **Parameters:** `className` — 
 * **Returns:** 

### `public WebElement findElementByCssSelector(String cssSelector)`

Find an element using Css selector using Appium.

 * **Parameters:** `cssSelector` — 
 * **Returns:** 

### `public WebElement findElementById(String id)`

Find an element by ID using Appium.

 * **Parameters:** `id` — 
 * **Returns:** 

### `public WebElement findElementByLinkText(String linkText)`

Find an element by Link text using Appium.

 * **Parameters:** `linkText` — 
 * **Returns:** 

### `public WebElement findElementByName(String name)`

Find an element by name attribute using Appium.

 * **Parameters:** `name` — 
 * **Returns:** 

### `public WebElement findElementByPartialLinkText(String partialLinkText)`

Find an element by partial Link text using Appium.

 * **Parameters:** `partialLinkText` — 
 * **Returns:** 

### `public WebElement findElementByTagName(String tagName)`

Find an element by tag name attribute using Appium.

 * **Parameters:** `tagName` — 
 * **Returns:** 

### `public WebElement findElementByXPath(String xPath)`

Find an element by xpath query using Appium.

 * **Parameters:** `xPath` — 
 * **Returns:** 

### `public List<WebElement> findElements(By by)`

Find elements by using Selenium or Appium webdriver.

 * **See also:** org.openqa.selenium.WebDriver#findElements(org.openqa.selenium.By)
 * **Parameters:** `By` — locator
 * **Returns:** A List of WebElements or null if not find any element.

### `public List<WebElement> findElementsByClassName(String className)`

Find elements by class name using Selenium or Appium webdriver.

 * **Parameters:** `By` — className
 * **Returns:** A List of WebElements or null if not find any element.

### `public List<WebElement> findElementsByCssSelector(String cssSelector)`

Find elements by css selector using Selenium or Appium webdriver.

 * **Parameters:** `By` — css selector
 * **Returns:** A List of WebElements or null if not find any element.

### `public List<WebElement> findElementsById(String id)`

Find elements by ID using Selenium or Appium webdriver.

 * **Parameters:** `id` — 
 * **Returns:** A List of WebElements or null if not find any element.

### `public List<WebElement> findElementsByLinkText(String linkText)`

Find elements by linkText using Selenium or Appium webdriver.

 * **Parameters:** `linkText` — 
 * **Returns:** A List of WebElements or null if not find any element.

### `public List<WebElement> findElementsByName(String name)`

Find elements by name using Selenium or Appium webdriver.

 * **Parameters:** `name` — 
 * **Returns:** A List of WebElements or null if not find any element.

### `public List<WebElement> findElementsByPartialLinkText(String partialLinkText)`

Find elements by partialLinkText using Selenium or Appium webdriver.

 * **Parameters:** `partialLinkText` — 
 * **Returns:** A List of WebElements or null if not find any element.

### `public List<WebElement> findElementsByTagName(String tagName)`

Find elements by tagName using Selenium or Appium webdriver.

 * **Parameters:** `tagName` — 
 * **Returns:** A List of WebElements or null if not find any element.

### `public List<WebElement> findElementsByXPath(String xPath)`

Find elements by xpath query using Selenium or Appium webdriver.

 * **Parameters:** `xPath` — 
 * **Returns:** A List of WebElements or null if not find any element.

### `@Override public void close()`

Close current window. Is an alias of closeCurrentWindow().

 * **See also:** org.openqa.selenium.WebDriver#close()

### `@Override public void get(String url)`

Load a new web page in the current browser window. This is done using an HTTP GET operation, and the method will block until the load is complete. This will follow redirects issued either by the server or as a meta-redirect from within the returned HTML. Should a meta-redirect "rest" for any duration of time, it is best to wait until this timeout is over, since should the underlying page change whilst your test is executing the results of future calls against this interface will be against the freshly loaded page. Synonym for {@link org.openqa.selenium.WebDriver.Navigation#to(String)}.

 * **Parameters:** `url` — The URL to load. It is best to use a fully qualified URL

### `@Override public String getCurrentUrl()`

Get a string representing the current URL that the browser is looking at.

 * **Returns:** The URL of the page currently loaded in the browser

### `@Override public String getPageSource()`

Get the source of the last loaded page. If the page has been modified after loading (for example, by Javascript) there is no guarantee that the returned text is that of the modified page. Please consult the documentation of the particular driver being used to determine whether the returned text reflects the current state of the page or the text last sent by the web server. The page source returned is a representation of the underlying DOM: do not expect it to be formatted or escaped in the same way as the response sent from the web server. Think of it as an artist's impression.

 * **Returns:** The source of the current page

### `@Override public String getTitle()`

The title of the current page.

 * **Returns:** The title of the current page, with leading and trailing whitespace

     stripped, or null

     if one is not already set

### `@Override public String getWindowHandle()`

Obtains the string handle be used to select the current window.

### `public String getWindowHandleByTitle(String title)`

Finds a window with "title" and returns the handle.

 * **Parameters:** `title:` — Window title to be searched.
 * **Returns:** : A window handle or null if not found.

### `public void setZoomLevelOfCurrentPage(int percentage)`

Sets the browser level of the current page on the browser by using Javascript.

 * **Parameters:** `percentage:` — [0-100] value.

### `@Override public Options manage()`

Return the manage() interface of webdriver.

 * **See also:** org.openqa.selenium.WebDriver#manage()

### `@Override public Navigation navigate()`

Return the navigate() interface of webdriver.

 * **See also:** org.openqa.selenium.WebDriver#navigate()

### `@Override public void quit()`

Quits current session.

 * **See also:** org.openqa.selenium.WebDriver#quit()

### `@Override public TargetLocator switchTo()`

Returns the switch() interface of webdriver.

 * **See also:** org.openqa.selenium.WebDriver#switchTo()

### `private WebDriver setRemoteWebDrivers(Device device, DesiredCapabilities caps) throws MalformedURLException, Exception`

Factory to create remote driver according to device's platform.

 * **Parameters:**
   * `device:` — Identify platform
   * `caps:` — Identify desired capcbilities.
 * **Returns:** : Webdriver session.
 * **Exceptions:**
   * `MalformedURLException` — 
   * `Exception` — 

### `private WebDriver setLocalWebDrivers(Browser browser) throws Exception`

Factory to create web driver according to the local platform.

 * **Parameters:** `browser` — 
 * **Returns:** 
 * **Exceptions:** `Exception` — 

### `@Override public void ClearConsole()`

Clears console output.

### `@Override public int RandomNumber(int min, int max)`

Return a random integer in range [min,max].

### `@Override public String RandomString(int size)`

Return a random string of max size.

### `@Override public void SetDebugModeOFF()`

Disables println and printf to write to console.

### `@Override public void SetDebugModeON()`

Enables println and printf to write to console.

### `@Override public boolean checkIfFileIsDownloaded(String fileName)`

Check if fileName exists in ~/Downloads folder.

### `@Override public void deleteDownloadedFileIfExists(String fileName)`

Deletes a fileName file if it exists in ~/Downloads folder.

### `@Override public boolean deleteFile(String filename)`

Deletes a fileName file.

 * **Returns:** 

### `@Override public int downloadFile(String URL, String targetFilePathname)`

Downloads a file from URL to a local file with targetFilePathname.

### `@Override public File[] findFilesByNameRegex(String nameRegex, String folder)`

Find a list of files with names matching nameRegex in folder.

### `@Override public String readFileToString(String filePath) throws IOException`

Reads the filePathname file's content and returns it in a String.

### `public void setDebugManagerOutputStream(PrintStream output)`

Allows user to change output stream device.

### `@Override public boolean waitForFileDownloaded(String fileName, long timeoutInSeconds)`

Waits for fileName file to be present in folder ~/Downloads for timeoutInSeconds seconds. After that period fails.

### `public void clear(WebElement element)`

Clears text of web element.

 * **Parameters:** `element` — 

### `public void click(WebElement element)`

Waits for a web element to be clickable and click in it.

 * **Parameters:** `element` — 

### `public void click(By locator)`

Waits for an element to be clickable located using By and click in it.

 * **Parameters:** `locator` — 

### `public void activateApp(String bundleId)`

driver.activateApp('com.apple.Preferences'); driver.activateApp('io.appium.android.apis'); https://appium.io/docs/en/commands/device/app/activate-app/

 * **Parameters:** `bundleId` — 

### `public void installApp(String appPath)`

Install the given app onto the device installApp("/Users/johndoe/path/to/app.apk"); https://appium.io/docs/en/commands/device/app/install-app/

 * **Parameters:** `appPath` — 

### `public void launchApp()`

Launch the app-under-test on the device. If the app-under-test (AUT) is closed, or backgrounded, it will launch it. If the AUT is already open, it will background it and re-launch it. iOS tests with XCUITest can also use the mobile: launchApp method. See detailed documentation. launchApp(); https://appium.io/docs/en/commands/device/app/launch-app/

 * **Returns:** 

### `public void closeApp()`

Close an app on device https://appium.io/docs/en/commands/device/app/close-app/

### `public Map<String, String> getAppStringMap()`

Get app strings https://appium.io/docs/en/commands/device/app/get-app-strings/

 * **Returns:** 

### `public Map<String, String> getAppStringMap(String language)`

Get app strings https://appium.io/docs/en/commands/device/app/get-app-strings/

 * **Returns:** 

### `public Map<String, String> getAppStringMap(String language, String stringFile)`

Get app strings https://appium.io/docs/en/commands/device/app/get-app-strings/

 * **Returns:** 

### `public WebDriver context(String name)`

Switch the focus of future commands for this driver to the context with the given name. https://www.selenium.dev/selenium/docs/api/java/org/openqa/selenium/ContextAware.html

 * **Parameters:** `name` — 
 * **Returns:** 

### `public Set<String> getContextHandles()`

Get contexts for Hybrid Apps.

 * **Returns:** ContextNames: Obtained contexts from Android driver.

### `public String getContextHandle()`

Get contexts for Hybrid Apps.

 * **Returns:** ContextNames: Obtained contexts from Android driver.

### `public void executeJsScript(String script, java.lang.Object... args)`

Execute a JavaScript script. Please refer to "https://www.selenium.dev/selenium/docs/api/java/org/openqa/selenium/remote/server/handler/ExecuteScript.html"

 * **Parameters:**
   * `script` — 
   * `args` — 

### `public void executeAsynchromousJsScript(String script, String args)`

Execute an asynchronous JavaScript script.

 * **Parameters:**
   * `script` — 
   * `args` — 

### `public String getValue(By by)`

Get Value of an element located by.

 * **Parameters:** `by` — 

### `public String getDeviceTime()`

Gets the mobile device time.

 * **Returns:** 

### `public void setDeviceLocation(double latitude, double longitude, double altitude)`

Override the current physical device's location.

 * **Parameters:**
   * `latitude` — 
   * `longitude` — 
   * `altitude` — 

### `public Location getDeviceLocation()`

Gets the physical location of the device.

 * **Returns:** 

### `public void getScreenshotAs(String fileWithPath) throws Exception`

Gets an screen snapshot and saves to a file.

 * **Parameters:** `fileWithPath:` — Pathname of the file to be generated.

### `public void getScreenSnapshotWithDate(String name) throws Exception`

Takes an screenshot and leaves it in file named TestResults\Name-Date.png

 * **Parameters:** `Name:` — The name you want to recognize.
 * **Exceptions:** `Exception` — 

### `public boolean isAppInstalled(String bundleId)`

Check whether the specified app is installed on the device isAppInstalled("com.example.AppName"); https://appium.io/docs/en/commands/device/app/is-app-installed/

 * **Parameters:** `bundleId` — 
 * **Returns:** 

### `public ApplicationState queryAppState(String bundleId)`

Gets the state of a mobile app.

 * **Parameters:** `bundleId` — 
 * **Returns:** 

### `public boolean removeApp(String bundleId)`

Removes app from mobile device.

 * **Parameters:** `bundleId` — 
 * **Returns:** 

### `public void resetApp()`

Resets settings of a mobile app.

### `public void runAppInBackground(Duration duration)`

Runs an app in background on mobile device.

 * **Parameters:** `duration` — 

### `public boolean terminateApp(String bundleId)`

Terminates a mobile app.

 * **Parameters:** `bundleId` — 
 * **Returns:** 

### `public boolean isBrowser()`

https://appium.github.io/java-client/io/appium/java_client/HasSessionDetails.html

 * **Returns:** 

### `@Override public boolean isDisplayed()`

https://appium.github.io/java-client/io/appium/java_client/HasSessionDetails.html

 * **Returns:** 

### `@Override public boolean isEnabled()`

https://appium.github.io/java-client/io/appium/java_client/HasSessionDetails.html

 * **Returns:** 

### `@Override public boolean isSelected()`

https://appium.github.io/java-client/io/appium/java_client/HasSessionDetails.html

 * **Returns:** 

### `public void sendKeys(By locator, String keys)`

Simulates typing Keys over an editable element located By.

 * **Parameters:**
   * `locator` — 
   * `keys` — 

### `public void sendKeys(WebElement textBox, String keys)`

Simulates typing Keys over an editable element located By.

 * **Parameters:**
   * `locator` — 
   * `keys` — 

### `public String getCssValue(WebElement element, String propertyName)`

Get the value of a given CSS property. Color values should be returned as rgba strings, so, for example if the "background-color" property is set as "green" in the HTML source, the returned value will be "rgba(0, 255, 0, 1)".

Note that shorthand CSS properties (e.g. background, font, border, border-top, margin, margin-top, padding, padding-top, list-style, outline, pause, cue) are not returned, in accordance with the <a href= "http://www.w3.org/TR/DOM-Level-2-Style/css.html#CSS-CSSStyleDeclaration">DOM CSS2 specification</a> - you should directly access the longhand properties (e.g. background-color) to access the desired values.

 * **Parameters:** `propertyName` — the css property name of the element
 * **Returns:** The current, computed value of the property.

### `public Point getLocation(WebElement element)`

Where on the page is the top left-hand corner of the rendered element?

 * **Returns:** A point, containing the location of the top left-hand corner of the

     element

### `public void submit(WebElement element)`

If this current element is a form, or an element within a form, then this will be submitted to the remote server. If this causes the current page to change, then this method will block until the new page is loaded.

 * **Exceptions:** `NoSuchElementException` — If the given element is not within a form

### `void setTimeouts(long timeOutInSeconds)`

Establish a unified timeout parameter for implicit waits, page loads and javascripts.

 * **Parameters:** `timeOutInSeconds` — 

### `long getTimeouts()`

Get a unified timeout parameter for implicit waits, page loads and javascripts.

 * **Parameters:** `timeOutInSeconds` — 

### `public String createWindow()`

Creates a new window, selects it and returns the handler.

 * **Parameters:** `windowHandle` — 

### `public void selectWindow(String windowHandle)`

Select the window referred by the window handle.

 * **Parameters:** `windowHandle` — 

### `public String waitForNewWindow()`

Waits for a new window to be opened and returns its handle during timeOutInSeconds.

 * **Returns:** 

### `public String waitForNewWindow(long timeoutSeconds)`

Waits for a new window to be opened and returns its handle.

 * **Returns:** 

### `public void waitForNWindows(int NWindows)`

Waits until the number of opened windows is equal to NWindows.

### `public void waitForNWindows(int NWindows, long timeoutSeconds)`

Waits until the number of opened windows is equal to NWindows.

### `public void closeCurrentWindow()`

Close the selected window. Please refer to "https://www.selenium.dev/selenium/docs/api/java/com/thoughtworks/selenium/webdriven/commands/Close.html"

### `public String getText(WebElement element) throws Exception`

Get Text of a web element.

 * **Parameters:** `element` — 
 * **Exceptions:** `Exception` — 

### `public String getText(By by) throws Exception`

Get Text of an element located by.

 * **Parameters:** `by` — 
 * **Exceptions:** `Exception` — 

### `public String getAttribute(By by, String attributeName) throws Exception`

Get Attribute of an element located by.

 * **Parameters:**
   * `by` — 
   * `attributeName` — 
 * **Exceptions:** `Exception` — 

### `public void setAttributeValue(By by, String attributeName, String value)`

Sets the value of an attribute.

 * **Parameters:**
   * `by` — 
   * `attributeName` — 
   * `value` — 
 * **Returns:** Fails on attribute not found or other condition.

### `public void selectFrameByHandle(int frameHandle) throws InterruptedException`

Waits for a frame by handle is available and switch to it.

 * **Parameters:** `frameHandle` — 
 * **Exceptions:** `InterruptedException` — 

### `public void selectFrameByLocator(By frameLocator) throws InterruptedException`

Waits for a frame using By reference is available and switch to it.

 * **Parameters:** `frameLocator` — 
 * **Exceptions:** `InterruptedException` — 

### `public void selectFrameById(String frameID)`

Waits for a frame using frameId (string) is available and switch to it.

 * **Parameters:** `frameId` — 
 * **Exceptions:** `InterruptedException` — 

### `public void clickJS(By locator)`

Click in a clickable element located using By and bypassing webdriver using js executor.

 * **Parameters:** `locator` — 

### `public void clickJS(WebElement element)`

Click in a clickable web element bypassing webdriver using js executor.

 * **Parameters:** `locator` — 

### `public void clickUsingActions(By locator)`

Click in a element located using webdriver Actions.

 * **Parameters:** `locator` — 

### `public void doubleClick(By locator)`

Double Click in a element located by locator using webdriver Actions. This method doesn't wait for element clickable but visible.

 * **Parameters:** `locator` — 

### `public void doubleClick(WebElement webElement)`

Double Click in a element located by locator using webdriver Actions.

 * **Parameters:** `webElement` — 

### `public void mouseOver(By locator)`

MouseOver in a element located using webdriver Actions.

 * **Parameters:** `locator` — 

### `public void mouseOut(By locator)`

MouseOut in a element located using webdriver Actions.

 * **Parameters:** `locator` — 

### `public void dragAndDrop(WebElement sourceObject, WebElement targetObject)`

DragAndDrop sourceObject over targetObject.

 * **Parameters:**
   * `sourceObject` — 
   * `targetObject` — 

### `public void clickAt(By locator, int x, int y)`

ClickAt in a clickable element located using By at position (x,y).

 * **Parameters:** `locator` — 

### `public void waitForElementPresent(By locator)`

Waits for an element to be present and fail if not found on timeOutInSeconds.

 * **Parameters:** `locator` — By of the element.

### `public boolean waitForElementPresent(By locator, long timeout)`

Waits for an element to be present and not fail if not found on timeout, instead it will return true or false.

 * **Parameters:**
   * `locator` — 
   * `timeout` — max time to wait for element to be visible.
 * **Returns:** true if element is visible!!! false if element is not visible.

### `public void waitForElementVisible(By locator)`

Waits for an element to be visible and fail if not found on timeOutInSeconds.

 * **Parameters:** `locator` — 

### `public boolean waitForElementVisible(By locator, long timeout)`

Waits for an element to be visible and not fail if not found on timeout, instead it will return true or false.

 * **Parameters:**
   * `locator` — 
   * `timeout` — max time to wait for element to be visible.
 * **Returns:** true or false depending on finding the element in timeout seconds.

### `public boolean waitForElementVisible(WebElement webElement, long timeout)`

Waits for an element to be visible and not fail if not found on timeout, instead it will return true or false.

 * **Parameters:**
   * `webElement` — 
   * `timeout` — max time to wait for element to be visible.
 * **Returns:** true or false depending on finding the element in timeout seconds.

### `public void waitForElementVisible(WebElement webElement)`

Waits for an element to be visible and fail if not found on timeOutInSeconds.

 * **Parameters:** `webElement` — 

### `public void waitForTextInElement(String text, By locator)`

Waits for text in element.

 * **Parameters:**
   * `text:` — Text to wait for
   * `locator:` — Locator to element.
 * **Exceptions:** `WebDriverException` — when not found in timeoutInSeconds.

### `public boolean waitForTextInElement(String text, By locator, long timeout)`

Waits for text in element.

 * **Parameters:**
   * `text:` — Text to wait for
   * `locator:` — Locator to element.
   * `timeout:` — Time to wait for.
 * **Returns:** true if text is found on element before timeout seconds.

### `public void waitForTextInPage(String text)`

Waits for text in page to be visible.

 * **Parameters:** `text:` — Text to wait for

### `public void clickOKOnAlert()`

Waits for alert present and Clicks OK if present during timeout period.

### `public void clickCancelOnAlert()`

Waits for alert present and Clicks CANCEL if present during timeout period.

### `public String getTextOfAlert()`

Waits for alert present and gets the inner text to a String.

 * **Returns:** String

### `public void typeTextOnAlert(String text)`

Writes an string on the alert msg.

 * **Parameters:** `text` — 

### `public boolean waitForAlertPresent(long timeOutInSeconds)`

Waits for alert present during timeOutInSeconds period.

 * **Parameters:** `timeOutInSeconds` — 
 * **Returns:** 

### `public void highlightElement(WebElement element)`

Highlights WebElement if debug mode is ON.

 * **Parameters:** `element` — 

### `public void selectOptionByVisibleText(By selectObject, String VisibleText)`

Selects an option from by using VisibleText.

 * **Parameters:**
   * `selectObject` — 
   * `VisibleText` — 

### `public void selectOptionByIndex(By by, int index)`

Selects an option from by using integer index.

 * **Parameters:**
   * `by` — 
   * `index` — 

### `public void selectOptionByValue(By by, String value)`

Selects an option from by using current value.

 * **Parameters:**
   * `by` — 
   * `value` — 

### `public void waitForPageToLoad()`

Waits for a a full page load by reading document.readyState.

### `public void waitForElementInvisibility(By by)`

Waits for timeOutInSeconds till element by is invisible, fails on timeout period expired.

 * **Parameters:** `by` — 

### `public void waitForElementInvisibility(WebElement element)`

Waits for timeOutInSeconds till element is invisible, fails on timeout period expired.

 * **Parameters:** `element` — 

### `public void waitForElementToBeClickable(By by)`

Waits for timeOutInSeconds till element is clickable, fails on timeout period expired.

 * **Parameters:** `element` — 

### `public boolean waitForWebElementSelected(By chkDO, long timeOut)`

Waits for timeOutInSeconds till element is selected, fails on timeout period expired.

 * **Parameters:** `element` — 

### `public void back()`

Move back a single "item" in the browser's history.

### `public void forward()`

Move a single "item" forward in the browser's history. Does nothing if we are on the latest page viewed.

### `public void to(String url)`

Load a new web page in the current browser window. This is done using an HTTP GET operation, and the method will block until the load is complete. This will follow redirects issued either by the server or as a meta-redirect from within the returned HTML. Should a meta-redirect "rest" for any duration of time, it is best to wait until this timeout is over, since should the underlying page change whilst your test is executing the results of future calls against this interface will be against the freshly loaded page.

 * **Parameters:** `url` — The URL to load. It is best to use a fully qualified URL

### `public void to(URL url)`

Overloaded version of {@link #to(String)} that makes it easy to pass in a URL.

 * **Parameters:** `url` — URL

### `public void refresh()`

Refresh the current page

### `public void addCookie(Cookie cookie)`

Add a specific cookie. If the cookie's domain name is left blank, it is assumed that the cookie is meant for the domain of the current document.

 * **Parameters:** `cookie` — The cookie to add.

### `public void deleteCookieNamed(String name)`

Delete the named cookie from the current domain. This is equivalent to setting the named cookie's expiry date to some time in the past.

 * **Parameters:** `name` — The name of the cookie to delete

### `public void deleteCookie(Cookie cookie)`

Delete a cookie from the browser's "cookie jar". The domain of the cookie will be ignored.

 * **Parameters:** `cookie` — nom nom nom

### `public void deleteAllCookies()`

Delete all the cookies for the current domain.

### `public Set<Cookie> getCookies()`

Get all the cookies for the current domain. This is the equivalent of calling "document.cookie" and parsing the result

 * **Returns:** A Set of cookies for the current domain.

### `public Cookie getCookieNamed(String name)`

Get a cookie with a given name.

 * **Parameters:** `name` — the name of the cookie
 * **Returns:** the cookie, or null if no cookie with the given name is present

### `public Timeouts implicitlyWait(long time, TimeUnit unit)`

Specifies the amount of time the driver should wait when searching for an element if it is not immediately present.

When searching for a single element, the driver should poll the page until the element has been found, or this timeout expires before throwing a {@link NoSuchElementException}. When searching for multiple elements, the driver should poll the page until at least one element has been found or this timeout has expired.

Increasing the implicit wait timeout should be used judiciously as it will have an adverse effect on test run time, especially when used with slower location strategies like XPath.

 * **Parameters:**
   * `time` — The amount of time to wait.
   * `unit` — The unit of measure for {@code time}.
 * **Returns:** A self reference.

### `public Timeouts setScriptTimeout(long time, TimeUnit unit)`

Sets the amount of time to wait for an asynchronous script to finish execution before throwing an error. If the timeout is negative, then the script will be allowed to run indefinitely.

 * **Parameters:**
   * `time` — The timeout value.
   * `unit` — The unit of time.
 * **Returns:** A self reference.
 * **See also:** JavascriptExecutor#executeAsyncScript(String, Object...)

### `public Timeouts pageLoadTimeout(long time, TimeUnit unit)`

Sets the amount of time to wait for a page load to complete before throwing an error. If the timeout is negative, page loads can be indefinite.

 * **Parameters:**
   * `time` — The timeout value.
   * `unit` — The unit of time.
 * **Returns:** A Timeouts interface.

### `public WebDriver switchToFrame(int index)`

Select a frame by its (zero-based) index. Selecting a frame by index is equivalent to the JS expression window.frames[index] where "window" is the DOM window represented by the current context. Once the frame has been selected, all subsequent calls on the WebDriver interface are made to that frame.

 * **Parameters:** `index` — (zero-based) index
 * **Returns:** This driver focused on the given frame
 * **Exceptions:** `NoSuchFrameException` — If the frame cannot be found

### `public WebDriver switchToFrame(String nameOrId)`

Select a frame by its name or ID. Frames located by matching name attributes are always given precedence over those matched by ID.

 * **Parameters:** `nameOrId` — the name of the frame window, the id of the &lt;frame&gt; or

     &lt;iframe&gt;

     element, or the (zero-based) index
 * **Returns:** This driver focused on the given frame
 * **Exceptions:** `NoSuchFrameException` — If the frame cannot be found

### `public WebDriver switchToFrame(WebElement frameElement)`

Select a frame using its previously located {@link WebElement}.

 * **Parameters:** `frameElement` — The frame element to switch to.
 * **Returns:** This driver focused on the given frame.
 * **Exceptions:**
   * `NoSuchFrameException` — If the given element is neither an

     IFRAME nor a FRAME element.
   * `StaleElementReferenceException` — If the WebElement has gone stale.
 * **See also:** WebDriver#findElement(By)

### `public WebDriver switchToParentFrame()`

Change focus to the parent context. If the current context is the top level browsing context, the context remains unchanged.

 * **Returns:** This driver focused on the parent frame

### `public WebDriver switchToWindow(String nameOrHandle)`

Switch the focus of future commands for this driver to the window with the given name/handle.

 * **Parameters:** `nameOrHandle` — The name of the window or the handle as returned by

     {@link WebDriver#getWindowHandle()}
 * **Returns:** This driver focused on the given window
 * **Exceptions:** `NoSuchWindowException` — If the window cannot be found

### `public WebDriver switchToDefaultContent()`

Selects either the first frame on the page, or the main document when a page contains iframes.

 * **Returns:** This driver focused on the top window/first frame.

### `public WebElement switchToActiveElement()`

Switches to the element that currently has focus within the document currently "switched to", or the body element if this cannot be detected. This matches the semantics of calling "document.activeElement" in Javascript.

 * **Returns:** The WebElement with focus, or the body element if no element with

     focus can be

     detected.

### `public Alert switchToAlert()`

Switches to the currently active modal dialog for this particular driver instance.

 * **Returns:** A handle to the dialog.
 * **Exceptions:** `NoAlertPresentException` — If the dialog cannot be found

### `public List<String> getAvailableEngines()`

All available engines on the machine. To use an engine, it has to be activated.

 * **Returns:** list of available IME engines.
 * **Exceptions:** `ImeNotAvailableException` — if the host does not support IME.

### `public String getActiveEngine()`

Get the name of the active IME engine. The name string is platform-specific.

 * **Returns:** name of the active IME engine.
 * **Exceptions:** `ImeNotAvailableException` — if the host does not support IME.

### `public boolean isActivated()`

Indicates whether IME input active at the moment (not if it's available).

 * **Returns:** true if IME input is available and currently active, false otherwise.
 * **Exceptions:** `ImeNotAvailableException` — if the host does not support IME.

### `public void deactivate()`

De-activate IME input (turns off the currently activated engine). Note that getActiveEngine may still return the name of the engine but isActivated will return false.

 * **Exceptions:** `ImeNotAvailableException` — if the host does not support IME.

### `public void activateEngine(String engine)`

Make an engines that is available (appears on the list returned by getAvailableEngines) active. After this call, the only loaded engine on the IME daemon will be this one and the input sent using sendKeys will be converted by the engine. Note that this is a platform-independent method of activating IME (the platform-specific way being using keyboard shortcuts).

 * **Parameters:** `engine` — name of engine to activate.
 * **Exceptions:**
   * `ImeNotAvailableException` — if the host does not support IME.
   * `ImeActivationFailedException` — if the engine is not available or if

     activation failed

     for other reasons.

### `public void setWindowSize(Dimension targetSize)`

Set the size of the current window. This will change the outer window dimension, not just the view port, synonymous to window.resizeTo() in JS.

 * **Parameters:** `targetSize` — The target size.

### `public void setPosition(Point targetPosition)`

Set the position of the current window. This is relative to the upper left corner of the screen, synonymous to window.moveTo() in JS.

 * **Parameters:** `targetPosition` — The target position of the window.

### `public Dimension getCurrentWindowSize()`

Get the size of the current window. This will return the outer window dimension, not just the view port.

 * **Returns:** The current window size.

### `public Point getPosition()`

Get the position of the current window, relative to the upper left corner of the screen.

 * **Returns:** The current window position.

### `public void maximize()`

Maximizes the current window if it is not already maximized

### `public void fullscreen()`

Fullscreen the current window if it is not already fullscreen

### `@Beta`

LOGS: Gets the {@link Logs} interface used to fetch different types of logs.



To set the logging preferences {@link LoggingPreferences}.

 * **Returns:** A Logs interface.

### `public LogEntries getLogEntries(String logType)`

Fetches available log entries for the given log type.

Note that log buffers are reset after each call, meaning that available log entries correspond to those entries not yet returned for a given log type. In practice, this means that this call will return the available log entries since the last call, or from the start of the session.

For more info on enabling logging, look at {@link LoggingPreferences}.

 * **Parameters:** `logType` — The log type.
 * **Returns:** Available log entries for the specified log type.

### `public Set<String> getAvailableLogTypes()`

Queries for available log types.

 * **Returns:** A set of available log types.

### `@Override public Set<String> getWindowHandles()`

Obtains a set of handles for all the current windows.

 * **Returns:** 

### `public WebDriver getDriver()`

Gets the current session of webdriver.

 * **Returns:** 

### `public void setDriver(WebDriver driver)`

Allows to change the current session of webdriver (Dependency injection).

 * **Returns:** 

### `public long getTimeOutInSeconds()`

Gets the current default timeout parameter in seconds.

 * **Returns:** 

### `public void setTimeOutInSeconds(long timeOutInSeconds)`

Sets the current default timeout parameter in seconds.

 * **Returns:** 

### `public BrowserStack getBrowserStack()`

Gets the current BrowserStack object created by Markito.

 * **Returns:** 

### `public void setBrowserStack(BrowserStack browserStack)`

Sets the current BrowserStack object created by Markito.

 * **Returns:** 

### `public String getWebElementIdentification(WebElement element)`

Get a simplified string to represent a WebElement.

 * **Parameters:** `element` — 
 * **Returns:** 