RealTime TestNG Report is created to get the result status at runtime test .Speciality of this report is user don't need to change any existing code base to generate this report, only need to add a listener tag to generate this realtime report. As an example if before using this report TestNg file looks like 

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE suite SYSTEM "http://testng.org/testng-1.0.dtd">
    <suite name="Suite">
	<test name="Test">
		<classes>
			<class name="report.test.google.VerifyGoogleHome" />
		</classes>
	</test> <!-- Test -->
    </suite> <!-- Suite --> 

If user have wish to generate this report then simply add the listener tag in TestNg.xml file .So modified TestNg.xml looks like below:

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

Under the project directory RealTimeReport directory will be created automatically after started to execute the suite.

![reportfolder](https://cloud.githubusercontent.com/assets/20871486/19214674/a7cf293e-8da6-11e6-83f0-1e0302894e32.png)

Under the RealTimeReport directory user will get Index.html file and it will looks as 

![index](https://cloud.githubusercontent.com/assets/20871486/19214672/a7616c46-8da6-11e6-9495-082eb0989002.jpg)

So each Suite link text holds the details of the current execution status of the test. To get the details of the test result user need to click on the particular Suite link. So redirected page looks like below 

![suiteresult](https://cloud.githubusercontent.com/assets/20871486/19214673/a7c419e0-8da6-11e6-8079-6c3b9d536b6c.png)  