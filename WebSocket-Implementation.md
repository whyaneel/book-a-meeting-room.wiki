## WebSocket Protocol Setup (Backend)
### Broker Backed Messaging
- StompEndpoint - `/ws-prototype`
    - StompClient is created with the above endpoint, which means WebSocket connection is established.
- In Memory MessageBroker
    - Application DestinationPrefixes - `/booking`  
        - Any messages that come to above prefix will be routed to `@MessageMapping(“/message/{uuid}”)` annotated methods
            - @Payload ChatMessage
    - SimpleBroker - `/meetingroom` 
        - `@SendTo("/meetingroom/{uuid}”)` will carry the message (whatever method returns) back to the clients, whoever subscribed to `/meetingroom/{uuid}` 

### WebSocket Event Listeners
- Log when a new client is connected and disconnected
    - Connect
    - Disconnect

## UI Interactions with WebSocket Protocol (FrontEnd)
Simple Web UI Added with 2 Buttons
- `Book Meeting` (Establishes WS Connection)
- `Send` (Sends Message To Server and Receives Message From Server)

When we click on `Book Meeting` and `Send` buttons the interactions and messaging will look as follows

### **SockJS-StompClient Interactions**
<img width="750" alt="SockJS-StompClient Interactions" src="https://user-images.githubusercontent.com/29258789/68180756-dcd88000-ffcf-11e9-8ef1-9136b91fea9f.png">

### **Websocket Messaging**
<img width="1034" alt="Websocket Messaging" src="https://user-images.githubusercontent.com/29258789/68180771-ef52b980-ffcf-11e9-9550-4db7729fda92.png">

