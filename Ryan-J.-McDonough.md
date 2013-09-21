<table>
  <tr>
    <td valign="top" width="20%">
     <img src="http://www.gravatar.com/avatar/3f6e1efa4acb1bac6b5b5d10eb61066a.png" />
    </td>
    <td valign="top">
    <p>
    I'm an Enterprise Application Architect for a Boston-based financial firm. I work primarily in Java and
    I've written a URI Template library for Java, <a href="http://damnhandy.github.io/Handy-URI-Templates/">Handy URI Templates</a> and had been involed with the first version of <a href="www.jboss.org/resteasy">JBoss RESTEasy</a> and <a href="http://jax-rs-spec.java.net/">JAX-RS</a>. I'm currently exploring the use of <a href="http://json-ld.org/">JSON-LD</a> and <a href="http://json-schema.org/latest/json-schema-hypermedia.html">JSON Hyper Schema</a> for a few of my current projects. 
    </p>
    </td>
    <td valign="top">
      <ul>
        <li><a href="http://twitter.com/damnhandy">@damnhandy</a></li>
        <li><a href="http://damnhandy.com">http://damnhandy.com</a></li>
        <li><a href="https://github.com/damnhandy">http://github.com/damnhandy</a></li>
        <li><a href="mailto:ryan@damnhandy.com">ryan@damnhandy.com</a></li>
      </ul>    
    </td>
  <tr>
</table>

<h3>Proposed Talks</h3>
<table>
  <tr>
    <th valign="top">Title</th>
    <th valign="top" align="left">Real-Time Web APIs with Server-Sent Events and/or WebSockets</th>
  </tr>
  <tr>
    <th valign="top">Level</th>
    <td valign="top">
Moderate/Advanced (<a href="Extended-Talk">Extended Talk</a> or <a href="Five-In-Five">Five-In-Five</a>) 
    </td>
  </tr>
  <tr>
    <th valign="top">Abstract</th>
    <td valign="top">
    <p>
    There's been a few attempts at adding push notifications to HTTP APIs such as, <a href="https://code.google.com/p/pubsubhubbub/">Pubsubhubbub</a>, <a href="http://resthooks.org/">REST Hooks</a>, and others. This approach works well if the consuming application is running an HTTP server and can tolerate a greater degree of latency. <a href="http://tools.ietf.org/html/rfc6455">WebSockets</a> and <a href="http://www.w3.org/TR/eventsource/">Server-Sent Events (SSE)</a> present some interesting opportunities for Web APIs that demand low-latency notifications and remove the need for a consumer to run an HTTP server. The goal of this talk is to explore these ideas a little further. 
    </p>
    <p>
    This is not intended to be <a href="http://www.infoq.com/news/2012/02/websockets-rest">WebSockets/SEE versus REST</a> discussion but rather an exploration of how the two might compliment one another. Think swapping out the HTTP POST callbacks in <a href="https://code.google.com/p/pubsubhubbub/">Pubsubhubbub</a> with somehting like STOMP over WebSockets or simply Server-Sent Events. 
    </p>
    <p>
    There's still a few issues that I'm trying to work out or expand on such as:
    <uL>
    <li>Link relation types for an event stream. If you're using a WebSocket, how does one express the sub protocol (i.e. STOMP, XMPP, etc.) and/or message format coming over the connection? </li>
    <li>Similarly for Server-Sent Events, while the SEE event stream is it's own media type, the data element within the stream can be a nested media type such as JSON, XML, etc.. Having a means to indicate the nested type could be helpful</li>
    <li>
    Strategies for describing events or notifications
    </li>
    </uL>
    </p>

    </td>
  </tr>
  <tr>
    <th valign="top">Supplemental</th>
    <td valign="top">
    <ul>
      <li><a href="https://code.google.com/p/pubsubhubbub/">Pubsubhubbub</a></li>
      <li><a href="http://resthooks.org/">REST Hooks</a></li>
      <li><a href="http://blog.programmableweb.com/2012/01/30/webhooks-realtime-web/">Web Hooks</a></li>
      <li><a href="http://tools.ietf.org/html/rfc6455">WebSockets</a></li>
      <li><a href="http://www.w3.org/TR/eventsource/">Server-Sent Events</a></li>
      <li><a href="http://stomp.github.io/">STOMP</a></li>
      <li><a href="http://activemq.apache.org/websockets.html">STOMP + WebSockets (ActiveMQ)</a></li>
    </ul>
    </td>
  </tr>
  <tr>
    <th valign="top">Slides</th>
    <td valign="top"><a href="http://www.slideshare.net/damnhandy/real-time-web-ap-is">Real-Time Web APIs</a></td>
  </tr>
</table>