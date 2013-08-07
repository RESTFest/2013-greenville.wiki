[[Erik Mogensen]]'s hackday proposal!

# Abstract

The hack day will center around a new media type designed for machine-to-machine interactions.  The media type describes "work that needs to be done".  When an agent receives a document of this type, it may find among other things:

1. what needs to be done
2. any information about the work that needs to be done
3. how progress about the work can be reported
4. how to indicate that work has been completed

Using this media type it will be possible to construct machine agents that, when given a fitting instance of the document, will be able to perform their (narrow) work, and report back upon completion, failure, etc.

# Introduction

In order to achieve machine-to-machine hypermedia, the media types and affordances need to be laid down so that messages can be exchanged and understood.

Just like browsers understand HTML and CSS and so on, a machine-to-machine agent needs to understand certain media types minted for machine work. An example of this is [Collection+JSON](http://amundsen.com/media-types/collection/) which allows machine clients to understand collections of things, and even manipulate them.

In this hackday we will be working with a media type which describes "work that needs to be done".  The type of work itself is left unspecified, just like Collection+JSON doesn't specify what things can be put in the collection.  The work can be anything, like booting a server or tweeting a message.

# Example interaction

Here's an example of an exchange between a client that's able to perform some work, and a server that provides work orders.  Here "WORK_ORDER" signifies the media type that describes one piece of work that needs to be done.  The exchange is probably the simplest of exchanges.

    > GET /work-queue
    < 200 OK Content-Type: collection+json
    # agent now has a collection of (open) work orders.
    # In it /some-work-order is one of the items. 
    > GET /some-work-order
    < 200 OK Content-Type: vnd.WORK_ORDER (TBD)
    # agent now has a work order which we'll assume the agent knows how to handle
    # it also finds out where to report completion of work (e.g. /some-work-order)
    ...
    # The agent has completed the work
    > POST /some-work-order (some data)
    < 200 OK
    # Agent grabs another item from the queue, etc...

Here, the agent starts by retrieving a list of work items, finds one, performs the work described and then reports back that the work completed.

Now let's look at an example work order itself.

# Example work order

It's a JSON document!

    {
      "type": "send-a-tweet"
      "input":
      {
        "handle" : "mogsie",
        "message": "Hey, Erik, check this out!!"
      }
      "start": "..."
      "progress": "..."
      "complete": "..."
      "fail": "..."
    }

# The attributes of the work order

The `type` and `input` attributes are described below, and the rest of the attributes, (e.g. `start` and `complete`) identify other resources that govern the work itself.  Each of these should be POSTed to using different types of documents.  These "controllers" allow the agent to inform the server about the agent's progress and ultimately complete the work.

## `type`

Type provides agents with a way to understand domain specific types of work (here "send-a-tweet") for agents to figure out if they are supposed to even attempt carrying out the work shown.

## `input`

This attribute contains arbitrary information needed to carry out the work; this is an open-ended JSON structure, which is specific to the domain of the worker.

## `start`

When this control is present, an agent SHOULD invoke it and await a successful response before work starts.  This control is added to work items where it is important that the same piece of work isn't worked on by two agents at the same time.  The server in question might achieve this by only responding successfully once; only one agent would "get" the work item.

    POST (something ....) TBD

## `progress`

When this control is present, the agent MAY invoke it whenever it wants to report progress about the work.  Progress may be reported using a complete factor (a decimal from 0 to 1) and/or an estimate of how much time is left (in seconds):

    POST /...
    Content-Type: TBD

    { "factor": 0.7847, "remaining": 92 }

The response from this is a document that describes the current state of the work order.  This allows the owner of the work order (the server) to inform that the work is no longer needed:

    200 OK
    Content-Type: TBD

    { TBD }

For long running work (e.g. several minutes) the agent SHOULD report progress every few minutes to ensure that the origin server doesn't think that the agent has died.

## `complete`

When the `complete` control is present, the agent MUST (SHOULD?) invoke it when work has been completed, optionally passing along with it the results of the work, if applicable.  Any media type goes; some agents want to provide results as a binary file (e.g. a JPEG image), others 

    POST ...
    Content-Type: anything

A successful response indicates that the work has been handed off.

## `cancel`

When the `cancel` control is present, the agent SHOULD invoke it when it receives a response from the `progress` control that indicates that the work should be cancelled.  The `cancel` control informs the origin server that the agent successfully cancelled the work.

## `fail`

When the `fail` control is present, the agent SHOULD invoke it if it has started progress on a work item, but is unable to complete for whatever reason.  This control informs that the work could not be completed, and the agent is no longer working on this work.

# Hack day

It would be cool to have the attendees write small workers that can do various things like play sounds on their speakers, or take a photo with a webcam, and have servers that pass out work to these agents as it sees fit.

To do this, we would need a server that can add work to various queues; we would need to define some different types of work with their inputs and outputs; not very hard.

Metacomment
> At the moment there is no server that implements this; but it shouldn't be too hard to whip one up before REST Fest, at least one that provides the MUSTs.
>
> An additional piece of this problem domain is that of deciding what work goes into what queue.
>
> Traditionally you might implement that logic on the server, but my plan is to have a similar type of media type which allows an agent to literally be in control over the other agents by instructing the server about what work should be in what queues, based on what work completes where and so on.






to be continued