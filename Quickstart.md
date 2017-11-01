### Quickstart

An overview of the command line steps to get started
```sh
git clone https://github.com/codeforamerica/intake.git
cd intake
createdb intake
cp ./local_settings.py.example ./local_settings.py
# add database connection info to local_settings.py
python3 -m venv .venv  # make a virtual env
source .venv/bin/activate  # activate it
make install
make db.setup  # migrate the database and add seed data
make serve   # run the server
```