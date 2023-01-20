One of the key features of Markito is the easiness of debug your tests.  To allow that uses the following practices:
* **Fail on first place**:  Markito stop execution on the first error, avoiding to make you review further steps.  Markito handles interrupts and provide red text to inform you the failure and the step or element that produced the event.
* **Easy setup and hide**:  Markito provides two methods to enable/disabled the logging messages, <code>SetDebugModeON()</code>(default) and <code>SetDebugModeOFF()</code>.
For advanced users, if you want to change the <code>Console</code> default output, use the method <code>setDebugManagerOutputStream( PrintStream output )</code>.

## Running in Visual Studio Code
![](https://github.com/mguerrer/Markito/blob/main/images/Debug%20in%20VS%20Code.png)

## Debugging execution
Markito provides a very simple logging in console that indicates you all the commands and values executed on the browser driver during execution to help you on debug on any platform you are running your automation.  This will simplify your debug on local machine and also in CI/CD tools.

### Example of output
This is an example of normal execution.
![](https://github.com/mguerrer/Markito/blob/main/images/IE-Log.png)

This is an example of error message.
![](https://github.com/mguerrer/Markito/blob/main/images/FF-LogError.png)
