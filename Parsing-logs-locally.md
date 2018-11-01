For analyzing logs locally in a complex cases you may use ELK stack (Elasticsearch + Logstash + Kibana).

In order to do it you have to:
1. Download all logs from S3. You may use AWS CLI
```
aws s3 cp --recursive "s3://<bucket>/<filter>" .
```
2. Concat all logs to single file
```
find ../raw -type f -exec cat {} >> merged.log \;
```
3. Clone `deviantony/docker-elk` repository
```
https://github.com/deviantony/docker-elk.git
```
4. Modify logstash configuration (`<docker-elk repo>/logstash/pipeline/logstash.conf`)
```
input {
	tcp {
		port => 5000
	}
}

filter {
	grok {
		match => {
			"message" => "%{DATA:timestamp}	(?<source>[^\t]+)	(?<payload>[^\t]+)"
		}
		remove_field => ["host", "message"]
	}
	date {
		match => [ "timestamp", "ISO8601" ]
		remove_field => ["timestamp"]
	}
	json {
		source => "payload"
		remove_field => ["payload"]
	}
}

output {
	elasticsearch {
		hosts => "elasticsearch:9200"
	}
}
```
5. Start ELK stack using compose 
```
docker-compose up
```
6. Await finished of loading
7. Create index
```
curl -XPOST -D- 'http://localhost:5601/api/saved_objects/index-pattern' \
    -H 'Content-Type: application/json' \
    -H 'kbn-version: 6.4.2' \
    -d '{"attributes":{"title":"logstash-*","timeFieldName":"@timestamp"}}'
```
8. Configure logstash
```
curl -XPUT -H "Content-Type: application/json" http://localhost:9200/_all/_settings -d '{"index.blocks.read_only_allow_delete": null}' 
```
9. Send data to logstash
```
nc localhost 5000 < merged.log
```

And then you can view logs on Kibana: [http://localhost:5601/](http://localhost:5601/)