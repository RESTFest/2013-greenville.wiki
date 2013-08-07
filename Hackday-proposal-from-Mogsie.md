[[Erik Mogensen]]'s hackday proposal!

# Abstract

The hack day will center around a new media type designed for machine-to-machine interactions.  The media type describes "work that needs to be done".  When an agent receives a document of this type, it may find:

1. what needs to be done
2. any information about the work that needs to be done
3. how progress about the work can be reported
4. how to indicate that work has been completed

Using this media type it will be possible to construct machine agents that, when given a fitting instance of the document, will be able to perform their (narrow) work, and report back upon completion, failure, etc.

# Introduction

In order to achieve machine-to-machine hypermedia, the media types and affordances need to be laid down so that messages can be exchanged and understood.

Just like browsers understand HTML and CSS and so on, a machine-to-machine client needs to understand certain media types minted for machine work. An example of this is [Collection+JSON](http://amundsen.com/media-types/collection/) which allows machine clients to understand collections of other resources.

In this hackday we will be working with a media type which describes "work that needs to be done".  The type of work itself is left unspecified, just like Collection+JSON doesn't specify what things can be put in the collection.  The work can be anything, like turning on a light bulb or tweeting a message.

# Example interaction

Here's an example of an exchange between a client that's able to perform some work, and a server that provides work orders.  Here "WORK_ORDER" signifies the media type that describes one piece of work that needs to be done.  The exchange is probably the simplest of exchanges.

    > GET /work-queue
    < 200 collection+json
    # agent now has a collection of (open) work orders.
    # In it /some-work-order is one of the items. 
    > GET /some-work-order
    < 200 WORK_ORDER
    # agent now has a work order which we'll assume the agent knows how to handle
    # it also finds out where to report completion of work (e.g. /some-work-order)
    ...
    # The agent has completed the work
    > POST /some-work-order (some data)
    < 200 OK
    # Agent grabs another item from the queue, etc...

Here, the agent starts by retrieving a list of work items, finds one, performs the work described and then reports back that the work completed.

Now let's look at an example work order itself.  It's a Collection+JSON profile:

    {
      "collection" : 
      {
        "href" : "...",
        "links: [
          {"rel" : "profile",                 "href" : "http://.../work-order"},
          {"rel" : "http://.../type-of-work", "href" : "http://.../send-a-tweet"}
        ]
        "items" :
        [
          {
            "href" : "...",
            "data" :
            [
              { "name" : "handle", "value" : "mogsie"},
              { "name" : "message", "value" : "Hey, Erik, check this out!!"}
            ],
            "links" : [
              {"rel" : "http://.../complete-work", "href" : "...", "prompt" : "Complete work"}
            ]
          }
        ]
      }
    }
 
Things to note:

1. The Collection+JSON profile is specified
2. An additional link relation describes the type of work ("send-a-tweet") for agents to figure out if they are supposed to even attempt carrying out the work
3. The `data` contains arbitrary information needed to carry out the work
4. The `links` contain a link relation that indicates where the work 

to be continued