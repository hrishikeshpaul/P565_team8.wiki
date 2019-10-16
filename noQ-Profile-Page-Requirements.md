This is the page that the user will be routed to when he wants to view/edit his profile. This is where all his details are listed.

### Front-End

These are the tentative front-end requirements,

### Back-End

1. **Schema:** job

```javascript
{	
 user: {
	type: mongoose.Schema.Types.ObjectId,
	ref: 'user'
	},
 name: {
	type: String
	},
 company: {
	type: String
	},
 website: {
	type: String
	},
location: {
	type: String
	},
status: {
	type: String,
	required: true
	},
skills: {
	type: [String],
	required: true
	},
bio: {
	type: String
	},
githubusername: {
	type: String
	},
experience: [{{
	       title: {
			type: String,
			required: true
		},
		company: {
			type: String,
			required: true
		},
		location: {
			type: String
		},
		from: {
			type: String,
			required: true
		},
		to: {
			type: String
		},
		current: {
			type: Boolean,
			default: false
		},
		description: {
			type: String
		}
	}],
education: [{
		school: {
			type: String,
			required: true
		},
		degree: {
			type: String,
			required: true
		},
		fieldofstudy: {
			type: String,
			required: true
		},
		from: {
			type: Date,
			required: true
		},
		to: {
			type: Date
		},
		current: {
			type: Boolean,
			default: false
		},
		description: {
			type: String
		}
	}],
social: {
		youtube: {
			type: String
		},
		linkedin: {
			type: String
		}
	},
date: {
		type: Date,
		default: Date.now
	}
}
``` 

2. **Routes:**

| Type | Url | Employee | Employer | 
| ----| ---- | ---- | ---- |
| GET | /api/profile| Gets the profiles of all the users| Gets the profiles of all the users|
| GET | /api/profile/me| Gets the profile of the current user| Gets the profile of the current user|
| GET | /api/profile/:id | Gets a profile of a specific user | Gets a specific user's profile |
| POST | /api/profile | Allows a user to create a new profile or update an existing profile | Allows a user to create a new profile or update an existing profile |
| PUT| /api/profile/experience| Allows the user to add multiple experiences to his profile | Allows the user to add multiple experiences to his profile  |
| PUT| /api/profile/experience/:id| Allows the user to edit an existing experience on his profile | Allows the user to edit an existing experience on his profile |
| DELETE| /api/profile/experience/:id| Allows the user to delete an existing experience on his profile | Allows the user to delete an existing experience on his profile |
| PUT| /api/profile/education| Allows the user to add multiple educational qualifications to his profile | Allows the user to add multiple educational qualifications to his profile  |
| PUT| /api/profile/education/:id| Allows the user to edit an existing educational qualification on his profile | Allows the user to edit an existing educational qualification on his profile |
| DELETE| /api/profile/education/:id| Allows the user to delete an existing educational qualification on his profile | Allows the user to delete an existing educational qualificationon his profile |


