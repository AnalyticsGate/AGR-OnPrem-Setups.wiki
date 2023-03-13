## Distribute

**Description**

This parameter contains a flexible JSON script. It can vary depending on the delivery type. The delivery types are listed below.

**Example**

    "distribute": 
    {
	    "file": 
	    {
	        "active": "true",
	        "mode": "DeleteAllFirst",
	        "target": "lib://MYLIBFOLDER/Folder"
	    }
    }

* [Distribute over Mail](https://github.com/AnalyticsGate/AGR-OnPrem-Setups/wiki/Script-API-Mail)
* [Distribute to Filesystem](https://github.com/AnalyticsGate/AGR-OnPrem-Setups/wiki/Script-API-File)
* [Distribute over FTP](https://github.com/AnalyticsGate/AGR-OnPrem-Setups/wiki/Script-API-Ftp)
* [Send a status message with a Messenger](https://github.com/AnalyticsGate/AGR-OnPrem-Setups/wiki/Script-API-Messenger) (currently Teams or Slack )
