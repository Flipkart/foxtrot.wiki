We assume that you have working HBase and elasticsearch clusters.

- Clone the code from github
```shell
    git clone git@github.com:Flipkart/foxtrot.git
```
- Build and using maven3
```shell
    mvn clean install
```

**Note:** This takes a long time to build due to large number of test-cases. To skip tests (not-recommended) add the "-DskipTests" flag to the above command.

- Configuration file is present in _config_ directory. Edit it to fit your needs. Refer [link](https://github.com/Flipkart/foxtrot/blob/master/config/local.yml) for sample configuration.


- Initialize the meta tables and the mapping templates in elasticsearch and create common table in hbase
```shell
    java -Dfile.encoding=utf-8 -jar foxtrot-server/target/foxtrot-server-0.1.jar initialize config/local.yml
```

- Start the service
```shell
    java -Dfile.encoding=utf-8 -jar foxtrot-server/target/foxtrot-server-0.1.jar server config/local.yml
```

- Create a table
```shell
    curl -H 'Content-type: application/json' -XPOST http://localhost:18000/foxtrot/v1/tables -d '{ "name" : "testapp",  "ttl" : 7 }'
```

- To push events, use the event ingestion APIs. See the [Event Ingestion](Event-Ingestion) page for API details. You can also use the java based client to push data.

- See [Using the data in Foxtrot](Using-the-data-in-Foxtrot) to understand how to access your data.
