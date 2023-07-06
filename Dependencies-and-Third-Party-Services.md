On this page we list all the dependencies and third party services that we are using in our backend and explain in short what they do.

## Thrid Pary Services

### Auth0
- used for authentication

### Cloudflare R2
- used as a blob storage for images

## Dependencies

### FastAPI
Version 0.94.1
[doc](https://fastapi.tiangolo.com/)
- web framework for building APIs with Python
- supports async out-of-the box
- advanced data validation based on Python type hints
- OpenAPI doc included

### Uvicorn
Version 0.21.1
[doc](https://www.uvicorn.org/)
- ASGI (Asynchronous Server Gateway Interface) web server

### Gunicorn
Version 20.1.0
[doc](https://gunicorn.org/)
- managment of multiple uvicorn workers

### Asyncpg
Version 0.27.0
[doc](https://magicstack.github.io/asyncpg/current/)
- database interface library for PostgreSQL and Python/asyncio

### Tortoise-ORM
Version 0.19.3
[doc](https://tortoise.github.io/)
- asyncio ORM (Object Relational Mapper)

### Aerich
Version 0.7.1
[doc](https://github.com/tortoise/aerich)
- database migration tool for tortoise

### HTTPX
Version 0.23.3
[doc](https://www.python-httpx.org/)
- HTTP client

### Pytest
Version 7.2.2
[doc](https://docs.pytest.org/en/7.4.x/)
- test framework

### Pytest coverage
Version 4.0.0
[doc](https://pypi.org/project/pytest-cov/)
- plugin to produce test coverage reports

### Flake8
Version 6.0.0
[doc](https://github.com/pycqa/flake8)
- linter (enforce coding style to ease reviewing)

### Black
Version 23.1.0
[doc](https://github.com/psf/black)
- code formatter

### Isort
Version 5.12.0
[doc](https://pycqa.github.io/isort/)
- sorts imports alphabetically and groups them by type

### Fastapi-Auth0
Version 0.3.0
[doc](https://github.com/dorinclisu/fastapi-auth0)
- integrates authentication with auth0 

### Boto3
Version 1.26.10
[doc](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)
- eases interaction with APIs similar to Amazon S3 API
- this also works with Cloudflare R2 as it has the same API