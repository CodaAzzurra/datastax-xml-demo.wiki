# Prepare a Local DataStax Enterprise Cluster with CCM

1. Download and install [CCM][ccm-github]. Read more about CCM on [DataStax Developer Blog][ccm-devblog] and [Planet Cassandra][ccm-planet].
2. Use CCM to create a cluster with one node, and start the cluster.

		~:ccm danielcohen$ ccm create -v 4.8.4 --dse XmlDemo484 --dse-username your@email.com --dse-password YourPassword
		~:ccm danielcohen$ ccm populate --nodes 1
		~:ccm danielcohen$ ccm node1 setworkload solr
		~:ccm danielcohen$ ccm start
3. Check the status to confirm your cluster is operational.

		~:ccm danielcohen$ ccm status
		Cluster: 'XmlDemo484'
		----------------------`
		node1: UP

[ccm-github]: https://github.com/pcmanus/ccm "CCM on GitHub"
[ccm-devblog]: http://www.datastax.com/dev/blog/ccm-a-development-tool-for-creating-local-cassandra-clusters "CCM on DataStax Developer Blog"
[ccm-planet]: http://www.planetcassandra.org/getting-started-with-ccm-cassandra-cluster-manager/ "CCM on Planet Cassandra"
