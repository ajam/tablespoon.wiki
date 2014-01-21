Changing config options is, well, optional.

Config options will be taken from `config.sample.json` and work out of the box with those settings. If you want, you can alter these settings by copying and renaming `config.sample.json` to `config.json`.

The options you can change:

* `flavor:` Whether Butterknife defaults to SQLite or PostgreSQL. Set to either `sqlite` or `pgsql`.
* `connection:` Database connection string. The location of your PostgreSQL database. [Read more about database connections](#about-database-connections). Defaults to `pg://postgres:5432@localhost/`.
* `db_name:` The name of the database, if none specified. Defaults to `bk`.