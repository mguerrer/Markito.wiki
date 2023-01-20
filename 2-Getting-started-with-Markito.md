In order to use Markito in your machine you will need to prepare following next steps:
## Software requisites
1. Windows 10 or 11, Linux, Mac.
2. Java SDK 11+.
3. [Maven](https://maven.apache.org/install.html).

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