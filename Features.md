Features
========

 1) Multi HTTP versions: The server configuration may set the version
  of HTTP to response: HTTP/0.9 HTTP/1.0 HTTP/1.1 .
  HTTP/2.0 may be possible with a future modules.

 2) Keep Alive connection: The client connection may be keep between
 several request.

 3) HTTP pipelining: The server in HTTP/1.1 and over may receive several
 requests and send response in the same time.
 
 5) HTTP streaming: A module may send big binary file or live streaming.

 4) HTTPS: SSL connection is available as module with mbedtls library.

 5) CGI/1.1: CGI scripts may be call from the client. The server may
 run "webmin".

 6) Authentication: to do

