Each node has inputs and outputs and configuration parameters. The terminology is the same for all nodes, but each node may have its own inputs and outputs. In this section, all the features of a node will be discussed via HTTP Request node. The aim is to learn everything about node configuration and how it works.

![Ekran Resmi 2024-10-03 12 57 58](https://github.com/user-attachments/assets/d3b92a81-34b6-4ab8-b8c1-520d4ad4b6c4)

All nodes have inputs and outputs, which are divided into value and event. **Value inputs** are the inputs that represent the values a node needs to operate. A node will not execute until all of its value inputs are filled. **For example, if a node has 5 value inputs, it requires that all 5 connected outputs have produced a value. When it is the node's turn to execute, it checks whether all value inputs are filled; if they are, it runs, otherwise, it waits.** Once a node runs and produces a value, it automatically clears the input values, ensuring that each node works with the most current values. (You can enable or disable this feature from the configuration panel in the "Frozen Handles" section.)

In some situations, you may want a node to be triggered by certain events. For example, you might want a node to trigger another when it starts running, or trigger a different node if it encounters an error. For such scenarios, **trigger inputs** are used instead of value inputs. This feature is designed for tasks that need to run asynchronously. You do not always need to wait for a node to complete and produce a value; instead, you may need to trigger another node at a specific point in time during its execution. You can use event connections in these situations.

**Note: Value outputs can be connected to value inputs, and event outputs can be connected to trigger inputs.**

All input and output types will be discussed in detail below:

## Trigger Inputs

If we want a node to be triggered by the event output of another node, we must make a connection to this handle.

![Ekran Resmi 2024-10-04 14 21 04](https://github.com/user-attachments/assets/7f64357c-f7fc-485b-ab90-63f3eb6ce55e)

For example, as shown in the image above, we started a 5-second Delay using a trigger button, and we want the HTTP Request node to be triggered and run as soon as this delay begins. In this case, as seen in the image, we should connect the start event output of the Delay node to the trigger input of the HTTP Request node. As soon as the Delay starts, the HTTP Request node will be triggered and will check if the value inputs are also filled. If they are, the HTTP Request node will start working as configured.

**Note: The number of trigger inputs can be increased as desired via the Node Configuration Panel. Because we may need more than one trigger input.**

**Summary: Trigger inputs are used to trigger a node at any point during the execution of the connected node.**


