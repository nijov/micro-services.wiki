https://www.outcoldsolutions.com/docs/monitoring-kubernetes/v5/prometheus/

curl -L http://localhost:2379/metrics | grep -v debugging
curl -L http://localhost:2379/health

https://coreos.com/blog/developing-prometheus-alerts-for-etcd.html

etcd is up - metrics end points are responding
 - curl -L http://localhost:2379/metrics 

etcd_server_has_leader
 - if this metrics endpoint show response 0, generate alert

etcd_http_successful_duration_seconds_bucket
 - 
etcd_http_failed_total and etcd_http_received_total
 - send a warning if 0.2% of the HTTP requests to etcd fail
 - curl http://127.0.0.1:2379/v2/keys/somekey_exist 
 - curl http://127.0.0.1:2379/v2/keys/somekey_dont_exist 

process_open_fds and process_max_fds
 - 

1) etcd HTTP requests responding slow
curl -L -X PUT http://127.0.0.1:2379/v2/keys/message -d value="Hello"

Unsafe number of peers in the cluster
