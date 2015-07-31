## Installation

Download: https://github.com/thetestpeople/trt/releases/tag/v0.8.0

###Ubuntu

```
    dpkg --install trt_0.8.0.deb
```

Navigate to [http://localhost:9000](http://localhost:9000)

###Windows/Other

Extract zip, and run `bin\trt.bat` (Windows) `bin/trt` (other). 

Navigate to [http://localhost:9000](http://localhost:9000)

To run with a different `application.conf` file:

    SET JAVA_OPTS=-Dconfig.file=C:\path\to\application.conf
    bin/trt.bat

[[Advanced Windows configuration example]]

## Configuration

## Location of config file

Ubuntu: `/etc/trt/application.conf`

### Backing DB

By default, **trt** stores results using H2, a lightweight file-backed DB. This is a good choice for getting up and running quickly, or for projects with small numbers of test results. For larger projects, we recommend using [PostgreSQL](http://www.postgresql.org/).

In `application.conf`, you can configure PostgreSQL as follows:

    db.default.driver=org.postgresql.Driver
    db.default.url="jdbc:postgresql://localhost/dbname"
    db.default.user=username
    db.default.password=password

## JVM options

On Ubuntu, if you need to alter the memory allocation, you can set JVM flags in:

    /etc/default/trt

