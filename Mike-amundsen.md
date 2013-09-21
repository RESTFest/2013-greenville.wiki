<table>
  <tr>
    <td valign="top" width="20%">
     <img src="http://amundsen.com/images/mca-photos/mca-icon-d.jpg" />
    </td>
    <td valign="top">
      <p>As API Architect at 
<a href="http://layer7tech.com/" title="Layer 7 Technologies">Layer 7 Technologies</a>, Mike Amundsen heads up the company's API Architecture &amp; Design Practice in North America. He is responsible for working with companies to provide insight into how best to capitalize on the myriad opportunities APIs present to both consumers and the enterprise.
</p>
<p>
An internationally-known author and lecturer, Amundsen is a recognized industry expert on subjects including distributed network architecture, Web application development and cloud computing. His recent work focuses on the role hypermedia plays in creating and maintaining applications that can successfully evolve over time. He has more than a dozen books to his credit, his book 
<a href="http://shop.oreilly.com/product/0636920020530.do">Building Hypermedia APIs with HTML5 &amp; Node</a> is often used as reference material in companies around the world. He is currently working on a new book with Leonard Richardson titled <a href="http://shop.oreilly.com/product/0636920028468.do">RESTful Web APIs</a>.</p>
    </td>
    <td valign="top">
      <ul>
        <li><a href="http://twitter.com/mamund">@mamund</a></li>
        <li><a href="http://amundsen.com">amundsen.com</a></li>
        <li><a href="http//amundsen.com/blog/">amundsen.com/blog</a></li>
        <li><a href="http://github.com/mamund">github.com/mamund</a></li>
        <li><a href="tel:+18597571449">+1.859.757.1449</a></li>
        <li><a href="mailto:mamund-AT-yahoo-DOT-COM">mamund-AT-yahoo-DOT-com</a></li>
      </ul>    
    </td>
  <tr>
</table>

<h3>Proposed Talks</h3>
<table>
  <tr>
    <th valign="top">Title</th>
    <th valign="top" align="left">Describing the Possible with ALPS</th>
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
Now that the use of hypermedia is gaining traction, there is also a renewed interest in other ways
to describe interactions between client and server. Some well-known examples are WSDL (2001), Atom Service Documents (2007), and WADL (2009). Few of these have gained wide adoption (outside the enterprise) but
they are still seen in the wild and discussed online.
</p>
<p>
Now there is a new set of description formats appearing including Swagger (2010?), RESTDesc (2011), ioDocs (2012), API Blueprint (2013), JSON-Home (2013), RSDL (2013) and even JSON Hyper-Schema (2013). All these designs have cropped up with the last year or so. What is it that all these attempts
have in common? And why do we continue to generate new IDL-like formats for the same general purpose - to 
describe Web interfaces? Maybe it is because these formats are attempting to describe the <b>wrong thing</b>.
</p>
<p>
What if, instead of describing the details of a particular <i>instance</i> of a service, there was an
IDL format that described the <i>service possibilities</i> within a problem domain? What if we could
describe all the possible data elements and actions without having to commit to ensuring each and
every possible resource for an implementation? What if we could decouple describing the domain from
describing the implementation details?
</p>
<p>
This talk covers the <i>Application-Level Profile Semantics</i> or ALPS (2013) IDL format. ALPS is designed
to describe problem domains in ways that allow both client and server to "understand" and "code-for"
all the possible transitions and data elements without having to constrain a server to a single
workflow or implementation. ALPS is both protocol- and media type-agnostic; you can use the same
IDL document to implement the solution using HTML for HTTP and Siren for WS. Servers are free
to create their own solutions within the problem domain with a high degree of confidence and any client
that also understands the same ALPS description will be able to successfully interact with that server -
even if they have never "met" each other before.
</p>
<p>
Is this possible? Does it solve a real problem? Let's find out!
</p>
    </td>
  </tr>
  <tr>
    <th valign="top">Supplemental</th>
    <td valign="top">
<ol>
<li><a href="http://en.wikipedia.org/wiki/Interface_description_language">IDL</a></li>
<li><a href="http://www.w3.org/TR/wsdl">Web Service Description Language (WSDL)</a></li>
<li><a href="http://www.w3.org/Submission/wadl/">Web Application Description Langauge (WADL)</a></li>
<li><a href="http://tools.ietf.org/html/rfc5023#section-8">Atom Service Documents</a></li>
<li><a href="https://github.com/wordnik/swagger-core/wiki">Swagger</a></li>
<li><a href="http://static.googleusercontent.com/external_content/untrusted_dlcp/research.google.com/en/us/pubs/archive/37427.pdf">RESTDesc</a></li>
<li><a href="https://github.com/mashery/iodocs">ioDocs</a></li>
<li><a href="https://github.com/apiaryio/api-blueprint/blob/master/API%20Blueprint%20Specification.md">API Blueprint</a></li>
<li><a href="http://tools.ietf.org/html/draft-nottingham-json-home-03">JSON Home Documents</a></li>
<li><a href="http://www.balisage.net/Proceedings/vol10/html/Robie01/BalisageVol10-Robie01.html">Resource Service Description Language (RSDL)</a></li>
<li><a href="http://json-schema.org/latest/json-schema-hypermedia.html">JSON Hyper-Schema</a></li>
<li><a href="http://alps.io/spec/">Application-Level Profile Semantics (ALPS)</a></li>
</ol>
    </td>
  </tr>
  <tr>
    <th valign="top">Slides</th>
    <td valign="top">
<a href="https://docs.google.com/presentation/d/1kWeqnKGhVbKeCEXgKPBF1NeXBooh0YLbHHakF6OMOzI/edit?usp=sharing">
Describing the Possible with ALPS.
</a>
   </td>
  </tr>
</table>
<!--
<table>
  <tr>
    <th valign="top">Title</th>
    <th valign="top" align="left"></th>
  </tr>
  <tr>
    <th valign="top">Level</th>
    <td valign="top"></td>
  </tr>
  <tr>
    <th valign="top">Abstract</th>
    <td valign="top"></td>
  </tr>
  <tr>
    <th valign="top">Supplemental</th>
    <td valign="top"></td>
  </tr>
  <tr>
    <th valign="top">Slides</th>
    <td valign="top"></td>
  </tr>
</table>
-->