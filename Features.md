### Multi HTTP versions:
The server configuration may set the version of HTTP to response: HTTP/0.9 HTTP/1.0 HTTP/1.1 .  
HTTP/2.0 may be possible with a future modules.

### Keep Alive connection:
The client connection may be keep between several request.

### HTTP pipeline:
The server in HTTP/1.1 and over may receive several
requests and send response in the same time.
 
### HTTP streaming:
A module may send big binary file or live streaming.

### HTTPS:
SSL connection is available as module with mbedtls library.

### CGI/1.1:
CGI scripts may be call from the client.  
The server may run "webmin".

### Authentication: 
Basic authentication is available for only one account.  
New authentication rules may be implemented in the future.
