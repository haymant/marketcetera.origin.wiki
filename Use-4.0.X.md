# How to use 4.0.1

## Settings

Refer to [MarketCetera](https://www.marketcetera.org/display/MATPD/Build+from+Source) for more details.

Set user profile with properties at ~/.m2/settings.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">

<profiles>
  <profile>
    <id>default</id>
    <activation>
      <activeByDefault>true</activeByDefault>
    </activation>
    <properties>
      <mvn.build.number>1</mvn.build.number>
        <!-- Core -->
      <metc.exsim.qf.sender.comp.id>colin-core-callisto</metc.exsim.qf.sender.comp.id>

      <metc.jdbc.user>dbuser</metc.jdbc.user>
      <metc.jdbc.password>dbpwd</metc.jdbc.password>
      <metc.jdbc.driver>org.postgresql.Driver</metc.jdbc.driver>
      <metc.jdbc.url>jdbc:postgresql://192.168.1.150:5432/marketcetera</metc.jdbc.url>
      <metc.jdbc.testquery>select 1</metc.jdbc.testquery>
      <metc.hibernate.dialect>org.hibernate.dialect.PostgreSQLDialect</metc.hibernate.dialect>
      <metc.flyway.vendor>psql</metc.flyway.vendor>
    </properties>
  </profile>
</profiles>
</settings>
```

## Build

Checkout branch 4.0.x, and build using jdk 8. 

```
mvn -DskipTests install
```


## Dare

```
cd packages/dare-package/
mvn exec:java -Pdefault,execute
tail -f packages/dare-package/target/logs/dare-instance1.log
```

Add the following to packages/dare-package/pom.xml to enable debug:
```
                <systemProperty>
                  <key>metc.instance.Xdebug</key>
                  <value></value>
                </systemProperty>
                <systemProperty>
                  <key>metc.instance.Xrunjdwp:transport=dt_socket,address=127.0.0.1:8888,server=y,suspend=n</key>
                  <value></value>
                </systemProperty>
```

## Web UI

```
cd ui/webui-package/
mvn spring-boot:run
```