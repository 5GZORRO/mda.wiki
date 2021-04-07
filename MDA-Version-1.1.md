This version had the following flow:

![](https://user-images.githubusercontent.com/32877599/110475056-4ee73a80-80d8-11eb-9756-b82e3c162688.png)

***

1. Vertical Slicer sends to MDA a monitoring spec specifying the metrics to start monitor.
2. Each metric was associated with a thread fetching values from a dummy OSM at a given step. The thread in hand fell asleep until the next run.
3. (Future Step - version 1.1.1) Metric Aggregation via Prometheus python client 
4. Hash/signing data with operator's key making use of SHA256 and RSA algorithms
5. Inject encrypted data into a DL Kafka Topic