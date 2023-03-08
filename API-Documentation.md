# API Documentation

## Game

| Endpoint method | Endpoint path          | Required and accepted headers          | Accepted parameters | Expected changes to the data | Possible responses and their meanings | Possible error cases with explanation                            |
|-----------------|------------------------|----------------------------------------|---------------------|------------------------------|---------------------------------------|------------------------------------------------------------------|
| **GET**         | `/game`                |                                        |                     |                              | A list of all games                   |                                                                  |
| **GET**         | `/game/<game_id>`      | An id for a specific game              |                     |                              | A game with the given id              | 404 Not found: when given a id that is not found in the database |
| **POST**        | `/game`                | Admin token? request body of a gameDTO |                     | Add a game to the database   |                                       |                                                                  |
| **PUT**         | `/game/<game_id>`      |                                        |                     |                              |                                       |                                                                  |
| **DELETE**      | `/game/<game_id>`      |                                        |                     |                              |                                       |                                                                  |
| **GET**         | `/game/<game_id>/chat` |                                        |                     |                              |                                       |                                                                  |
| **POST**        | `/game/<game_id>/chat` |                                        |                     |                              |                                       |                                                                  |

## Player


## Kill

## Squad

## Mission
