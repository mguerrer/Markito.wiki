Markito provides some COTS pre-defined browsers and devices objects to help you on easy coding.

## Open a browser session in a device
Markito provides a single methods to start and close sessions by using a high level definition of browsers and devices.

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
<code><pre>
public final class Chrome implements Browser {
    public final Browsers name = Browsers.CHROME;
    public Browsers getName() {
        return name;
    }
}
</code></pre>

### Using and defining browsers
Markito provides support to the following providing the following objects that you can use directly in your tests:
<code><pre>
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
<code><pre>
public enum OS {
    WINDOWS("Windows"), LINUX("Linux"), OSX("OS X"), ANDROID("Android"), IOS("iOS"), CURRENT("");
// .... some getters and setters..
}
</code></pre>
### openBrowserSessionInDevice method
<pre><code>
public WebDriver openBrowserSessionInDevice(Browser browser, Device device) 
</code></pre>