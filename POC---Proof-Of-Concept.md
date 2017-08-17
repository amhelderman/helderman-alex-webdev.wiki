I found out that my LifeGoals idea won't work, so I'm falling back to my RateMyFriends idea.

The RateMyFriends idea uses the Facebook API to create FriendProfiles, the main DOM.

The other DOM is the FriendMap, which will be an aggregate of all FriendProfiles based on location.

I created two pages that demonstrate parts of the API I am using, although they don't fulfill all the requirements of the proof of concept. The reason is that the search and details page is going to be one of the last steps of experimentation, and I haven't gotten to it.

The search will be conducted based on user locations, so it is the last thing I can implement after implementing the Google Maps API and the Facebook user photos API.


The Facebook API testing is located at [https://helderman-alex-webdev.herokuapp.com/experiments/](https://helderman-alex-webdev.herokuapp.com/experiments/)

The google maps testing API is located at [https://helderman-alex-webdev.herokuapp.com/project/](https://helderman-alex-webdev.herokuapp.com/project/)

However, I haven't added my google API key to it yet, so it won't display.


    Requirements:
    For your project create experiments that test the API of your choice

    Start creating the data models and services to interact with your API. Create client (and/or server) side services that can
    * Query for a list of domain objects based on a search criteria
    * Query for a particular domain object instance based on some primary key/unique identifier
    * Start creating client (and/or server) side experiments that exercise your API. Create at least the following two     experiments
    * A search page with at least a single input field and a search button, results are render below as a list of elements,     e.g., search a movie database API for a particular movie title, list all movies that match the movie title
    * A details page linked from the search page. Clicking on a search result navigates to a details page that renders     additional details from the API, e.g., on the search page above, click on a particular movie, navigate to a separate     details page, retrieve more details for that particular movie, e.g., cast, plot, poster pictures, reviews, etc.,
    * Any other experiment you think you need to make sure the API meets your stated goals and solves the problem statement

    These pages don't need to be pretty, but must demonstrate your understanding of the API of choice
    In your GitHub wiki, create a web page called POC (Proof of Concept)
    Provide links to the experiments from the POC wiki page describing how to use the experiments
