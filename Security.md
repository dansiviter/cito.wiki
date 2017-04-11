By default all destinations are permitted to all users. However, it may be essential to prevent access for a user with a specific role, or just those who have passed authorisation. To do this implement `SecurityCustomiser` class:

	@Dependent // preferred scope
	public class Customiser implements SecurityCustomiser {
		@Override
		public void configure(SecurityRegistry registry) {
			registry.builder().nullDestination().permitAll().build(); // important for most message types including CONNECT, DISCONNECT
			registry.builder().matches("/topic/rate.*").principleExists().build(); // user must be logged in
			registry.builder().matches("/topic/rate.EURUSD").roles("trader", "sales").build(); // user has roles 'trader' OR 'sales', logged in is implied
		}
	}

*Warn:* Depending on the authorisation scheme in your app `NULL` destinations, such as `CONNECT`, may need to circumvent security so authorisation can be done. An example of it's usage is above.

If using multiple `SecurityCustomiser` classes It is possible to ensure priority of addition to the registry by using the `javax.annotation.@Priority` annotation. By default they'll be assigned a priority of 5000 and therefore processed in the order they are given to the registry by the CDI implementation.

Using `SecurityCustomiser` class means the rules will be analysed at start up. If you wish to alter the limitations at runtime use the `SecurityRegistry` class directly.