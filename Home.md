![Markito logo](https://github.com/mguerrer/Markito/blob/main/images/Markito-100.png)
# Markito v0.7
Markito is a Selenium/Appium Webdriver wrapper written in Java to make easiest:

**1. Support web, native and hybrid app automation on different platforms.**
   * Automator can run SAME script for WEB App on browsers (Chrome, Firefox, Edge, IE, Safari) running over Windows, Linux, Android and iOS. _Implemented in v0.7_
   * Automator can run SAME script for NATIVE (or HYBRYD) App for Windows, Android and iOS. _v0.8_

**2. Make coding simple, maintainable, concise and readable.**
   * Automator can write test cases using script style in the form [command, element] 

   This wrapper has been designed to extend script style using [Selenese](https://ui.vision/rpa/docs/selenium-ide) alike commands. Similar ideas can be found on framework [Helium](https://github.com/mherrmann/selenium-python-helium) and [Easyium](https://pypi.org/project/easyium/) for Python.

   * Automator can use a simplified timeout management. 
   
W3C webdriver standard provides timeout management at session level, page level, JS script level and element level (implicit and explicit). Markito uses a single implicit timeout parameter to set all levels. _Implemented in v0.7_

   * Automator can use extensions to webdriver and appium driver: 

>>  **Access shadow elements**: Selenium 3.14 does not support to search for elements in shadows roots.   Markito incorporates the usage of sukgu's automation library [shadow-automation-selenium](https://github.com/sukgu/shadow-automation-selenium/wiki) to add this support.

>>  **Web add ons**: Webdriver provides some very generic functionality to drive a web browser, however some common tasks, does not have a method, instead you have to write it down.   Examples includes `DragAndDrop`, `Click an element using Javascript to bypass visibility issues`, `getWindowHandleByTitle`.  Markito adds some extra methods to make you productive. Read more in [Documentation](https://github.com/mguerrer/Markito/wiki/6-MarkitoWebApp-methods)


**3. Improved maintenance and usage through:**
   * Isolation of test code from changes on Java, Selenium and Appium frameworks providing an extra layer of abstraction.
   * Automatic drivers update and download during local testing. _Implemented in v0.7_
   * Easy debug: Colorful text logging in console and highlighting for web elements helps on rapid debug.  Both can be disabled for runtime. _Implemented in v0.7_
   * Flakyness reduction with multiple locators and retry disciplines. _v1.0_
   * Garbage collection and thread safety. _v1.0_
   * Native support for cloud browsers and devices providers:
      * Browserstack support. _Implemented in v0.7_
      * Saucelabs support. (TBD)
      * Others

It is an implementation of the [Bot pattern](https://www.selenium.dev/documentation/test_practices/design_strategies/#bot-pattern) Inspired by Selenese concise grammar and written in Java 11, using Selenium Java client 3.141.59, and Appium client 6.0.0.  
Testing has been made in local Windows 10/Ubuntu and Chrome browser, also Android and iOS by using BrowserStack.

## Sponsors
This project is tested using [BrowserStack](https://www.browserstack.com/) on Web and Mobile automation.

![BrowserStack](https://github.com/mguerrer/Markito/blob/main/images/browserstacklogo.png)

## Code repositories
* [Markito](https://github.com/mguerrer/Markito)
* [Markito Samples](https://github.com/mguerrer/Markito-Java-Samples)

## Latest release
[v0.7](https://github.com/mguerrer/Markito/packages/1779031?version=0.7)

## Documentation
Please review the information we are providing:
* [1-About Markito](https://github.com/mguerrer/Markito/wiki/1-About-Markito)
* [2-Getting started with Markito](https://github.com/mguerrer/Markito/wiki/2-Getting-started-with-Markito)
* [3-Debugging with Markito](https://github.com/mguerrer/Markito/wiki/3-Debugging-with-Markito)
* [4-Samples](https://github.com/mguerrer/Markito/wiki/4-Samples)
* [5-Managing devices in Markito](https://github.com/mguerrer/Markito/wiki/5-Managing-devices-in-Markito)