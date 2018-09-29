### Index:
**GET** _v1/people_

Example: _v1/people_

**Response:**
`[
    {
        "id": 1,
        "last_name": "Hanks",
        "first_name": "Tom",
        "aliases": "Tommy",
        "performances": [
            {
                "id": 1,
                "title": "Forrest Gump",
                "release_year_roman": "MCMXCIX"
            }
        ],
        "directions": [],
        "productions": []
    },
    {
        "id": 2,
        "last_name": "Zemeckis",
        "first_name": "Robert",
        "aliases": "Robbie",
        "performances": [],
        "directions": [
            {
                "id": 1,
                "title": "Forrest Gump",
                "release_year_roman": "MCMXCIX"
            }
        ],
        "productions": []
    }
]`

### Show:
**GET** _v1/people/:id_

Example: _v1/people/1_

**Response:**
`{
    "id": 1,
    "last_name": "Hanks",
    "first_name": "Tom",
    "aliases": "Tommy",
    "performances": [
        {
            "id": 1,
            "title": "Forrest Gump",
            "release_year_roman": "MCMXCIX"
        }
    ],
    "directions": [],
    "productions": []
}`

### Create:
**POST** _v1/people_

Example: _v1/people_

_**body:** {first_name: Bradd, last_name: Pitt, aliases: Braddie}_

**Response:** 
`{
    "id": 1,
    "last_name": "Pitt",
    "first_name": "Bradd",
    "aliases": "Braddie",
    "performances": [],
    "directions": [],
    "productions": []
}`

### Update:
**PUT** _v1/people/:id_

Example: _v1/people/1_

_**body:** {id: 1, aliases: BraddieDaddy}_

**Response:**
`{
    "id": 1,
    "last_name": "Pitt",
    "first_name": "Bradd",
    "aliases": "BraddieDaddy",
    "performances": [],
    "directions": [],
    "productions": []
}`

### Delete:
**DELETE** _v1/people/:id_

Example: _v1/people/1_

**Response:**
`{ message: The person has been destroyed }`

### Authorized Endpoints: Create and Delete
Should send Authorization header, e.g: `Authorization: eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoxLCJleHAiOjE1MzgzMzI0NDl9.K-FbEv-pIfqFWd3q6Xky1cM8Bpt39Nj9nquX0vZqekM`