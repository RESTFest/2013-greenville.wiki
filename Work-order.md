# Work order

## Abstract

This document proposes a generic "Here is some work" document. It provides user agents with a clear way of identifying work, and what to do in order to complete the work, and what to do when work has completed.  It is intended to be consumed by client components that have been programmed to perform specific tasks.

## Introduction

In the context of workflow systems, there is a need for specialized workers (software programs) that perform a narrow task, like building some code, booting a server or sending an invoice.  In distributed workflow systems, these workers may be far apart, possibly under different jurisdictions, with no way of interacting.  A worker needs to be able to decide if the work solely based on a single interaction with the server, and then perform the work.  The media type `application/vnd.mogsie.work-order+json` aims to provide a simple format that allows servers and agents to gain a shared understanding that here is work that needs to be done.

Using this media type it will be possible to construct machine agents (automotons) that, when they discover a `application/vnd.mogsie.work-order+json` document which conforms to the agent's requirements, will be able to perform their (narrow) work, and report back when they're done.

## Work Orders

A simple work order may look like this:

    {
      "type": ".../build-some-code",
      "input": {
        "source" : "https://exmample.com/example.git",
        "revision" : "463a7b891ab678ffa07bc",
        "type": "nodejs"
      },

      "start": "/work-orders/31789abc/take",
      "progress": "/work-orders/31789abc/report-progress",
      "complete": "/work-orders/31789abc/completed",
      "fail": "/work-orders/31789abc/failed"
    }

There are two main parts to a work order:
* the input to the agent identifying the work to be done (`type` and `input`)
* the hypermedia controls used to advance the state of the agent (the rest)

## Identifying the work to be done

The `type` and `input` attributes are all the worker needs to have in order to determine if the work at all fits the agent.  If an agent is good at sending e-mails, it shouldn't try to perform work that is clearly labelled that it has to do with stopping a server.

### The `type` attribute

The MANDATORY type attribute describes the domain specific types of work.  Agents SHOULD use this information to figure out if they are supposed to even attempt carrying out the work shown.  The `type` attribute MUST be an absolute URI.

It is expected that a registry of types be maintained to increase interoperability between workers.

### The `input` attribute

This optional attribute contains arbitrary information that is needed to carry out the work; this is an open-ended JSON structure, which is specific to the domain of the worker.

The contents of the `input` will vary wildly depending on the `type` of work being described.  For a work order describing the need to _send a tweet_ the `input` might need to state the message of the tweet.  On the other hand, a work order describing that a certain sound should be played on the machine's internal speaker, probably has a URL for the sound.

It is expected that the registry for types of work includes a description of the requirements for the input for each type.

## Hypermedia controls:

These controls identify other resources that govern the work itself. Each of these controls mean something very specific, and an agent should follow them when certain situations occur.  Most of the controls are non-idempotent, and unsafe, POST . These "controllers" allow the agent to inform the server about the agent's progress and ultimately complete the work.

### The `start` control

When this control is present, an agent SHOULD invoke it and await a successful response before work starts.  This control is added to work items where it is important that the same piece of work isn't worked on by two agents at the same time.  The server in question might achieve this by only responding successfully once; only one agent would "get" the work item.

    POST (something ....)
    ...
    { "about" : "something about the agent perhaps, for logging purposes" }

If the response is not successful, the agent MUST NOT start working on the work, and disregard the item.  In this case the agent should continue to find other work to do.

For 5xx server errors, the client may of course retry at a later time, as specified in _HTTP_. For 4xx errors, the client should respond as appropriate.  In particular, a 409 CONFLICT typically indicates that the item is not available anymore, possibly because another agent has already started work.

### The `progress` control

