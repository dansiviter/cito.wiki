Although Citō only currently has one Broker implementation, Apache Artemis, it has been written to permit any JMS 2.0 compatible message broker. Feel free to implement your own hook into Citō.

# Apache Artemis #
[Apache Artemis](https://activemq.apache.org/artemis/) (formally HornetQ) is a well regarded and modern, event driven, standards compliant message broker. It was chosen for as the initial broker implementation as is has a proven record of performance. To import into your project use:

	<dependency>
		<groupId>io.cito</groupId>
		<artifactId>artemis</artifactId>
		<version>x.x.x</version>
	</dependency>

It's recommended you use the [BOM](../bom) to ensure you have the correct versions and assist in upgrading at a later date.

## Configuration ##
By default this will create an embedded broker and connect to that automatically. If another implementation of `cito.broker.artemis.BrokerConfig` is found then this can be configured to use your own embedded config or a remote instance. See the `BrokerConfig` class for more information on usage.

For further information see the [Artemis Documentation](https://activemq.apache.org/artemis/docs.html).