# Flask JWT Auth API

A small Flask API that does username/password auth with JWT access tokens and protected routes. Written for an information security course assignment.

## What it does

- `POST /signup` creates a user and stores the password as a pbkdf2:sha256 hash, never plaintext
- `POST /login` checks the password and returns a signed JWT
- Protected endpoints require `Authorization: Bearer <token>`, decoded and verified on every request
- MySQL for storage, via Flask-MySQLdb

## Stack

Python, Flask, Flask-MySQLdb, PyJWT, Werkzeug password hashing.

## Running it

1. Create a MySQL database called `infosec_api` with a `users` table (name, username, password).
2. Set the connection details. The file ships with localhost, root, an empty password and the placeholder secret `your_secret_key`.
3. `pip install flask flask-mysqldb pyjwt werkzeug`
4. `python info_2.py`

## Known weaknesses

This was coursework, not a template, so the weaknesses are listed rather than hidden:

- The database password and the JWT secret are hardcoded placeholders. In anything real they come from the environment.
- The `token_required` decorator wraps a bare `except:` around token decoding, so every failure returns the same 403 with no detail.
- No refresh, no revocation, no token lifetime of its own.
- Signup prints the request body.

## What I would change

Move secrets to environment variables, narrow the exception handling to jwt.ExpiredSignatureError and jwt.InvalidTokenError, add exp and iat claims, and write tests that exercise the auth paths.
