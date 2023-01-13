# Testing a web app multi-browser on different desktop and Mobile platforms with Markito

One of the most challenging _automation use cases_ appears when you need to check your web app on different browsers and platforms.  In this example we can taste how simple and maintainable this task can be done using Markito, providing a _single script capable to run on the following platforms and browsers_ provided by BrowserStack:
* **Browsers**:  Chrome, Edge, Firefox, Internet Explorer,Safari.
* **Desktops**: Windows (Local), Windows 10, Windows 11, Mac Ventura.
* **Mobile**: Google Pixel 3 (Android), iPhone 11 Pro (iOS)

Markito seamlessly uses Selenium (3.14) and Appium (client 6.0.0) behind the scenes the help you on concentrate on writing your workflows across your web app.   This example is build on Java 11 with JUnit 5.

<pre><code>
public class MultiBrowserTests extends MarkitoWebDriver {
    
    @ParameterizedTest
    @MethodSource("webScenarios")
    void GoogleSearchTest(Browser browser, Device device) throws Exception {
        
        // Arrange
        setAutomaticDriverDownload(true); // Adds automatic driver download on local machine
        setDriver(openBrowserSessionInDevice(browser, device)); // Open web session on device
        get("https://www.google.cl");
        // Act
        By queryTextBox = By.name("q"); // Do the query in Google search
        sendKeys(queryTextBox, "Markito" + Keys.ENTER);
        // Get screenshot as GoogleSearchTest-20230111T171104751078.png on TestResults folder.
        getScreenSnapshotWithDate("GoogleSearchTest"); 

        List<WebElement> results = findElements(By.tagName("h3")); // Print found titles
        for (WebElement result : results) {
            println(result.getText());
        }
        // Assert
        Assert.assertTrue("FAILED", results.size() > 0);
    }
    @AfterEach
    void tearDown() throws Exception {
        closeWebSessionInDevice();
    }

     /**
     * Provides test scenarios for multi-browser and multi-platform testing.
     */
    private static Stream<Arguments> webScenarios() {
        return Stream.of(
            Arguments.of(CHROME_BROWSER, LOCAL_COMPUTER_DEVICE),
            Arguments.of(FIREFOX_BROWSER, LOCAL_COMPUTER_DEVICE),
            Arguments.of(IE_BROWSER, LOCAL_COMPUTER_DEVICE),
            Arguments.of(EDGE_BROWSER, LOCAL_COMPUTER_DEVICE),

            Arguments.of(CHROME_BROWSER, WINDOWS10_COMPUTER_DEVICE),
            Arguments.of(FIREFOX_BROWSER, WINDOWS10_COMPUTER_DEVICE),
            Arguments.of(IE_BROWSER, WINDOWS10_COMPUTER_DEVICE),
            Arguments.of(EDGE_BROWSER, WINDOWS10_COMPUTER_DEVICE),

            Arguments.of(CHROME_BROWSER, WINDOWS11_COMPUTER_DEVICE),
            Arguments.of(FIREFOX_BROWSER, WINDOWS11_COMPUTER_DEVICE),
            Arguments.of(IE_BROWSER, WINDOWS11_COMPUTER_DEVICE),
            Arguments.of(EDGE_BROWSER, WINDOWS11_COMPUTER_DEVICE),

            Arguments.of(CHROME_BROWSER, MAC_VENTURA_COMPUTER_DEVICE),
            Arguments.of(FIREFOX_BROWSER, MAC_VENTURA_COMPUTER_DEVICE),
            Arguments.of(SAFARI_BROWSER, MAC_VENTURA_COMPUTER_DEVICE),
            Arguments.of(EDGE_BROWSER, MAC_VENTURA_COMPUTER_DEVICE),

            Arguments.of(CHROME_BROWSER, IPHONE11PRO_DEVICE),
            Arguments.of(FIREFOX_BROWSER, IPHONE11PRO_DEVICE),
            Arguments.of(SAFARI_BROWSER, IPHONE11PRO_DEVICE),
            Arguments.of(EDGE_BROWSER, IPHONE11PRO_DEVICE),
            Arguments.of(CHROME_BROWSER, GOOGLEPIXEL3_DEVICE),
            Arguments.of(FIREFOX_BROWSER, GOOGLEPIXEL3_DEVICE),
            Arguments.of(EDGE_BROWSER, GOOGLEPIXEL3_DEVICE)
        );
    }
}
</code></pre>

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
