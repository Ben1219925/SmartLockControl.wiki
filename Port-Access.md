To enable the flask server on the microcontroller to be viewable from any wifi network the port needs to be rerouted as follows.

1. Port Forwarding:

*    You need to set up port forwarding on your router to forward incoming traffic on a specific port (e.g., 5000) to your Flask server's IP address and port.

*    Log into your router's administration page (usually accessible via 192.168.1.1 or a similar address) and find the port forwarding section.

*    Create a new port forwarding rule that forwards traffic on port 5000 to the internal IP address of your Flask server (e.g., 192.168.86.134:5000).
2. Obtain Your Public IP Address:

    You can find your public IP address by searching "what is my IP" in a web browser or using a service like [WhatIsMyIP](https://www.whatismyip.com) 
Update the lambda function to use this public IP address