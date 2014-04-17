## REST Response
	{
	"type":"object",
	"title": "response",
	"properties":{
		"response": {
			"status":"string",
			"required":true,
			"properties":{
				"message": {"type":"string", "required":true, "maxLength": 1024},
			}
		}
	}
	}
