# Configuration

This project uses environment variables for configuration.

## Environment Variables

### General

| Variable | Description | Default |
|----------|------------|--------|
| TEST | Enable test mode | false |
| DEBUG | Debug mode (linked to TEST) | false |

---

### Database

| Variable | Description | Default |
|----------|------------|--------|
| DATABASE_TYPE | sqlite3 / mysql / postgresql | sqlite3 |
| DATABASE_SERVER | Database host | - |
| DATABASE_USER | Username | - |
| DATABASE_PASSWORD | Password | - |
| DATABASE_NAME | Database name | - |

---

### Database URL

The application builds the database URL dynamically:

- sqlite: `sqlite+aiosqlite:///db.sqlite3`
- mysql: `mysql+aiomysql://user:pass@host/db`
- postgresql: `postgresql+asyncpg://user:pass@host/db`


### OAuth UI

| Variable | Description | Default |
|----------|------------|--------|
| OAUTH_UI_URI | Frontend base URL | http://localhost:5173 |

Derived URLs:

- `/login`
- `/consent`
- `/account`


### Cookies

| Variable | Description | Default |
|----------|------------|--------|
| UI_COOKIES_EXPIRE_SECONDS | Session duration | 3 hours |
| UI_COOKIES_ONLY_ON_HTTPS | HTTPS only cookies | false |


### JWT

| Variable | Description | Default |
|----------|------------|--------|
| JWT_SECRET_KEY | Secret key | 1234 |
| JWT_ALGORITHM | Algorithm | HS256 |


### OTP

| Variable | Description | Default |
|----------|------------|--------|
| OTP_MAX_ATTEMPTS | Max retries | 5 |
| OTP_EXPIRE_SECOND | Expiration | 3 minutes |


### OAuth Backend

| Variable | Description | Default |
|----------|------------|--------|
| OAUTH_API_PREFIX | API prefix | /oauth2 |
| OAUTH_API_URI | Backend URI | localhost:8000 |


### Token Expiration

| Variable | Description | Default |
|----------|------------|--------|
| REQUEST_AUTHORIZATION_EXPIRE_SECONDS | Request lifetime | 3 minutes |
| AUTHORIZATION_CODE_EXPIRE_SECONDS | Code lifetime | 1 minute |
| ACCESS_TOKEN_EXPIRE_SECONDS | Token lifetime | 10 minutes |


## Example `.env`

```env
DATABASE_TYPE=postgresql
DATABASE_SERVER=localhost
DATABASE_USER=postgres
DATABASE_PASSWORD=postgres
DATABASE_NAME=oauth_db

JWT_SECRET_KEY=supersecret

OAUTH_UI_URI=http://localhost:5173
```