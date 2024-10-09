Originzero low-code workflow automation tool has some core nodes. In addition, it aims to create a node system that can be easily developed by collaborators. In other words, the nodes in the current system are of course not enough to create some systems, the main goal is to create an extensible node system. In this way, everyone can develop their own nodes with a little javascript and a little typescript knowledge. This document includes the descriptions of the core nodes developed by Originzero developers so far. This document is important for understanding the core nodes as well as the working mechanism of a flow.

- [Trigger](#trigger)
- [Constant](#constant)
- [Notification](#notification)
- [Calculate](#calculate)
- [Combine](#combine)
- [Split](#split)
- [Delay](#delay)
- [HTTP Request](#http-request)

### Trigger
![Ekran Resmi 2024-10-04 17 47 04](https://github.com/user-attachments/assets/3cbe28e1-5212-48ad-b307-979a082e9a8b)

Trigger node is used to manually trigger the flow by pressing the button on it. In addition to pressing the button on it, you can also trigger the flow by specifying intervals or time intervals from the configuration screen. Note: In order to execute a flow, you must add at least 1 trigger node to the editor. Because the entire system needs to be triggered from one or more places before it starts working. The trigger node performs this triggering process. You can send the message you want to the node you connect to.


### Constant
![Ekran Resmi 2024-10-04 17 47 21](https://github.com/user-attachments/assets/18ba41a4-6d3a-4f0f-b5e1-f4625c3be881)

Constant node is the node that will come in handy when you want to use constant variables. When the flow is first executed, the constant nodes in the flow are detected and the message in it is written to the output values ​​of the node. They can be thought of as variables in traditional programming.


### Notification
![Ekran Resmi 2024-10-04 17 47 47](https://github.com/user-attachments/assets/c05c07ac-345f-4be9-9080-ac7cda89f3fd)

It prints the messages connected to its ends and received by it on the screen. It is useful for debugging and observation.


### Calculate
![Ekran Resmi 2024-10-04 17 48 17](https://github.com/user-attachments/assets/4788e25c-11db-44d4-bcf5-74c230d49840)

It allows you to easily perform all complex mathematical operations from differential equations to integrals, from trigonometry to limits with the Latex interface.

### Combine
![Ekran Resmi 2024-10-04 17 48 55](https://github.com/user-attachments/assets/a8e33feb-632c-4580-a100-720d11919524)

It combines the string expressions connected to the input terminals and transfers them to the output terminals.


### Split
![Ekran Resmi 2024-10-04 17 49 10](https://github.com/user-attachments/assets/068ec3c4-4a9d-40d5-a1b4-e7b6f6071cb2)

It separates a string expression into its parts according to a certain character and transfers it to the output ends.

For example: You can separate the expression "ORIGIN,ZERO" into two parts according to the comma "ORIGIN" "ZERO" and transfer it to the output ends.

### Delay
![Ekran Resmi 2024-10-04 17 49 23](https://github.com/user-attachments/assets/ac8d59ba-f6ba-466f-b676-b8cbb773963e)

It is used to create a delay of a certain period of time. Delay time and other settings can be made from the configuration panel.

### HTTP Request
![Ekran Resmi 2024-10-04 17 49 48](https://github.com/user-attachments/assets/a2531427-87d4-4242-8780-8a1a3f3d42b3)

It is used to send HTTP requests. It is a powerful HTTP client. You can send an HTTP request to an external source by making the necessary settings from the configuration panel and use the data in the response you receive in the output ends of the node.



