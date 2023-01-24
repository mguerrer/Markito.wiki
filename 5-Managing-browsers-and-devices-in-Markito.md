Markito provides some COTS pre-defined browsers and devices objects to help you on easy coding.

## Browser management
### Browsers enum type
This type helps on avoiding typo errors on writing browser names on different drivers.
<pre><code>
/** Enum type for browser names.  Use it to avoid typing errors.*/
public enum Browsers {
    CHROME("Chrome"), EDGE("Edge"), FIREFOX("Firefox"), IE("Internet Explorer"), SAFARI("Safari");
.....
}
</code></pre>
For full code see [HERE](https://github.com/mguerrer/Markito/blob/main/src/main/java/cl/set/markito/framework/browsers/Browsers.java)
### The Browser interface
This interface abstracts the definition of a browser that only contains a name at very least.
<pre><code>
public interface Browser {
    public Browsers getName();
}
</code></pre>

An specific browser is then defined as:

<pre><code>
public final class Chrome implements Browser {
    public final Browsers name = Browsers.CHROME;
    public Browsers getName() {
        return name;
    }
}
</code></pre>

### Using and defining browsers
Markito provides support to the following providing the following objects that you can use directly in your tests:
<pre><code>
        public final static Browser CHROME_BROWSER  = new Chrome();
        public final static Browser EDGE_BROWSER    = new Edge();
        public final static Browser IE_BROWSER      = new IE();
        public final static Browser FIREFOX_BROWSER = new Firefox();
        public final static Browser SAFARI_BROWSER  = new Safari();
</code></pre>

## Device management
A device represents a physical/emulated machine running an Operating system.  We name those in two categories, desktops and mobiles.
### abstract class Device 
This abstract class define the attributes for every device.
<code><pre>
public abstract class Device {
    public String providerURL = "";
    public String name = "";
    public OS platform = null;
    public String platform_version = "";
// .... some getters and setters..
}
</code></pre>
In this class OS is a type defined as:
<pre><code>
public enum OS {
    WINDOWS("Windows"), LINUX("Linux"), OSX("OS X"), ANDROID("Android"), IOS("iOS"), CURRENT("");
// .... some getters and setters..
}
</code></pre>
Markito provides some OS objects to start testing using Browserstack or a local Appium server.   These objects are:
<pre><code>
        public final static Device  GOOGLEPIXEL3_DEVICE = new GooglePixel3();
        public final static Device  IPHONE11PRO_DEVICE  = new iPhone11Pro();
        public final static Device  LOCAL_COMPUTER_DEVICE = new LocalComputer();
        public final static Device  WINDOWS10_COMPUTER_DEVICE = new Windows10();
        public final static Device  WINDOWS11_COMPUTER_DEVICE = new Windows11();
        public final static Device  MAC_VENTURA_COMPUTER_DEVICE = new MacVentura();
</code></pre>

## Open a browser session in a device
Markito provides a single methods to start and close sessions by using a high level definition of browsers and devices.

### Opening and closing sessions
This method receives a browser and a device and a browser and creates a Webdriver session.   There are two different uses cases.
#### Local testing
In this case, the test will be executed on local machine using webdriver processes.   The execution will create those processes.   In this case you can use provided LOCAL_COMPUTER_DEVICE, Markito will figure out how to handle the needed browser.

#### Remote testing
Now you are attempting to use an existing webdriver server (Selenium or Appium, local or in cloud) to start a session.   In this case, Markito will use the property `providerURL` to attempt to get a session.

### openBrowserSessionInDevice method
This method is intended to use webdriver to handle web sessions in all kind of devices.  It returns the driver or fails interrupting execution.
<pre><code>
public WebDriver openBrowserSessionInDevice(Browser browser, Device device) 
</code></pre>

### closeWebSessionInDevice method
This method close all windows and quit the session on remote server.
<pre><code>
void closeWebSessionInDevice()
</code></pre>


