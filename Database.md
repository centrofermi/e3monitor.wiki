The description of the Run Database is here:

[https://github.com/centrofermi/e3pipe/wiki/The-Run-Database](https://github.com/centrofermi/e3pipe/wiki/The-Run-Database)

Methods for accessing the db (for developers) are at:

[http://dev.mysql.com/doc/connector-python/en/connector-python-example-cursor-select.html](http://dev.mysql.com/doc/connector-python/en/connector-python-example-cursor-select.html)

    SHOW TABLES;
    SHOW COLUMNS from runs;
    
Queries:
    
    SELECT * FROM runs WHERE station_name = "FRAS-03" AND 
            processing_status_code=0 ORDER BY last_update DESC LIMIT 1;
    SELECT * FROM runs WHERE station_name = "FRAS-03" ORDER BY last_update DESC LIMIT 1;
