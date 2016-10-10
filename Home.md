RealTimeReport is created to get the TestNG test result status at **runtime of the test**. Advantage of this report is that - user don't need to change their existing code base to generate this report, only need to add a listener tag to generate this realtime report. 

***
## Implementation: 
Let's take an example - normal _testng.xml_ file looks like 

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
    <suite name="Suite">
	<test name="Test">
		<classes>
			<class name="report.test.google.VerifyGoogleHome" />
		</classes>
	</test> <!-- Test -->
    </suite> <!-- Suite --> 

The above normal testng.xml will generate report at the end of the test. But if user have wish to generate report during test (at runtime) then simply add the _"RealTimeTestResultListener"_ listener tag in _testng.xml_ file as shown below:

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
    <suite name="Suite">
	<listeners>
		<listener class-name="report.realtime.listener.RealTimeTestResultListener" />
	</listeners>
	<test name="Test">
		<classes>
			<class name="report.test.google.VerifyGoogleHome" />
		</classes>
	</test> <!-- Test -->
    </suite> <!-- Suite -->  

Under the root of project directory, a **RealtimeReport** directory will be created automatically just after the suite starts execution. (NOTE: please refresh the project at your IDM to view the new directory)

![reportfolder](https://cloud.githubusercontent.com/assets/20871486/19214674/a7cf293e-8da6-11e6-83f0-1e0302894e32.png)

Under the RealTimeReport directory user will get **index.html** file and it will looks as 

![index](https://cloud.githubusercontent.com/assets/20871486/19214672/a7616c46-8da6-11e6-9495-082eb0989002.jpg)

To get the details of each of the suite result user need to click on the particular Suite link. The redirected page looks like below 

![suiteresult](https://cloud.githubusercontent.com/assets/20871486/19214673/a7c419e0-8da6-11e6-8079-6c3b9d536b6c.png)  