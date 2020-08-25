# Installation

The instructions below are for installing Veʹrdd, whether it is on your local machine or on a server. Veʹrdd can be installed on all major operating systems.


## Downloading Veʹrdd and setting up a virtual environment
First, make sure that you have Python 3 and PIP installed on the machine. Next, do a `git clone` to download Veʹrdd:
```sh
git clone https://github.com/mokha/verdd.git; cd verdd;
```

We recommend using a virtual environment to install all the dependencies in them without conflicts with other applications; however, this step is optional.
```sh
python3 -m venv venv # create the virtual environment
source venv/bin/activate # activate it in the current terminal session
```

The dependencies can then be installed by running `pip3 install -r requirements.txt`.

## Configuring Veʹrdd
Veʹrdd comes by default in two modes, development and production. The assumption is the development runs locally and uses SQLite database with debugging on while in production a database engine (e.g. MySQL/PostgreSQL) is used and debugging is disabled. To configure Veʹrdd, create a `.env` file in the root directory with either the contents of `dev.env` (for development) or `.env.example` (for production):

```sh
cp dev.env .env # for development
cp .env.example .env # for production
```

We advice generating a new secret key and replace the supplied one in the `.env` file. The key can be generated using:
```sh
python -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())'
```

Next, you need to edit the `.env` file, replace the secret key (`SECRET_KEY`) and any other variables (e.g. `LANGUAGE_CODE` to `en-us` if you wish to have the default interface in English). The supplied development environment file in the repository is can be used without any modifications.


## Setup commands
Once we have the dependencies and environment in place, we can setup Veʹrdd by running the following commands:

```sh
# migrate the database
python manage.py migrate
# add -f to ignore ",fuzzy" cases in .PO file
python manage.py compilemessages
 # collect Django statics
python manage.py collectstatic
# to load language fixtures
python manage.py loaddata languages_data
# create an admin user
python manage.py createsuperuser
```

**Note: By default, production settings are used; hence, when using the development environment supply `--settings verdd.settings.development` at the end of each command**

## Transducers
Veʹrdd has the ability to automatically use [UralicNLP](https://github.com/mikahama/uralicNLP "uralicNLP") to generate mini-paradigms. [UralicNLP](https://github.com/mikahama/uralicNLP "uralicNLP") has a wide [list of supported languages](https://models.uralicnlp.com/nightly/). You can download transducers for a certain languages using:

```sh
python3 -m uralicNLP.download -l fin sms # download Finnish (fin) and Skolt Sami (sms) FSTs
```

## Running Veʹrdd
To run Veʹrdd, simply execute `python manage.py runserver` (with `--settings verdd.settings.development` for development) and navigate to [http://127.0.0.1:8000/](http://127.0.0.1:8000/) to access the web-interface of Veʹrdd.
