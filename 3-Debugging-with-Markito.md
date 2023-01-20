One of the key features of Markito is the easiness of debug your tests.  To allow that uses the following practices:
* **Fail on first place**:  Markito stop execution on the first error, avoiding to make you review further steps.  Markito handles interrupts and provide red text to inform you the failure and the step or element that produced the event.
* **Easy setup and hide**:  Markito provides two methods to enable/disabled the logging messages, <code>SetDebugModeON()</code>(default) and <code>SetDebugModeOFF()   </code>.

## Running in Visual Studio Code
![](https://github.com/mguerrer/Markito/blob/main/images/Debug%20in%20VS%20Code.png)

## Debugging execution
Markito provides a very simple logging in console that indicates you all the commands and values executed on the browser driver during execution to help you on debug on any platform you are running your automation.

### Example of output

Markito WebDriver started.

Creating Markito WEB session on browser Chrome on device iPhone 11 Pro iOS

Capabilities: 

-browserstack.appium_version:1.21.0

-browserstack.deviceName:iPhone 11 Pro

-browserstack.idleTimeout:30

-browserstack.local:false

-browserstack.osVersion:15

ene. 13, 2023 10:57:40 A. M. org.openqa.selenium.remote.ProtocolHandshake createSession

INFORMACIÓN: Detected dialect: W3C

Get [https://www.google.cl]...done!!!

SendKeys Markito to object By.name: q...done!

Finding elements By.tagName: h3...found 12 elements.

Markito's Bar & Grill - Warrenville, IL

Markito (@markito_pr) • Instagram photos and videos

Markito Fitness & Nutrition: Helping You Achieve Greater Health

Markito - Themes - WordPress.org
