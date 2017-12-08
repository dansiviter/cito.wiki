**Disclaimer: Security is the responsibility of the person and/or company deploying software with or without Citö. I make no no claims to the software itself including, but not limited to, it’s lack of exploits which is reflected in the licence. This is purely a guide on how to help reduce the attack surface when using Citö.**

Phew, now that’s out of the way...

Citö has been written to aid conforming to the [2017 OWASP Top 10](https://www.owasp.org/index.php/Top_10_2017-Top_10) with potential to extend by the developer as they see fit. Unfortunately for you this does mean a little work to both understand the potential risk and how they can be mitigated.

By designing it to be simple from the ground up using sensible defaults the aim is to mitigate vulnerabilities through misconfiguration and aid rectification if they surface.

# WebSocket Connection
A initial WebSocket Upgrade request is like any other HTTP request, therefore it should get the same treatment. This means CSRF protection, authorisation, etc.,. It also means it's recommended all traffic is sent using TLS to prevent snooping of traffic in transit.

Although an underlying protocol on top of WebSockets may have a authentication mechanism e.g. STOMP login/passcode) it's recommended this is avoided using a HTTP mechanism in its place, thus ensuring the client is permitted prior to the WebSocket and associated resources being established. This would mean any ReST and WebSocket traffic is treated in the same way reducing the potential for misconfiguration. It also means less chance of credentials being passed in clear text. More information is available on the [OWASP Authentication Cheat Sheet](https://www.owasp.org/index.php/Authentication_Cheat_Sheet).

This approach is also recommended for CSRF. There is an example on the [OWASP CSRF Cheat Sheet](https://www.owasp.org/index.php/Cross-Site_Request_Forgery_(CSRF)_Prevention_Cheat_Sheet) on how to use a servlet @WebFilter to perform this.

# Data
Once a connection is authorised and originates from where you expect then next issue is the structure and contents of the data. As Citö uses a layered approach via STOMP messages, through to object serialisation and validation. These are explained below.

## STOMP
Regardless of the payload all STOMP messages must first be parsed. This gives a certain level of protection prior to parsing a payload. The STOMP protocol takes a rather no-nonsense approach to poorly structured documents; it sends an ERROR disconnects the client. The spec also recommends implementing limits to header count and length as well as payload size. Citö purposefully does not perform this and therefore relies on the WebSocket implementation to set a maximum size of a frame. This ensures simplicity as well as still maintaining buffer overflow type attack protection.

**Note: see `WebSocketContainer#setMaxBinaryMessageBufferSize` and `Session#setMaxBinaryMessageBufferSize` on how to set a max size. However Undertow uses the shared buffer which by default is to 16KB.**

Citö will by default will strongly stick to the STOMP specifications. For example, message types that don't permit a body or a body size that does not identically match the content-length will result in an `ERROR` and termination of connection. However, the contents of the body will not be validated at this point, see Validation section for that.

STOMP headers can potentially alter how a broker may behave so be aware. At the moment any header is permitted, however this will change to be a whitelisted approach with #45.

## Authorisation
A user at this point is now authenticated, however it’s possible they’re not authorised for a particular action on on a destination; Citö has a granular and extensible mechanism configure this. By default all destinations are permitted to all users. However, it may be essential to prevent access for a user with a specific role, or just those who have passed authorisation. This is done using the `SecurityCustomiser` class:

	@Dependent // preferred scope
	public class Customiser implements SecurityCustomiser {
		@Override
		public void configure(SecurityRegistry registry) {
			registry.builder().nullDestination().permitAll().build(); // important for most message types including CONNECT, DISCONNECT
			registry.builder().matches("/topic/rate.*").principleExists().build(); // user must be logged in
			registry.builder().matches("/topic/rate.EURUSD").roles("trader", "sales").build(); // user has roles 'trader' OR 'sales', logged in is implied
		}
	}

**Warn: Depending on the authorisation scheme in your app `NULL` destinations, such as `CONNECT`, may need to circumvent security so authorisation can be done. An example of it's usage is in the example above.**

If using multiple `SecurityCustomiser` classes It is possible to ensure priority of addition to the registry by using the `javax.annotation.@Priority` annotation. By default they'll be assigned a priority of 5000 and therefore processed in the order they are given to the registry by the CDI implementation.

Using `SecurityCustomiser` class means the rules will be analysed at start up. If you wish to alter the limitations at runtime use the `SecurityRegistry` class directly.


## Serialisation
This is performed on both inbound `SEND` and outbound messages. For inbound this could be forwarding to the broker via JMS, a `@OnSend` application handler or both. If neither exists again an `ERROR` sent and client connection terminated (detecting a theme?!). 
For `@OnSend` messages it is consumed by the application code it’ll be de-serialised based on Content-Type header and a compatible `BodyReader` into an object, by default JSON and String types are supported. 

**Warning: it’s recommended the String one is avoided for production data due to it’s loose validation.**

Serialisation is the next form of protection as it will validate the structure against the object and will ERROR and disconnect. Ensuring payloads are well formed is important to ensure garbage is not being sent from the client including anything nefarious. Use Strong types where possible (is it a non-null integer? Then use int primitive), avoid free types such as Strings and it’s highly recommended the values are validated (see next section). 

**Note: the max length of the deserialisable payload will the remaining part of the STOMP frame after the markup has been been removed. Therefore for large payload the max frame size will have to be set to be a suitable size.**

## Validation
Although you may now have a well structured payload the fields may not have suitable values. This might be an integer that is only permitted to be within a range or a String which must be a valid email address. This is where validation comes in and is often referred to as Sanitising Inputs. A classic example of this is permitting free format String which could lead to SQL being injected and utilised downstream to corrupt or expose data. Validation often has the added benefit of being understood by modern IDEs so can help identify and reduce redundant code.

**Note: If a message is passed to the broker, generally the broker will not perform structure and value validation of the payload so it's the responsibility of the consuming service to ensure it’s fit for purpose.**

To inform Citö to use validation, simply use @Valid annotation on the handler:

	@OnSend("/foo")
	public void onFooSend(@Valid MyMessage msg) {
	  ...

The contents of this bean will the be checked against the Beans Validation instance for conformity. Any errors found, yea you guessed it, will result in an `ERROR` and connection terminated.

**Note: Sanitising imports and using Strong types is one of the most powerful tools in reducing the attack surface therefore it’s important that as much as possible is validated and sanitised, especially Strings. Only permit the minimum required to achieve and resist the temptation to permit free types as you think you might need it: YAGNI!**

# Parameters
For `SEND` destinations Citö has a convenience `@PathParam` annotation to pass matching sections to the `@OnSend`. Unfortunately, only Strings are currently permitted so this value should be manually validated for a suitable value.

**Note: Open Param Conversion #20 to address this.**

# Going Down the Rabbit Hole
In my experience vulnerabilities on one or two layers are relatively easy to guard against. Many of the exploits have come from interaction from other downstream systems I've had no control of or some historic data that was never sanitised when it when in and has been hiding in the shadows. Therefore, try to understand how data will be consumed and even validate outbound payloads if it's not coming from a totally trust worthy resource. Beans Validation can also be used on outbound messages for this purpose **close connection?!**.
