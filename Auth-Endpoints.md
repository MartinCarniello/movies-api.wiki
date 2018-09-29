### Signup:
**POST** _signup_

Example: _signup_

**body:** {name: Jose Suarez, email: josesuarez@gmail.com, password: 123456, password_confirmation: 123456}

**Response:**
`{
    "message": "Account created successfully",
    "auth_token": "eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjozLCJleHAiOjE1MzgzMzU5NzV9.YrxKOo9rBk5ESZ0Bi-7HmQ1v6G97S9EZtD1JqZjhYAI"
}`

### Login:

**POST** _auth/login_

Example _auth/login_

**body:** {email: josesuarez@gmail.com, password: 123456}

**Response:**
`{
    "auth_token": "eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjozLCJleHAiOjE1MzgzMzU5NzV9.YrxKOo9rBk5ESZ0Bi-7HmQ1v6G97S9EZtD1JqZjhYAI"
}`