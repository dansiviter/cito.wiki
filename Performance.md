Performance can mean different things to different people, however the aim is to cover some of the more important topics here.

# Latency
Regardless of what other peoples marketing states, sending data over the internet is never going to be [real-time](https://en.wikipedia.org/wiki/Real-time_computing)... sorry! We can be very low latency though, but even we are limited by [distance and the laws of physics](https://royal.pingdom.com/2007/06/01/theoretical-vs-real-world-speed-limit-of-ping/). Although Citö adds very little overhead to message processing, care needs to be taken on how it's utilised especially on how you chose to serialise your data or your choice of JMS broker which may add precious milliseconds.

As we can't control what path the data is sent over the internet, we can monitor it by periodically calculating and plotting the Round Trip Time (RTT).

To calculate the latency Citō utilises the WebSocket Ping/Pong mechanism: on a client receiving a ping it must response "as soon as is practical". The specification states that control frames such as Ping/Pong can be interjected between long messages so should only be minimally affected by other message frames. From taking a server timestamp at the start and end we can calculate the RTT. A reasonable estimation of the latency is therefore 1/2 of this.

# Bandwidth
We may not be able to speed up how fast the bytes get there, but we can reduce the total amount that are sent by using lossless compression. The [WebSocket compression extensions specification](https://tools.ietf.org/html/rfc7692) defines a way of utilising the Deflate algorithm to efficiently compress a frame. Generally, most browsers support this however it tends to need enabling on the server. For Wildfly Swarm this would be:

```
swarm:
  undertow:
    servlet-containers:
      default:
        websockets-setting:
          per-message-deflate: true
          deflater-level: 1
```

ℹ️  Undertow default the `deflater-level` to zero which effectively increases the size of the payload. A value of one generally gives high compression levels with text and JSON payloads with minimal CPU overhead.

👍 In micro-benchmarking using a deflater level 1 generally gives no measurable impact on <2KB payloads, not in milliseconds at least, but reasonable compression. If large payloads are needed, maybe using a patch/diff mechanism to only send changes will reduce the amount of data sent therefore improving performance.

# Scalability
Sorry, nothing yet. :sob: Not that Citō doesn't scale, I've just not got round to writing this.

# System Resources
Again, nothing to see here yet. :sob: Citō has been written using near-to zero GC techniques to reduce the memory churn, but I will elaborate one day.