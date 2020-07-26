### This is the main feature of Runnable.

Runnable does not directly provide a coding environment on a mobile device. Instead, it requires an internet connection to send user input to a backend server which evaluates the code and returns the output. Information on the backend can be found at https://github.com/team-stack-underflow/runnable-backend.

We use a [WebSocket channel](https://flutter.dev/docs/cookbook/networking/web-sockets) to communicate with the backend, and a [Stream class](https://api.flutter.dev/flutter/dart-async/Stream-class.html) to receive data and update the frontend. The specifications of the messages sent and received can be found [here](https://github.com/team-stack-underflow/lambdas/blob/master/API%20specification.md).

Packages used:
> [web_socket_channel](https://pub.dev/packages/web_socket_channel)