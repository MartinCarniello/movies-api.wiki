### Index:
**GET** _v1/movies_

Example: _v1/movies_

**Response:**
`[`
    `{`
        `"id": 1,`
        `"title": "Forrest Gump",`
        `"release_year_roman": "MCMXCIX",`
        `"casting": [`
            `{`
                `"id": 1,`
                `"last_name": "Hanks",`
                `"first_name": "Tom",`
                `"aliases": "Tommy"`
            `},`
            `{`
                `"id": 3,`
                `"last_name": "Sinise",`
                `"first_name": "Gary",`
                `"aliases": "Gar"`
            `}`
        `],`
        `"directors": [`
            `{`
                `"id": 2,`
                `"last_name": "Zemeckis",`
                `"first_name": "Robert",`
                `"aliases": "Robbie"`
            `}`
        `],`
        `"producers": [`
            `{`
                `"id": 4,`
                `"last_name": "Tisch",`
                `"first_name": "Steve",`
                `"aliases": "Tiby"`
            `},`
            `{`
                `"id": 5,`
                `"last_name": "Finerman",`
                `"first_name": "Wendy",`
                `"aliases": "Wen"`
            `}`
        `]`
    `},`
    `{`
        `"id": 2,`
        `"title": "Fight Club",`
        `"release_year_roman": "MCMXCIX",`
        `"casting": [`
            `{`
                `"id": 6,`
                `"last_name": "Pitt",`
                `"first_name": "Bradd",`
                `"aliases": "Braddie"`
            `}`
        `],`
        `"directors": [],`
        `"producers": []`
    `}`
`]`

### Show:
**GET** _v1/movies/:id_

Example: _v1/movies/1_

**Response:**
`{`
    `"id": 1,`
    `"title": "Forrest Gump",`
    `"release_year_roman": "MCMXCIX",`
    `"casting": [`
        `{`
            `"id": 1,`
            `"last_name": "Hanks",`
            `"first_name": "Tom",`
            `"aliases": "Tommy"`
        `},`
        `{`
            `"id": 3,`
            `"last_name": "Sinise",`
            `"first_name": "Gary",`
            `"aliases": "Gar"`
        `}`
    `],`
    `"directors": [`
        `{`
            `"id": 2,`
            `"last_name": "Zemeckis",`
            `"first_name": "Robert",`
            `"aliases": "Robbie"`
        `}`
    `],`
    `"producers": [`
        `{`
            `"id": 4,`
            `"last_name": "Tisch",`
            `"first_name": "Steve",`
            `"aliases": "Tiby"`
        `},`
        `{`
            `"id": 5,`
            `"last_name": "Finerman",`
            `"first_name": "Wendy",`
            `"aliases": "Wen"`
        `}`
    `]`
`}`

### Create:
**POST** _v1/movies_

Example: _v1/movies_

_**body:** {title: Pulp Fiction, release_year: 1995 }_

**Response:** 
`{`
    `"id": 6,`
    `"title": "Pulp Fiction",`
    `"release_year_roman": "MCMXCV",`
    `"casting": [],`
    `"directors": [],`
    `"producers": []`
`}`

### Update:
**PUT** _v1/movies/:id_

Example: _v1/movies/1_

_**body:** {title: Pulp Fiction 2, release_year: 1995 }_

**Response:**
`{`
    `"id": 6,`
    `"title": "Pulp Fiction 2",`
    `"release_year_roman": "MCMXCV",`
    `"casting": [],`
    `"directors": [],`
    `"producers": []`
`}`

### Delete:
**DELETE** _v1/movies/:id_

Example: _v1/movies/1_

**Response:**
`{`
    `"message": "The movie has been destroyed"`
`}`

### Authorized Endpoints: Create and Delete
Should send Authorization header, e.g: `Authorization: eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoxLCJleHAiOjE1MzgzMzI0NDl9.K-FbEv-pIfqFWd3q6Xky1cM8Bpt39Nj9nquX0vZqekM`