# Resume
In case you run into a problem or need to interrupt the migration, there is a simple way to resume from the previous point.

You can do that by replacing [the line] (https://github.com/WtfJoke/rtc2git/blob/develop/migration.py#L37) with the method call initialize(config) in migration.py#startmigration  with resume(config).

After that start the script as usual. 

