## User
	{
	"type":"object",
	"title": "user",
	"properties":{
		"user": {
			"type":"object",
			"required":true,
			"properties":{
				"user1_email": {"type":"string", "required":true, "maxLength": 255},
				"user2_email": {"type":"string", "required":true, "maxLength": 255},
				"user1_role": {"type":"string", "required":true, "maxLength": 255},
				"user2_role": {"type":"string", "required":true, "maxLength": 255},
				"status": {"type":"string", "required":true, "maxLength": 45}
			}
		}
	}
	}
