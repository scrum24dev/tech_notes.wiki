To connect to an InfluxDB cluster using InfluxDB 1.8 and the Ruby InfluxDB client, you need to follow these general steps:

### Prerequisites
1. **InfluxDB 1.8 Cluster**: Ensure your InfluxDB cluster is set up and running.
2. **Ruby Environment**: Ensure Ruby is installed on your system.
3. **InfluxDB Ruby Client**: Install the InfluxDB Ruby client gem.

### Step-by-Step Guide

1. **Install the InfluxDB Ruby Client Gem**
   ```sh
   gem install influxdb
   ```

2. **Connecting to the InfluxDB Cluster**

   When connecting to an InfluxDB cluster, you generally need to handle connection failover and load balancing. The Ruby InfluxDB client doesn't natively support clustering, so you have to manage the cluster connections yourself.

   Here’s an example of how you might set up a basic connection that attempts to connect to different nodes in the cluster:

   ```ruby
   require 'influxdb'

   class InfluxDBClusterClient
     def initialize(nodes)
       @nodes = nodes
     end

     def connect
       @nodes.each do |node|
         begin
           @client = InfluxDB::Client.new(
             url: node[:url],
             username: node[:username],
             password: node[:password],
             database: node[:database]
           )
           puts "Connected to InfluxDB node at #{node[:url]}"
           return @client
         rescue StandardError => e
           puts "Failed to connect to #{node[:url]}: #{e.message}"
         end
       end
       raise "Unable to connect to any InfluxDB nodes"
     end
   end

   # Define your InfluxDB cluster nodes
   nodes = [
     { url: 'http://influxdb-node1:8086', username: 'user', password: 'pass', database: 'mydb' },
     { url: 'http://influxdb-node2:8086', username: 'user', password: 'pass', database: 'mydb' },
     { url: 'http://influxdb-node3:8086', username: 'user', password: 'pass', database: 'mydb' }
   ]

   # Create the cluster client
   cluster_client = InfluxDBClusterClient.new(nodes)

   # Connect to the cluster
   client = cluster_client.connect

   # Now you can use `client` to interact with your InfluxDB cluster
   ```

### Handling Failover

The above example tries to connect to each node in the cluster in sequence until it successfully establishes a connection. If a node is down or unreachable, it moves on to the next node.

### Load Balancing

For load balancing, you can implement a more advanced logic, such as round-robin distribution of requests across the nodes or using an external load balancer like HAProxy or Nginx to distribute the requests.

### Example with Load Balancer

If you have a load balancer set up for your InfluxDB cluster, you can simplify the connection by pointing to the load balancer URL:

```ruby
require 'influxdb'

client = InfluxDB::Client.new(
  url: 'http://load-balancer-url:8086',
  username: 'user',
  password: 'pass',
  database: 'mydb'
)

# Now you can use `client` to interact with your InfluxDB cluster via the load balancer
```

This setup ensures that the load balancer handles the distribution of requests across your InfluxDB nodes, providing better failover and load balancing capabilities.