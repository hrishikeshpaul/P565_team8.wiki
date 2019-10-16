## noQ Home Page

This is the page where the user will be routed to after logging in. There is where all the jobs will be listed. The user can select to apply to a job or pass the job. 

### Front-End

These are the tentative front-end requirements,

1. Nav-bar at the top that has the noQ logo, message icon-button and the profile icon button.
2. Below the navbar you have an area to select the filters. The filters could be to bucket the jobs according to the roles required, skills required and location.
3. Each company will be a card in the carousel with the image. One hover it'll show the name, location and skills, and 2 buttons - accept or reject. 
4. On clicking on a company, we have a modal popup with the required information.
5. *[Tentative]* Pressing on any of the button should have the 'swipe' animation. The scrolling of the company cards should also be smooth. 

### Back-End

1. **Schema:** job

```javascript
{
  title: {
    type: String
  },
  postion: {
    type: String,
    required: String
  },
  description: { 
    type: String
  },
  skills: { 
    type: Array,
    enum: [ // put the skills from skills.js ]
  },
  location: { 
    type: String
  },
  pictureUrl: { 
    type: String
  },
  applicants: {
    type: [ ObjectId ]
  },
  deadline: {
    type: Date
  }
}
``` 

2. **Routes:**

| Type | Url | Employee | Employer | 
| ----| ---- | ---- | ---- |
| GET | /api/jobs | Gets all the jobs that have postings. Return minimal data. | None |
| GET | /api/job/:id | Gets a specific job | Gets a specific job |
| POST | /api/jobs | None | Allows the employer to post a job listing |
| PATCH | /api/jobs/:id | Allows the employee to apply to a job | Allows the employer to edit a job listing |
| DELETE | /api/jobs/:id | None | Allows the employer to delete a job listing |
