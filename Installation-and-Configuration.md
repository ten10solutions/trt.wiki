## Backing DB

By default, **trt** stores results using H2, a lightweight file-backed DB. This is a good choice for getting up and running quickly, or for projects with small numbers of test results. For larger projects, we recommend using [PostgreSQL](http://www.postgresql.org/).

In `application.conf`, you can configure PostgreSQL as follows:

    db.default.driver=org.postgresql.Driver
    db.default.url="jdbc:postgresql://localhost/dbname"
    db.default.user=username
    db.default.password=password
