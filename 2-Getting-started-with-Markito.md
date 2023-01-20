In order to use Markito in your machine you will need to prepare following next steps:
## Software requisites
1. Windows 10 or 11, Linux, Mac.
2. Java SDK 11+.
3. [Maven](https://maven.apache.org/install.html).
4. Browsers Chrome, Edge, Firefox, IE.

## Preparing for run
Please download this repository using <code>git clone https://github.com/mguerrer/Markito.git</code> in a local folder.

Please do the following:
1. You will need a [Browserstack](https://www.browserstack.com/) account to run some tests and samples. If you don't have an account, please create a free subscription and get your **username** and **Access Key**.
2. In order to provide access to your account, please define the following environment variables:
<code>BSUSERNAME="username"</code> and <code>BSPASSWORD="Access Key"</code>
3. In order to setup some example applications on your Browserstack account please using console go to repo root folder and run:
<pre>
>> <code>scripts/downloadSampleApps.bat</code>

>> <code>scripts/uploadSampleAppsToBrowserstack.bat</code>
</pre>

That's it!! 

## Running examples
### Maven
The simplest way to try is using Maven.  On console in your local folder type <code>mvn clean test</code>.
### Visual Studio Code
Open the local folder with VS Code and open **Test Explorer** to run tests.   Suggested to review the samples provided please read [HERE](https://github.com/mguerrer/Markito/wiki/4-Samples).

## Your first Web App test
### Step 1: Create a void test that can run
Markito project is using JUnit 5, but you can use any other framework you want.
1. Create a new java class file named `Test1.java` under folder `~\src\test\java\cl\set\markito\samples\MarkitoWebApp`.
2. Extend your class as <code>public class Test1 extends MarkitoWebApp</code> and add your test:
<pre><code>
import cl.set.markito.framework.MarkitoWebApp;

public class Test1 extends MarkitoWebApp {
    @Test
    @DisplayName("My first Markito Test.")
    public void TestMarkito() {
        
    }
}
</pre></code>
3. Run it.
### Step 2: Adding init and close to test case.
1. Add session init in **CHROME** and **LOCAL machine** and close session, both needed to run using Markito.  
<pre><code>
import cl.set.markito.framework.MarkitoWebApp;

public class Test1 extends MarkitoWebApp {
    @Test
    @DisplayName("My first Markito Test.")
    public void TestMarkito() throws Exception {
        // Arrange
        setBrowserstackProjectInformation("Markito", "Markito " + getMarkitoVersion(),
                "Google Search Hello world-Chrome" + "-" + LOCAL_COMPUTER_DEVICE.getName());
        setAutomaticDriverDownload(true); // Adds automatic driver download on local machine
        setDriver(openBrowserSessionInDevice(CHROME_BROWSER, LOCAL_COMPUTER_DEVICE)); // Open web session on device

        closeWebSessionInDevice();
    }
}
</pre></code>
