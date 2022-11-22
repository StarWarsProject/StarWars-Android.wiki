Endpoints from "The Star Wars API" 
https://swapi.dev/  


## Movies
**Endpoint:** https://swapi.dev/api/films/
**Description:** Get all films resources, in this case it only gets the six movies
**Results:**
  * title: String
  * episode_id: Int
  * opening_crawl: String
  * director: String
  * producer: String
  * release_date: String
  * characters: [String]
  * planets: [String]
  * starships: [String]
  * vehicles: [String]
  * species: [String]
  * created: String
  * edited: String
  * url: String

## Movie Detail
**Endpoint:** https://swapi.dev/api/films/id/  -  The id is the count of the movies, there are 6 movies so the id is 1,2,3 until 6
**Description:** Get the details from a film, in this case it gets the same data from the movies endpoint
**Results:**
  * title: String
  * episode_id: Int
  * opening_crawl: String
  * director: String
  * producer: String
  * release_date: String
  * characters: [String]
  * planets: [String]
  * starships: [String]
  * vehicles: [String]
  * species: [String]

## Character Detail 
**Endpoint** http://private-anon-46ec88a806-starhub.apiary-mock.com/api/characters/name - if name has space replace it with %20
****
  * created: String
  * edited: String
  * url: String

