### HTTP Messages

HTTP Start Lines
- For requests, this is the method we will use to send data to the server
> - Mostly applies when we're sending form data to a site. (if we're not sending form data, we use GET)
>
> - GET: Sends data within the message URL
>
> - POST: Sends data within the body of a message
- POST messages are slightly more secure:
> - GET can be cached, POST messages are not
>
> - GET remains in the browser history, POST does not
>
> - GET has length restrictions, POST does not

- For responses, this is the status code indicating the result of our request

<img width="1029" height="355" alt="{0286B966-1391-4EC1-A742-76A5C76A3628}" src="https://github.com/user-attachments/assets/a7fb008b-5939-4f08-9a68-fa44b50598cb" />

Important Response Status Codes
- 200: Request successful
- 301: Site has moved (often for switch to HTTPS)
- 304: Page not modified since last request
- 400: Malformed request from client
- 401: Client not authorized to view page
- 403: Client forbidden from viewing page
- 404: Page not found on server
- 500: Internal error on server

All HTTP messages fall into two types: request messages and response messages

Request messages request an action from a web server.

Response messages carry results of a request back to a client.

<img width="700" height="308" alt="{1C35149D-3D8A-451B-A67D-43CA9731D2D2}" src="https://github.com/user-attachments/assets/86c09078-acdc-49ee-bf55-60b9e6fdfc67" />

- Both requests and response message have the same basic message structure:

Start lines: The beginning of every HTTP message.
> For requests: Tells the server what to do
>
> For responses: Tells the client what happened 

Headers: Important metadata about the message
> sent in the form "name:value"

Content: the content being returned to the client

> Example HTTP request Message 

<img width="1177" height="408" alt="{1C8446D3-BF41-4F1C-A2C9-874AFDB7C6B9}" src="https://github.com/user-attachments/assets/79eca546-81ef-403a-a277-c46bccd801e1" />

Important request headers:
- Host: The domain name the browser is looking for
> Servers may host multiple sites under the same IP, so they need to know which one you're looking for!
- User-Agent: Information about the requestor 
> Browser data, OS data, system language
>
> Used by servers to tailor their response based on the client.
- Referrer: What page are you coming from?
- if-modified-since: if page has not changed since this data, we can use the cached version on the client

- Example HTTP Response message

<img width="883" height="525" alt="{37F94BD3-4103-4328-9E0F-28E94D36CB5E}" src="https://github.com/user-attachments/assets/f7847d4d-37b4-480c-b57b-908494af961b" />

Some important response headers:
- Cache-Control: if (and how long) to cache page on client
- Content-Type: The type of content being returned
> Used by clients to decide what program to use to display the data.
- Last-Modified: When the page was last modified
> If before data from If-Modified-Since, use cached page instead

### HTTP GETs and POSTs

What we've seen so far

- Basic layers of HTTP messages:
1. Start line
> Request: Method such as GET, HEAD
>
> Response: Status Code
2. Headers
3. Body:
> Typically Response Only
>
> POST is a request that uses the body

Based on our captures... what do we know about HTTP Message privacy

### HTTP Message Privacy

- As we have seen in captures, anyone who is able to access a HTTP packet can read the contents
- That means all headers (Response and Request)
- All html returned from the site (Responses)
- And... any data sent from the client to the server when completing forms

### A bit about Forms
- A webform, web form or HTML form on a web page allows a user to enter data that is:
> Processed by a script in the browser (client-side)
>
> Or sent to a server for processing (server-side)

- Forms are enclosed in the HTML <form> tag
> This tag specifies the communication endpoint the data entered into the form should be submitted to
>
> and the method of submitting the data, GET or POST

### Sample Form

<img width="813" height="338" alt="image" src="https://github.com/user-attachments/assets/a71246bc-1e53-492a-8115-6c3870e152cc" />

### GET and POSTs

GET: sends form data to the server in the URL
- Passes them as key/value pairs following in the "Query String" (after the ?)
- For example:
> GET /test/demo_form.asp?first_name=adam%last_name=goldstein HTTP/1.1
>
> Host: demo-site.com

POST: sends the data in the body of the request
- For example:
> POST /test/demo_form.asp HTTP/1.1
>
> Host: demo-site.com
>
> first_name=adam&last_name=goldstein

So - what is the impact of using the different methods?
- GET requests:
> Can be cached
>
> Remain in the browser history
>
> Can be bookmarked
>
> should never be used when dealing with sensitive data
>
> Have length restrictions
- POST requests:
> are never cached
>
> do not remain in the browser history
>
> cannot be bookmarked
>
> have no restrictions on data length

Useful Comparison Table:

<img width="1156" height="823" alt="image" src="https://github.com/user-attachments/assets/bfdf9b4f-f9f6-4f5c-b66d-e5f3c0432b94" />
