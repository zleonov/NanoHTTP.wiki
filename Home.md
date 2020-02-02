Introduction
============

NanoHTTP is simple, easy-to-use, lightweight HTTP Client for Java 8.

Traditionally, if you wanted to do an HTTP call in Java, you had to use the [HttpURLConnection](https://docs.oracle.com/javase/8/docs/api/java/net/HttpURLConnection.html) class in the *java.net* package. Unfortunately *HttpURLConnection* is a low-level API that is unintuitive at best and downright awful at worst. The resulting code is cumbersome and hard to understand. If you’re wondering what a nightmare the API is, see this StackOverflow [post](https://stackoverflow.com/questions/2793150/how-to-use-java-net-urlconnection-to-fire-and-handle-http-requests/2793153#2793153).

NanoHTTP solves this by wrapping [HttpURLConnection](https://docs.oracle.com/javase/8/docs/api/java/net/HttpURLConnection.html) in a user friendly API.

In this wiki I will try to provide a readable user guide with some simple examples to demonstrate the most common features of NanoHTTP.