# Citō
> /ˈki.to/ quickly, speedily, soon

Citō has been written as a flexible, scalable, standards based and low-latency push technology in a [microservices](http://www.martinfowler.com/articles/microservices.html) world.

👍 If there is a topic not detailed here, be sure to raise an Issue and I'll do my best to cover it.

# Getting Started #
First include the Citō into the project. In this example we're using the WebSocket project :

	<dependency>
		<groupId>io.cito</groupId>
		<artifactId>websocket</artifactId>
		<version>x.x.x</version>
	</dependency>

👍  It's recommended you use the [BOM](../bom) to ensure you have the correct versions and assist in upgrading at a later date.

Using the `websocket` module by default this will setup the WebSocket connection at `<context-root>/ws`.

As Citō uses JMS we must make a `javax.jms.ConnectionFactory` available to the runtime. Due to restrictions in JEE Web or EJB application this must create JMS client type connection:

	public class ConnectionFactoryProvider {
	  @Produces @ApplicationScoped
	  public ConnectionFactory connectionFactory() {
	    // return ConnectionFactory instance
	  }
	}

...and that's it. Evidently, this does not detail the finer points of setting up destinations, security and the JMS broker itself but that's all you need to get up and running. Often an example is the best way to convey a point so head over to the [Echo example application](../../../cito-echo) for more info.