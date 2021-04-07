This version had the following flow:
1. Vertical Slicer sends to MDA a monitoring spec specifying the metrics to start monitor.
2. Each metric was associated with a thread fetching values from a dummy OSM at a given step. The thread in hand fell asleep until the next run.
3. Hash/signing data with operator's key making use of SHA256 and RSA algorithms
4. Inject encrypted data into a DL Kafka Topic