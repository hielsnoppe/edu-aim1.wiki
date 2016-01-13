Please collect information on data sources here. Write a short description including a link to more information, preferably official documentation.

# Transit

* [Google Transit](https://developers.google.com/transit/) The General Transit Feed Specification (GTFS) defines a common format for public transportation schedules and associated geographic information. GTFS "feeds" allow public transit agencies to publish their transit data and developers to write applications that consume that data in an interoperable way. For data on Berlin public transport see http://www.vbb.de/de/datei/GTFS_VBB_Dez2015_Dez2016.zip

* [kr1sp1n/bvg-api](https://github.com/kr1sp1n/bvg-api) is an inofficial API for the BVG (Berlin Public Transportation Services) written for node.js

# Restaurants

* [Google Places API](https://developers.google.com/places/) Please have a look, it also has JavaScript bindings.

* [TourPedia](http://tour-pedia.org/about/datasets.html) Open, academic-related project. The API is somewhat difficult to handle, though, since it has no "limit" parameter. Thus it returns all matching data at once. I did `kill -9` the `curl` process after some minutes of JSON filling my console...

* [TripAdvisor](https://developer-tripadvisor.com/content-api/documentation/location-restaurants/) 
  Call the API with the unique ID for a destination. The response will provide a maximum list of top 10 restaurants along with data for each restaurant in the list. Alternatively, call the API with a comma-separated list of restaurant location ids, get data for the restaurants in your list.
  The API looks promising, but we will probably not get an API key. They [explicitly state](https://developer-tripadvisor.com/content-api/request-api-access/) that they do not provide acess for academic research. :disappointed: 

* [OpenMenu](http://openmenu.org/api/docs/restaurant.php) The OpenMenu Restaurant API lets you search for restaurants based on a restaurant name, phone number of OpenMenu ID

# Cinema / Movies

* [The movie DB](https://www.themoviedb.org/documentation/api) provides general movie infos. Limitation: an account on the website is needed.
* [Google](http://www.google.de/movies?near=Berlin) has information on real showings. The HTML result can be parsed using a PHP script (Example using http://simplehtmldom.sourceforge.net/). 
* [OMDB API] (http://www.omdbapi.com) is an open source movie information database, there is no need to create an account to use APIs.

# Theater

* [Berlin Bühnen](http://www.berlin-buehnen.de/media/docs/v1.html)