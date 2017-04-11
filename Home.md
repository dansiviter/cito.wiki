# Citō
> /ˈki.to/ quickly, speedily, soon

Citō has been written as a flexible, scalable, standards based and low-latency push technology in a [microservices](http://www.martinfowler.com/articles/microservices.html) world.

<sub>**Note:** I've specifically not used the term 'real-time' as this is not a [real-time computing system](https://en.wikipedia.org/wiki/Real-time_computing). I wouldn't recommend using this, or many of the other technologies marketing that wrongly use it, to control the ABS on your car! However, it's unashamedly here so bots pick up the term.</sub> 

# Getting Started #
First import the core into your project:

	<dependency>
		<groupId>io.cito</groupId>
		<artifactId>core</artifactId>
		<version>x.x.x</version>
	</dependency>

Core is automatically pulled in via both [Artemis](../artemis) and [WebSocket](../websocket) so no need to include if you're using either of those. It's recommended you use the [BOM](../bom) to ensure you have the correct versions and assist in upgrading at a later date.

:information_source: **Note:** Something that creates a `javax.jms.ConnectionFactory` via CDI must exist in the classpath of the application so a binding between the broker and Citō can be made.