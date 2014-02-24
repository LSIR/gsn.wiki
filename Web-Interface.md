This is a presentation of the web interface bundled with GSN. It can be used as a starting point for creating another one.

In GSN we separated the look and feel of the web interface from the underlying processing components. This design enables other users to provide their own web interface over the GSN. In this section we describe both the current server side protocol and the currently available web interface which visualizes the data from the server. While the server side component is fixed with GSN, the client side web interface can be changed based on the users and applications.

## Server-Side protocol

GSN provides several HTTP request handlers that can be used to request data about sensors. These are presented hereafter. 