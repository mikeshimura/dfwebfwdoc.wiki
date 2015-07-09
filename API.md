#API Sample#

##検索（Fetch）To Server##

    {
    	"operationType":"fetch",
    	"data":{
    		"criteria":[
    			{"fieldName":"cusCd","operator":"starts with","start":"C1","end":""},
    			{"fieldName":"name","operator":"starts with","start":"","end":""}
    		],
    		"maxRecord":"300"
    	}
    }

##検索（Fetch）From Server(正常処理)##

    {
    	"response":{
    		"startRow":0,
    		"data":[
    			{"name":"志村商事（株）","id":9,"cusCd":"C12111","versionNo":17,"cusConSec":"営業部","cusConName":"志村啓","salesAmount":1250000,"addr":"三鷹市下連雀５－５－１","bldg":"志村ビル","tel":"0422-44-2233"},
    			{"name":"本村建設工業有限会社","id":10,"cusCd":"C12222","versionNo":17,"cusConSec":"購買部","cusConName":"本村様","salesAmount":20000000,"addr":"杉並区天沼５-３-８","bldg":"本村ビル","tel":"03-5555-2121"},
    		],
    		"endRow":6,
    		"totalRows":7,
    		"status":0
      }
    }
