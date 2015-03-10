## REST Response
	{
	"type":"object",
	"title": "response",
	"properties":{
		"request": {"type":"string", "required":true, "maxLength": 1024},
		"status": {"type":"string", "required":true, "maxLength": 1024},
		"message": {"type":"string", "required":true, "maxLength": 1024},
		}
	}
