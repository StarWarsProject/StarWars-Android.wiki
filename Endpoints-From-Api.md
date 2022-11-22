# Endpoints from "The Star Wars API" 
# Used Endpoints
https://swapi.dev/  
http://private-anon-46ec88a806-starhub.apiary-mock.com/api/


## Movies
* **Endpoint:** https://swapi.dev/api/films/
* **Description:** Get all films resources, in this case it only gets the six movies
* **Results:**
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

## Character Detail 
* **Endpoint:** http://private-anon-46ec88a806-starhub.apiary-mock.com/api/characters/name - if name has space replace it with %20
* **Description:** gets the detail of a character 
* **data:**
  * birth: String
  * description: String
  * gender: String
  * height: String
  * image: String
  * name: String
  * planet: String
  * species: String

## Planet Detail 
* **Endpoint:** http://private-anon-46ec88a806-starhub.apiary-mock.com/api/planets/name - if name has space replace it with %20
* **Description:** gets the detail of a planet
* **data:**
  * characters: String
  * description: String
  * image: String
  * name: String
  * region: String
  * species: String
  * system: String

## Specie Detail 
* **Endpoint:** http://private-anon-46ec88a806-starhub.apiary-mock.com/api/species/name - if name has space replace it with %20
* **Description:** gets the detail of a specie
* **data:**
  * characters: Int
  * classification: String
  * description: String
  * image: String
  * language: String
  * name: String
  * planet: String

# Opcionals Endpoints

## Movie Detail
* **Endpoint:** https://swapi.dev/api/films/id/  -  The id is the count of the movies, there are 6 movies so the id is 1,2,3 until 6
* **Description:** Get the details from a film, in this case it gets the same data from the movies endpoint
* **Results:**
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

## Starship Detail
* **Endpoint:** https://swapi.dev/api/starships/id/  -  The id is the count of the starship, the id is 1,2,3 until 36
* **Description:** Get the details from a startship
* **Results:**
  * name: String
  * model: Int
  * manufacturer: String
  * cost_in_credits: String
  * length: String
  * max_atmosphering_speed: String
  * crew: String
  * passengers: String
  * cargo_capacity: String
  * consumables: String
  * hyperdrive_rating: String
  * MGLT: String
  * starship_class: String
  * pilots: [String]
  * films: [String]
  * created: String
  * edited: String
  * url: String


## Vehicle Detail
* **Endpoint:** https://swapi.dev/api/vehicles/id/  -  The id is the count of the starship, the id is 1,2,3 until 39
* **Description:** Get the details from a vehicle
* **Results:**
  * name: String
  * model: Int
  * manufacturer: String
  * cost_in_credits: String
  * length: String
  * max_atmosphering_speed: String
  * crew: String
  * passengers: String
  * cargo_capacity: String
  * consumables: String
  * vehicle_class: String
  * pilots: [String]
  * films: [String]
  * created: String
  * edited: String
  * url: String




