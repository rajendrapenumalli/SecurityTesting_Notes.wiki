```
ZAP Scenario-1:
	First Spinder Then Active Scanning
		Check if zap is running if not Start in Demon Mode
		Initiate a new session if zap is running using the api: http://localhost:8095/JSON/core/action/newSession/?overwrite=yes
		Set a depth of 1 for spidering
		Start spidering
		Start active scanning
		Check alerts
		Validate Against Thresholds

ZAP Scenario-2:
	Proxy Jmeter Traffic Then Passive Scanning 
		Check if zap is running if not Start in Demon Mode
		Initiate a new session if zap is running using the api: http://localhost:8095/JSON/core/action/newSession/?overwrite=yes
		Run Jmeter by Setting Proxy @8095 port
		Start Passive scanning
		Check alerts
		Validate Against Thresholds

ZAP Scenario-3:
	Proxy Jmeter Traffic Then Active Scanning 
		Check if zap is running if not Start in Demon Mode
		Initiate a new session if zap is running using the api: http://localhost:8095/JSON/core/action/newSession/?overwrite=yes
		Run Jmeter by Setting Proxy @8095 port
		Start Active scanning
		Check alerts
		Validate Against Thresholds

ZAP Scenario-4:
	Proxy Selenium/UI Test Tool Traffic Then Spider for each Page and Then Passive Scanning 
		Check if zap is running if not Start in Demon Mode
		Start Selenium Test and Proxy the traffic via Zap proxy
		Initiate a new session if zap is running using the api: http://localhost:8095/JSON/core/action/newSession/?overwrite=yes
		Set a depth of 1 for spidering
		Start spidering
		Start passive scanning
		Start active scanning
		Check alerts
		Validate Against Thresholds


Star ZAP From Command Line
	Session: 		New Session, 			Componenet_Name_<version>_<ScanDate(mm-dd-yyyy-hh-mm-ss)>        (handle From Jmeter groovy Step])
	Context: 		Componnet Specific 		Created from GUI and Exported
	Scan Policy:	Componenet Spefic       Created from GUI and Exported

Need to check max threads (Active Scanning become much faster)

http://localhost:8080/UI/ascan/action/scan/ -- API to run active scan on specific URL
http://localhost:8080/UI/ascan/view/status/ -- API to get status of Active scan
http://localhost:8080/UI/ascan/view/scanProgress/ -- API for scan progress

```

