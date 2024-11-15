This tutorial explains the basic usage of Nodi through an example of creating the **attractor**.

This example demonstrates a grid of spheres whose sizes vary based on their distance from an input point.
Here is the link to the final example: [https://v2.nodi3d.com/?example=Attractor](https://v2.nodi3d.com/?example=Attractor)

https://github.com/user-attachments/assets/760fd9f7-9310-4eed-b70d-08c37a23bdda

## Add a Sphere Node

To add a node, double-click on the node canvas or press the Tab key to open the node search menu.  
You can either browse through the node categories to find the desired node or type the node name into the search bar to add it.
In the node search bar, type `Sphere` to display the `Sphere` node as a suggestion. Click on it to add it.

https://github.com/user-attachments/assets/a10762a9-bf70-481e-b41d-405b39d58822

## Check the Node Information

When you click on a node placed on the node canvas, the information of the selected node is displayed in the Node Inspector.

In the Inspector, you can configure the properties of the node and check the data output by the node.

The `Sphere` node has properties representing its center position and radius. By editing these properties in the Inspector, you can control the shape output by the Sphere node.

https://github.com/user-attachments/assets/6b3f1906-db2e-4037-9432-bc7b15627a9a

Each node has input parameters and output parameters. By connecting the output of one node to the input of another, you can create data flows and perform modeling.
This structure, composed of nodes that hold data and edges that connect the nodes, is called a **node graph**.

You can check what type of data a node's input expects and what data is available from its output by hovering your mouse over the input or output sections.

https://github.com/user-attachments/assets/9d7d8f70-6bb0-4082-9c8d-9da42f191e2e

## Create a Data Flow

Try connecting a node that outputs a numerical value to the Sphere node to parametrically change the radius of the sphere.

Add a `Number Slider` to the node canvas and connect it to the `Sphere` node.  
You can create an edge between nodes by clicking on the input/output section of a node and dragging it to the desired connection point.

https://github.com/user-attachments/assets/8fcec907-ca02-497d-be2a-408b8b243aa1

With the Number Slider's output connected to the radius input of the Sphere node, you can observe the sphere's size change as you adjust the output value in the Number Slider's Inspector.

https://github.com/user-attachments/assets/e987b137-32a8-4386-80c4-72d9807975dc

This achieves the simplest form of parametric modeling!

## Move a Sphere

By connecting the output of the `Sphere` node to a `Move` node, you can change the position of the sphere.

The `Move` node accepts geometry data to be moved and a vector representing the translation offset. This vector data can also be modified directly in the Inspector.

https://github.com/user-attachments/assets/30a78abc-a15a-4919-b743-cce6c35774cd

At this point, you may notice that two spheres are displayed.  
This happens because the geometry output from the original `Sphere` node and the geometry moved by the `Move` node are both being displayed.  

If you want to hide certain

https://github.com/user-attachments/assets/d9b27de8-a0c9-463d-b428-66d49967eacd

 geometry, you can turn off the visibility setting of the node that outputs that geometry.



