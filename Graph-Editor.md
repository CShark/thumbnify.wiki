![image](https://github.com/user-attachments/assets/0ee6d7fd-9559-4052-bd07-aaf4e54401a5)

1. Graph Editor
2. Parameter list
3. Commands

## Commands
![image](https://github.com/user-attachments/assets/3bd35a14-f37b-45ec-8fb3-34adebecc44a)

From top to bottom:
- Create new graph
- Open graph
- Save graph
- Run graph
- Autofit View

## Graph Editor
To add a node, right click on a free space on the canvas. To remove a node, right click the node and hit `Delete`, or use the `X` key.

![image](https://github.com/user-attachments/assets/b218d222-e850-4cd4-b2f2-615f7e3263f4)

Each node has Parameters and Results. The Results have their socket on the right side, the Parameters on the left. Not every Parameter has a socket though, because not every parameter can be bound. Two sockets of the same type (color & shape) can be connected by dragging one socket onto the other.

![image](https://github.com/user-attachments/assets/6ea1666c-01e1-47b7-b171-de92a883994a)

One Output can be linked to many Inputs, but any Input can only be linked to one single Output. To delete a link, hold `Alt` while clicking the socket.

Some Parameters can be edited directly inside the graph, others need to be bound to receive a value. A bound parameter will hide its editor. To collapse all editors, hit the arrow in the header of the node.

![image](https://github.com/user-attachments/assets/e18ebd83-0085-419d-a9f2-4564e1b8e76e)

## Parameters
Parameters are only used for clip-bound graphs. They are configured in the Parameter panel and will appear in the mediapart-node as additional outputs. They will also appear when creating a new clip and are additional parameters that can be fed into the graph.

![image](https://github.com/user-attachments/assets/acc31b19-5567-4019-bf34-2e2e49aef883)

To add a new parameter, click the `+`-button. Currently only strings, dates and thumbnails are supported as graph parameters. You can then set a default value for each parameter.

With this feature you can e.g. have a default thumbnail for a processing graph but make it easily adjustable if the need should arise.

## Run Graph
You can also do a testrun of your graph to check if it works as expected using the green play button. If you have a non-bound graph, the graph will run directly without further user input.

If you have a mediapart-node, a window will appear similar to the create clip dialog in the main window. It will prompt you for all parameters and an input video file. The only difference between the testrun and the normal run is, that the video will not be cut but instead directly fed into the video output of the node.