We assume that you have working HBase and elasticsearch clusters.

- Clone the code from github
```shell
    git clone git@github.com:flipkart-incubator/foxtrot.git
```
- Build and using maven3
```shell
    mvn clean install
```

**Note:** This takes a long time to build due to large number of test-cases. To skip tests (not-recommended) add the "-DskipTests" flag to the above command.

- Configuration file is present in _config_ directory. Edit it to fit your needs. Refer [link](../../blob/master/config/local.yml) for sample configuration.


- Create the _table-meta_ index
```shell
    curl -XPUT 'http://localhost:9200/table-meta'
```
- Put proper mapping, so that ES does not store any data and timestamps are properly detected
```shell
    scripts/local_es_setup.sh localhost
```

- Start the service
```shell
    java -Dfile.encoding=utf-8 -jar foxtrot-server/target/foxtrot-server-0.1.jar server config/local.yml
```
- Create a table
```shell
    curl -H 'Content-type: application/json' -XPOST http://localhost:18000/foxtrot/v1/tables -d '{ "name" : "testapp",  "ttl" : 7 }'
```

- To push events, use the event ingestion APIs. See the [Event Ingestion](https://github.com/flipkart-incubator/foxtrot/wiki/Event-Ingestion) page for API details.

- See [Using the data in Foxtrot](https://github.com/flipkart-incubator/foxtrot/wiki/Using-the-data-in-Foxtrot) to understand how to access your data.