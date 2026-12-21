# Content Delivery Network (CDN) 
## Introduction

A Content Delivery Network (CDN) is a system of servers distributed across different geographical locations around the world. These servers work together to deliver website content quickly to users. The goal is to make websites load faster and run smoothly. When a user visits a website, the content is sent from a server that's close to the user, not from the main server that might be thousands of miles away. This helps cut down on delays and keeps the website working even when many people visit at the same time. Without a CDN, every request goes directly to the hosting server. That can slow things down. Cause problems if the server gets too busy. A CDN fixes this by saving copies of files like images, videos, stylesheets and scripts on each of its local servers. This way, the right content is always nearby, making the experience better for every user.

## How Does a CDN Work?
* A CDN works by using servers known as edge servers or Points of Presence (PoPs). These servers are distributed across different geographical locations. When a user wants to visit a website, the following process takes place:

* The user sends a request to load a website or one of its files.

* The request is directed to an appropriate CDN edge server based on factors such as network speed, latency, and server availability.

* The edge server checks whether the requested file is already stored in its temporary storage, known as a cache.

* If the file is found in the cache, it is sent directly to the user. This is called a Cache Hit.

* If the file is not available in the cache, the edge server requests it from the original hosting server, known as the Origin Server. This is called a Cache Miss.

* Once the CDN receives the file, it delivers it to the user and may store a copy in its cache for future requests, depending on the caching rules.

## Key Parts of a CDN

* **Origin Server**: The server that holds all the websites files and data.

* **Edge Servers**: Many servers placed in various places that keep copies of the website and send them to users who are nearby.

* **Points of Presence** (PoPs): Real or virtual spots where the CDN puts its equipment so that users close to those spots can get the site fast.

* **Caching**: The act of keeping a copy of the most requested items so that the Origin Server does not have to work as hard.


## Kinds of Content a CDN Sends

A CDN can send out kinds of web content:

* **Static Content**: Pictures, CSS files, JavaScript files, fonts and documents you can download. These things usually stay the same until someone updates them.

* **Dynamic Content**: Stuff made based on what a user asks for, like dashboards, search results and API responses. Some CDN services can make dynamic content load faster,. Caching it does not always work well.

* **Video and Audio Content**: Streaming sites use CDNs to send media to people in different parts of the world without wasting resources.

## Advantages of Using a CDN

1. **Performance**: The CDN delivers content from servers that are close to the user, which cuts down on network delay and makes the website load faster.

2. **Reduced Server Load**: The CDN’s edge servers serve content, so fewer requests reach the original server.

3. **Better Availability**: The CDN’s distributed network helps a website handle traffic spikes and stay online when a server or part of the network fails.


## Limitations of a CDN

Although a CDN can do good things, it also has some drawbacks:

* **Cache Invalidation**: When a website changes, old cached copies may still be shown until they expire or are removed.

* **Configuration Complexity**: Wrong caching rules can create problems, especially with dynamic or user specific pages.

* **Additional Costs**: A CDN provider may charge extra for bandwidth usage, requests and extra services.

## Real-World Applications

CDNs are used by modern websites and applications to send content quickly and efficiently.

Some common examples include:

* **Netflix**: Uses CDNs to send video streams to viewers.

* **Amazon**: Uses Amazon CloudFront to send website content, applications and other resources with low delay.

* **YouTube**: Uses CDNs to send video content to users in regions.

## References

- [What is CDN? How does it work?](https://www.youtube.com/watch?v=RI9np1LWzqw)
- [Cloudflare - What Is a CDN?](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/)
- [Google Cloud - Cloud CDN Overview](https://docs.cloud.google.com/cdn/docs/overview)
