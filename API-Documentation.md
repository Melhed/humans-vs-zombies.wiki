# API Documentation

## Game

| Endpoint method | Endpoint path          | Required and accepted headers                      | Accepted parameters        | Expected changes to the data                         | Possible responses and their meanings       | Possible error cases with explanation                                                                                                                                                                         |
|-----------------|------------------------|----------------------------------------------------|----------------------------|------------------------------------------------------|---------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **GET**         | `/game`                |                                                    |                            |                                                      | A list of all games                         |                                                                                                                                                                                                               |
| **GET**         | `/game/<game_id>`      | An id for a specific game                          |                            |                                                      | A game with the given id                    | 404 Not found: when given a id that is not found in the database                                                                                                                                              |
| **POST**        | `/game`                | Administrator role.                                | Request body of a gameDTO. | Add a game to the database                           |                                             | 400 Bad Request: when request body does not have the required fields 403 Forbidden: if the user does not have the required admin role.                                                                        |
| **POST**        | `game/add-new-game`    | Administrator role.                                | Request body of a gameDTO. | Add a game to the database                           |                                             | 400 Bad Request: when request body does not have the required fields 403 Forbidden: if the user does not have the required admin role.                                                                        |
| **PUT**         | `/game/<game_id>`      | An id the for a specific game. Administrator role. | Request body of a gameDTO. | Update the game with the given id                    | An instance of the updated game             | 400 Bad Request: when request body does not have the required fields 403 Forbidden: if the user does not have the required admin role. 404 Not Found: if the given game id goes not match any in the database |
| **DELETE**      | `/game/<game_id>`      | An id the for a specific game. Administrator role. |                            | Cascade delete everything related to a specific game |                                             | 400 Bad Request: if given id is null 403 Forbidden: if the user does not have the required admin role. 404 Not Found: if the given game id goes not match any in the database                                 |
| **GET**         | `/game/<game_id>/chat` | An id for a specific game                          |                            |                                                      | A list of chat messages for a specific game | 400 Bad Request: if given id is null 404 Not Found: if the given game id goes not match any in the database                                                                                                   |
| **POST**        | `/game/<game_id>/chat` | An id for a specific game                          |                            | Adds a chat to the database                          | An instance of the added game               | 400 Bad Request: if given id is null 404 Not Found: if the given game id goes not match any in the database                                                                                                   |

## Player


## Kill

## Squad

## Mission
