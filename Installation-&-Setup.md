## Requirements
To get a local version of intake running, you'll need to have the following installed:
*   [python 3.5](https://github.com/codeforamerica/howto/blob/master/Python-Virtualenv.md) (note that python 3.5 includes `venv`, a standard library module. Separate installation of virtualenv is unnecessary)
*   [Node.js 7.4 and npm](https://github.com/codeforamerica/howto/blob/master/Node.js.md)
*   [Gulp](https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md), simply follow step 1 to enable the `gulp` command from your terminal.
*   [Local PostreSQL](https://github.com/codeforamerica/howto/blob/master/PostgreSQL.md)


## Installation

Be sure to install all the dependencies in a python virtual environment. `make install` will install both npm packages as well as python packages.

```sh
git clone https://github.com/codeforamerica/intake.git
cd intake
python3 -m venv .  # or virtualenv .
source bin/activate
make install
```

## Copy the local settings

```sh
cp ./local_settings.py.example ./local_settings.py
```


## Set up the database

Make sure you have a local PostgreSQL database, and that you know the login information. Add this database information to `local_settings.py`. If you're not sure how to setup a PostgreSQL database, [read more documentation]([Local PostreSQL](https://github.com/codeforamerica/howto/blob/master/PostgreSQL.md)) before proceeding.

For example, if I have a default user named `postgres`:

```sh
# create a database named "intake"
createdb intake
```

```python
# in local_settings.py
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'intake',
        'USER': 'postgres',
    }
}
```


With the database connection information in place, the following command will migrate the database and add seed data:

```sh
make db.setup
```

## Run the local server

The following command will spin up a local server at [http://localhost:8000/](http://localhost:8000/)

```sh
make serve
```