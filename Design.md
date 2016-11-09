Citō has been written for flexible deployment leveraging Open Source technologies. Flexibility is the key so that it can be integrated into your own microservice or as a standalone server using the embedded broker or using your own JMS 1.1 compatible broker.

# Standards Based
Citō is designed to be standards based. That means there is wealth of information available, be familiar and should be easy to pick up.

* Core
 * Java MicroProfile - Runtime environment,
 * Java Messaging Service (JMS) 1.1 - Broker Integration,
* Protocol
 * Simple Text Orientated Messaging Protocol (STOMP) 1.0-1.2 - Messaging Support,
 * SockJS 0.3.3 - Browser Compatibility.

If using the embedded [Apache Artemis](https://activemq.apache.org/artemis/) broker then you're able to integrate into a wealth of other languages using protocols such as AMQP, MQTT and other protocols. However, any JMS 1.1 broker can be used if required.

# Flexible Deployment
Many of the other proprietary alternatives enforce a particular infrastructure layout which forces compromises which can impact on both suitability and supportability.