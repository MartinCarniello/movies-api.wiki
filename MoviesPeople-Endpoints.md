### Index:
**GET** _v1/movies_people_

Example: _v1/movies_people_

**Response:**
`[
    {
        "id": 1,
        "movie_id": 1,
        "person_id": 1,
        "type": "actor"
    },
    {
        "id": 2,
        "movie_id": 1,
        "person_id": 2,
        "type": "director"
    }
]`

### Show:
**GET** _v1/movies_people/:id_

Example: _v1/movies_people/1_

**Response:**
`{
    "id": 1,
    "movie_id": 1,
    "person_id": 1,
    "type": "actor"
}`

### Create:
**POST** _v1/movies_people_

Example: _v1/movies_people_

_**body:** {movie_id: 1, person_id: 1, type: actor}_

**Response:** 
`{
    "id": 1,
    "movie_id": 1,
    "person_id": 1,
    "type": "actor"
}`

### Update:
**PUT** _v1/movies_people/:id_

Example: _v1/movies_people/1_

_**body:** {id: 1, type: producer}_

**Response:**
`{
    "id": 1,
    "movie_id": 1,
    "person_id": 1,
    "type": "producer"
}`

### Delete:
**DELETE** _v1/movies_people/:id_

Example: _v1/movies_people/1_

**Response:**
`{ message: The movie_person has been destroyed }`

### Authorized Endpoints: Create and Delete
Should send Authorization header, e.g: `Authorization: eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoxLCJleHAiOjE1MzgzMzI0NDl9.K-FbEv-pIfqFWd3q6Xky1cM8Bpt39Nj9nquX0vZqekM`