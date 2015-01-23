The Jaunt Schema is an object that consists of three main objects:

1. Meta - which stores data about the overall Jaunt
   * title - title of the Jaunt
   * categories - categories of the overall Jaunt
   * votes - number value storing upvotes
   * rating - number value storing an average rating
   * timeTag - string value storing range of day for when the Jaunt is appropriate.  "All day", "Evening", "Morning", etc.
   * commentID - number value reference the key to future comment table/data where comments on each Jaunt are stored

2. path - stores the data about the actual route, with turn by turn navigation
        - this object is follows the geoJSON object that the Google Maps API returns and accepts
        - the following is not a complete breakdown of the object, but includes key parts utilized in our application
   * bounds - the boundaries of the map given the Jaunt being mapped
   * legs.steps - an array of objects representing the turn by turn navigational steps

3. stops - this is an array of objects containing stops or locations with activities or relevant data along a Jaunt.
   * name - string value storing the user entered name of the stop
   * description - string value storing the user entered quick tip or description of the stop.  Example:  "You have to get the burger."
   * photoUrl - string value storing the location of a photo to be linked.  For future use cases.
   * tags - an array of string values.  The user selects values that describe the stop.  This is used for filtering of Jaunts.
   * context - string storing the user inputted context for the stop.
   * time - Number storing time duration at this location
   * API - string storing api reference info for grabbing further information
  