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