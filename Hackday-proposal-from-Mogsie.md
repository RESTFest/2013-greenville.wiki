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
      "report-progress": "..."
      "query-status": "..."
      "complete": "..."
      "fail": "..."
    }
 
Things to note:

1. `type` provides agents with a way to understand domain specific types of work (here  "send-a-tweet") for agents to figure out if they are supposed to even attempt carrying out the work shown.
2. The `input` contains arbitrary information needed to carry out the work; this is an open-ended JSON structure, which is specific to the domain of the worker.
3. The rest of the attributes, (e.g. `start` and `complete`) identify resources that govern the work itself.  Each of these should be POSTed to using different types of documents.  These "controllers" allow the agent to inform the server about the agent's progress and ultimately complete the work.  Most of the specification for this media type describes what each of these attributes mean, and how they are used by agents.

## `start`

When this control is present, an agent SHOULD invoke it and await a successful response before work starts.  This control is added to work items where it is important that the same piece of work isn't worked on by two agents at the same time, by only responding successfully once.

### Invoking

POST (something ....) TBD

## `report-progress`

When this control is present, the agent MAY invoke it whenever it wants to report progress about the ...

## `query-status`
## `complete`
## `fail`


# Hack day

to be continued