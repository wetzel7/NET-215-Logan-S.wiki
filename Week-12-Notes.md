### Identifying and locating resources

URIs
- Each web server resource has a unique name, so clients can point out what resources they are interested in
- The server resource name is called a uniform resource identifier, or URI
- URIs are like the postal addresses of the internet, uniquely identifying and locating information resources around the world.

### URLs

URLs
- The uniform resource locator (URL) is the most common form of URI
- URLs describe the specific location of a resource on a particular server

<img width="733" height="288" alt="{E5383268-4F0C-4645-AB00-AC0A05228A29}" src="https://github.com/user-attachments/assets/885f9c9c-1876-4dde-bd1d-3bf58cd65200" />

<img width="864" height="274" alt="{49CB5B09-BBBE-4F55-81D9-924D96EF7B2B}" src="https://github.com/user-attachments/assets/8fa655ae-e3fc-429d-b0d4-32d60ae20869" />

Most URLs follow a standardized format of three main parts:
- The first part of the URL is called the scheme, and it describes the protocol used to access the resource. Usually this is the HTTP protocol (http://)
- The second part gives the server Internet address (www.joes-hardware.com)
- The rest names a resource on the web server (e.g /specials/saw-blade.gif)
Today, almost every URI is a URL

### Absolute and Relative Paths

- Absolute paths always include the domain name of the website, including "http://www".
> http://www.mysite.com
>
> http://www.mysite.com/graphics/image.png
>
> http://www.mysite.com/help/articles/how-do-i-set-up-a-webpage.html
- Relative paths only point to a file or a file path
> index.html
>
> /graphics/image.png
>
> /help/articles/how-do-i-set-up-a-webpage.html

### Relative Paths

- When a user clicks a relative paths, the browser takes them to that location on the current site.
- For that reason you can only use relative paths when linking to pages or files within your site, and you must use absolute paths if you're linking to a location on another website.
> <a href="linkhere.html">Click Me</a>
- This link points to a filename, with no path provided. This means that linkhere.html is located in the same folder as the page where this link appears

### Understanding "Web Roots"

- Paths in URLs are not the same as full file system paths on the server
> They start at the "web root" directory

- Web Root Directory:
> The folder which web server software use to publish web resources
>
> for example, in apache on linux it is often /var/www/html
>
> In IIS for windows it is often C:\InetPub

### URL and Web Root Example

- Imagine the URL: http://test.com/cncs/cyber.html
> - cncs is a folder
> - cyber.html is the file (resource)

- So where would you find cyber.html on the local filesystem?
> - On an apache server, cyber.html could be found in /var/www/html/cncs/cyber.html
>
> On an IIS server, cyber.html could be found in c:\InetPub\cncs\cyber.html

- So if apache is used, could http://test.com/var/www/html/cncs/cyber.html locate the same cyber.html file?
- No, because URL path starts from the Web Root
- So the filesystem path in the URL would be 
> /var/www/html/var/www/html/cncs/cyber.html

### Foundation of the web

3 foundations of the web:
1. consistent formatting of resource/documents
> Hypertext markup language
2. Addressing scheme to uniquely locate any resources on the web
> uniform resource locators (URLs)
3. Protocol for exchanging resource on the web
> Hypertext transfer protocol (HTTP)

### HTTP Overview 

<img width="905" height="228" alt="{4EE13D3C-C6B0-4B04-B2B8-3BAA9F008A71}" src="https://github.com/user-attachments/assets/72629f6f-249c-47b3-8849-f87850ceaba5" />

### HTTP and TCP 

- HTTP relies on TCP/IP for network communications

- TCP provides reliable, connection oriented transmission

- TCP provides sequencing and error-checking -- which is needed for HTTP to work on a complex and dynamic network like the internet

### Simple HTTP Connection

In TCP, you need the IP address of the server computer and the TCP port number associated with the specific software program running on the server

<img width="641" height="131" alt="{5B62D070-20FB-4E58-BF84-EEA0F6883C2F}" src="https://github.com/user-attachments/assets/38a5d467-47aa-4e2e-aa01-d7e6bf0b4aa3" />

- The first URL has the machine's IP address, "207.200.83.29", and port number 80

- The second URL doesn't have a numeric IP address;
- Hostnames can be converted into IP addresses through Domain Name Service

- The final URL has no port number. When the port number is missing from an HTTP URL, the client assumes the default of 80

### Web Resources

- a Web resource is the source of web content
- Static file on the web server's filesystem. These files can contain anything:
> Text files
>
> HTML files
>
> Microsoft Word files
>
> Adobe acrobat files, jpeg image files, avi movie files, or any other format
- Dynamic content resources can generate content. For example
> Based on your identity
>
> Or on the time of day
>
> Or a live image from a camera
>
> Or let you trade stocks, search real estate databases, or buy gifts from online stores