When this control is present, the agent MAY invoke it whenever it wants to report progress about the work.  Progress SHOULD be reported using a [Status document](https://github.com/tavis-software/Status/) `application/status+json` or `application/status+xml` document.

> TBD: it would be nice to include an estimate of how much time is left (in seconds):

> TBD: does this require the server to always accept both media types? Is this too restrictive?  how should the server indicate its preferred media type?  HAL, REL and Type to the rescue? Hmm...

    POST /...
    Content-Type: application/status+json

    { "status" : {
        "state" : "ok",
        "progress" : "2/73",
        "message" : "Checking out source code"
      }
    } 

The response from invoking this control is another document that describes the current state of the work order (see `cancel`, below), it is

For long running work (e.g. several minutes) the agent SHOULD report progress every few minutes to ensure that the origin server doesn't think that the agent has died.

### The `complete` control

When the `complete` control is present, the agent MUST (SHOULD?) invoke it when work has been completed, optionally passing along with it the results of the work, if applicable.  Any media type goes; some agents want to provide results as a binary file (e.g. a JPEG image), others just some JSON data or plain text.

    POST ...
    Content-Type: anything

The format of the `complete` method is governed by the `type` of work.  Again, it is expected that the registry that describes the types of work will include information about the desired response (their media type)

A successful response indicates that the work has been handed off, and the agent can continue looking for work, typically by backing up a few paces.

> TBD: If you POST to _/.../complete_ and get a 200 OK, isn't the agent really _obliged_ (per follow-your-nose) to process the response to continue to the next state?  Is it cheating to say that the agent should now "look for more work"?

### The `cancel` control

Cancellation is what happens if the server decides that it no longer is interested in the completion of work.

> Note: If the agent no longer wants to continue, use the `fail` control instead.

Cancellation is something that happens in two phases.  Phase one happens as a response to the "progress" hypermedia control.  So to start things off, the agent needs to be reporting its progress. The response from the progress SHOULD be another Status document.  The Status document may indicate that the server no longer wants the work to continue, by setting the "state" to "error"

    200 OK
    Content-Type: application/status+json
    
    { "status" : {
        "state" : "error",
       }
    }

> TBD: Consider extending the "state" attribute of Status documents to include "cancelled".

If the Status document does indicate an error, the Agent should
- stop working on whatever it is doing, in a graceful manner.
- if the `cancel` control is present, the agent SHOULD invoke it.

The `cancel` control informs the origin server that the agent successfully cancelled the work.  If the agent is unable to cancel the work, it should ignore the desire to cancel the work and `complete` the work as normal.

### The `fail` control

When the `fail` control is present, the agent SHOULD invoke it if it has started progress on a work item, but is unable to complete for whatever reason.  This control informs that the work could not be completed, and the agent is no longer working on this work.

## Example interaction

Here's an example of an exchange between a client that's able to perform some work, and a server that provides work orders.  Here "WORK_ORDER" signifies the media type that describes one piece of work that needs to be done.  The exchange is probably the simplest of exchanges.

Like a browser needs a home page, the agent starts out with the URL it was configured by its owner to start at.  In our example it sees a Collection+JSON which contains perhaps three or four items, retrieves one of the `vnd.WORK_ORDER`s, performs the work described in the work order, and finally reports back.

First, this agent receives a collection+json.  Other agents might prefer other ways to discover work orders, e.g. atom feeds.

    > GET /work-queue
    < 200 OK Content-Type: collection+json
    # the agent is now looking at a collection of (open) work orders.

The agent finds the work order (using meta data in the collection), and selects one to work on. Let's say `/work-orders/su9fw` is one of the items:

    # The robot follows that link:
    > GET /work-orders/su9fw
    < 200 OK Content-Type: application/vnd.mogsie.work-order+json
    
    {
      "type": "http://mogsie.com/static/work/compile-some-code/nuget",
      "input":
      {
        "source" : "http://github.com/tavis-software/Link",
        "test": "Tavis.Link.nuspec"
      }

      "start": "/work-orders/su9fw/take",
      "progress": "/work-orders/su9fw/progress",
      "complete": "/work-orders/su9fw/completed",
      "fail": "/work-orders/su9fw/failed"
    }

The agent is now looking at a work order which we'll assume the agent knows how to handle.  In other words it knows how to compile some code according to nuget; it knows where to pull the source.  The media type describes what to do with the `start`, `progress` links, etc.

Since it contains the `start` hypermedia control, it is obliged to invoke it

    > POST /work-orders/su9fw/take
    > Content-Type: TBD:
    < 204 NO CONTENT

The agent can now start working.  Downloading stuff, compiling, deploying code, whatever it's told to do, whatever it's good at.

Presumably the agent now performs the work described in the work order, and upon completion

    # The agent has completed the work; in the work o
    > POST /work-orders/su9fw/complete (some data)
    < 204 NO CONTENT

With the successful handoff of the work, the agent can go back to the queue to grab another item.

# (Proposed) Registry of Work Order Types:

The work order types MUST be URLs that SHOULD provide documentation about its intended use, inputs and outputs and other non-functional requirements.

## `http://mogsie.com/static/workflow/play-sound`

Plays a sound on a machine's speakers.

### Input
* `uri`: (required string) URI of the sound to play
* `volume` (optional number between 0 and 100) volume to play the sound

### Output

none