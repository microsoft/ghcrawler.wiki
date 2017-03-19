GHCrawler works like a traditional web crawler except it is crawling APIs rather than web pages. The crawler itself is a set of infinite loops where each iteration of the loop gets a request, fetches the corresponding resource, processes the response (optionally pushing more requests on the queues), and saves the processed document.

The key elements of the system are listed here and detailed further on this wiki:

1. Request -- A description of a resource to crawl and how to process and travere
1. Queues -- A collection of queues in priority order
1. Fetcher -- A mechanism for GET'ing resources from GitHub or the crawler's previous work
1. Processor -- A set of functions for processing the fetched resources 
1. Store -- A means of storing processed documents and providing them for future processing

## Execution model
To work with the crawler code you need to get into the mindset that there are only four primitive operations; Fetch, Process, Queue, and Save. Each iteration of the crawler loop can fetch at most one resource and produce at most one document to be saved. It may queue any number of additional requests.  The processing of a document must be completely stateless, and by the earlier definition, cannot fetch additional resources.

If an error happens anywhere in the crawler loop, the current request is requeued for reprocessing at a future time. If the same request is requeued too many times, it is put in a deadletter box for operator assessment. Of course, some errors are fatal and can be immediately deadletter'd. 

The execution of the crawler is depicted in the image below and detailed in the discussion that follows.

[[images/arch.png]]

## Requests
A request has four main parts; 
* type -- 
* url -- 
* policy -- 
* context --

## Queuing
The crawler 