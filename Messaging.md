Citō has rich messaging functionality that supports Publish/Subscribe (topic), Point-to-Point (queue) and everything in between. All of these can intercepted by the Citō runtime in the form of CDI events which can then be used to execute business logic.

# `SEND` #

When a user sends a `cito.event.Message` to the server this can be recieved using the `@OnSend` annotation:

	public void onSend(@Observes @OnSend Message) { ... }
	
It is also possible to perform automatic serialisation of beans using the `@Body` annotation:

	public void onSend(@Observes @OnSend Message, @Body MyBean myBean) { ... }

`@OnSend` accepts a destination pattern to match. See the 'Destination Filtering' section.

# `SUBSCRIBE` & `UNSUBSCRIBE` #

When a user subscribes or unsubscribes to a destination the event can be captured using the `@OnSubscribe` and `@OnUnsubscribe`:

	public void onSubscribe(@Observes @OnSubscribe Message) { ... }

Both `@OnSubscribe` and `@OnUnsubscribe` accept a destination pattern to match. See the 'Destination Filtering' section.

For the first subscription and last unsubscription to a topic see the following 'Destination Changed' section.

# Destination Changed #

It's often desirable to be informed when the first user requests data and the last one leaves. This is especially useful in circumstances such as a rate subscription so not to create multiple subscriptions to a downstream system improving resource utilisation. Events are received using the CDI `@Observes` mechanism on `cito.event.DestinationChanged`:

	public void on(@Observes DestinationChanged) { ... }

In this circumstance all events will be passed to the method. It is also possible to filter the event based on addition or removal using `@OnAdded` and `@OnRemoved` annotations respectively:

	public void onAdded(@Observes @OnAdded DestinationChanged) { ... }

Both `@OnAdded` and `@OnRemoved` accept a destination pattern to match. See the 'Destination Filtering' section.


# Destination Filtering #

A number of annotations related to subscriptions can accept a destination pattern which will be filtered against. The pattern matching is based on POSIX GLOB patterns. For example, the pattern `/topic/hello.*` will match anything with the base pattern:

* `/topic/hello.world` - Matches
* `/topic/hello.another-world` - Matches
* `/queue/hello.world` - Doesn't match!
* `/topic/hello.world.another` - Doesn't match!

See `cito.stomp.Glob` for more information.

In addition to matching patterns it's also possible to use path parameters, via curly braces parenthesis (`{}`) and `@PathParam` annotation for use within the method. For example:

	public void on(
			@Observes @OnAdded("/topic/{param}.world") DestinationChanged,
			@PathParam("param") String param)
	{
		// for '/topic/hello.world', 'param' will be 'hello'
	}

See `cito.PathParser` for more information.


# Sending & Broadcasting #

Sending a message to a client can be achieved in three ways:

* Broadcast to all those subscribed to a topic,
* Broadcast to all sessions for a user subscribed to a topic or queue,
* Send to a specific session for a user subscribed to a topic or queue.

To perform these inject the `cito.server.MessagingSupport` class:

	@Inject
	private MessagingSupport support;

Any bean passed as a payload will be serialised to the `MediaType` before being sent to the user. The default type is `application/json`.

## Broadcast to All ##

This is the simplest method of sending and will be sent to everyone:

	this.support.broadcast("/topic/hello-world", MediaType.TEXT_PLAIN, "Hello");

*Warning:* As this is sent to everyone it also has inherent issues with data security so use only when necessary. 

## Broadcast to User Sessions ##

This will broadcast, but to all sessions for a specific user:

	final Principal user = ... // the principal representing the user

	this.support.broadcastTo(user, "/topic/hello-world", MediaType.TEXT_PLAIN, "Hello");

## Send to Session ##

Finally the least granular approach will only send to a specific session of a user:

	final String sessionId = ... // the user session
	this.support.sendTo(sessionId, "/topic/hello-world", MediaType.TEXT_PLAIN, "Hello");