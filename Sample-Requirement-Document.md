# Planning for Flight Plans
This is a preliminary attempt at what I understood from the explanation and what I think should be the technicalities of the changes and additions that need to be made.
## Front-end

### 1. Create Project 
- Add multiple KML Fields
- **If client AOI is given:**
    * Send KML to DMP.
    * DMP returns a KML (flight plans) that is converted to GeoJSON.
    
### 2. Projects
- 2 tabs:
    * **Overview tab:** This shows the **project map**, **details**, etc.
    * **Flight plans tab:** 
        * **Map:** displaying all the flight plans.
        * **Button:** Adding a(multiple) new flight plan(s) by uploading the client AOI KML.
        * **List:** Displays all the available flight plans. Contains a small **tag** at the bottom right corner to display which unit the particular flight plan is already a part of. Hovering over the list items should highlight the corresponding flight plan on the map.
        * **Button:** Edit mode for _drawing_ on the leaflet.
        * **Button:** Assigning selected flight plan to an unit. **Popup:** Shows all units for a project to select unit for flight plan assigning.
        
### 3. Units
- 4 tabs:
    * **Overview tab**
    * **Flights tab**
    * **Expense tab**
    * **Flight plans tab:** Shows the flight plan that is assigned to this particular unit with the **map**.
    
 
## Backend

### 1. Flight Plans Schema
- Collection name: **flight_plans**
- Schema: 

```js
unofficial_name: String,
id: String,
project: ObjectId,
units: [ ObjectId ],
flight_plan_geometry: {
    type: String,
    coordinates: [
            [ Integer, Integer ]
        ]
    },
slice_number: String
```

### 2. Routes

| Controller | Type of Request | Route | Description  |
|:---: | :-------------: |:-------------:| :-----:|
| Flight plans| GET      | /flight_plans/<:flight_plan_id> | Fetches a particular flight plan. |
| Flight Plans | GET      | /flight_plans      |   Fetches all flight plans. |
| Flight Plans| POST     |  /flight_plans | **Input:** Client AOI KML. **Output:** Flight Plan KML. Convert to geoJSON and store it in the database. |
| Units | GET | /units/<:unit_id>/flight_plans | Fetches all flight plans assigned to a unit.
| Projects | GET |/projects/<:project_id>/flight_plans | Fetches all flight plans assigned to a project.
| Flight Plans | POST | /flight_plans/<:unit_id> | Adds a the unit id of the unit to which the flight plan is assigned to. |
| Flight Plans | PUT | /flight_plans/<:unit_id> | Updates the unit id of the unit to which the flight plan is assigned to. |
| Flight Plans | DELETE| /flight_plans/<:unit_id> | Deletes the unit id of the unit to which the flight plan is de-assigned from. |

# Course of Action

1. Acquiring the DMP Algorithm to get well versed with the input and output formats.
2. Creating a database schema.
3. Making basic flask functions to call and pass inputs to the DMP Algo and receiving the desired output.
4. Modifying the function to store the convert from the DMP (which is in KML) to geoJSON and store it in mongo.
5. Creating basic routes in Flask to retrieve the flight plan(s) and printing it on console.
6. Modifying the route to a response structure.
7. **Meeting to finalize front end layouts, components, placements etc.**
8. Creating axios requests to retrieve the flight plan data and displaying it on console.
9. Creating different components. 
10. Implementing the components to place the data in correct places and display them.