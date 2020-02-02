Calls
=====
NanoHTTP's main job is to send your requests to the HTTP server and parse the responses returned by the HTTP server in a convenient way.

The "Hard" way:
---------------
Without using a third party client to make HTTP calls in Java you would have to write code like this:

```Java
final URL resource = ...
final HttpURLConnection connection = (HttpURLConnection) resource.openConnection();

connection.setRequestMethod("GET");  // default

try (final InputStream in = connection.getInputStream()) {  
    
    final ByteArrayOutputStream out = new ByteArrayOutputStream();
    
    int n;
    byte[] buffer = new byte[1024];
    while ((n = in.read(buffer, 0, buffer.length)) != -1)
    out.write(buffer, 0, n);
 
    final byte[] bytes = out.toByteArray();
    final String str = new String(bytes); //  platform's default charset
    
    System.out.println(str);
    
} catch (IOException e) {    
    e.printStackTrace();
}
```

There are several problems with the above code. First, we did not check the ``Content-Type`` to see if a charset was specified. The resulting string may be unreadable if the default charset does not match the charset specified in the response. Second, if an error occurred, we will have very little information about what happened. ``HttpURLConnection`` throws ``IOException``s which do not parse or even provide access to the headers returned by the server.

