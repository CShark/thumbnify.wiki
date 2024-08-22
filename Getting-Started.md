On your first launch, you will be greeted with an empty window
![Screenshot 2024-08-22 135029 Labeled](https://github.com/user-attachments/assets/ef95a07f-75e5-47fc-927d-bc359e86586c)

1. **Media Library**: This list will show you all media files contained in the recording directory (which needs to be configured) and their clips
2. **Live-Preview**: This area will show a live preview of the video
3. **Timeline**: This area contains transport controls, a timeline overview and a zoomed version of the timeline for fine nagivation
4. **Queue**: This list will show you all the queued tasks

At the bottom of the window you'll find a bar with keyboard shortcuts for most actions.

## Configure Thumbnify
To start, you'll first have to configure a directory which contains all your media files. Usually this will be the recording directory of OBS. Head over to the settings and select the path to the OBS-Recordings.

![Screenshot 2024-08-22 135804](https://github.com/user-attachments/assets/382b7720-e4b3-4bde-b4eb-ebdc9869edd2)

![image](https://github.com/user-attachments/assets/cac7a14f-add7-4b41-aa54-c214c56f9e94)

Once you're done, close the window. Now you will see all media files found and thumbnify will start to generate audio peaks for the selected file.
![image](https://github.com/user-attachments/assets/221a39eb-0be8-4d1c-a98b-0f41452e4a9d)

## Navigation
To switch media files, simply select a file from the list. To scrub the timeline, click or drag the playhead in the upper timeline. To do fine seeking, drag the playhead in the lower timeline. As you hover these areas, you'll also see all associated keyboard shortcuts for that area.

## Graphs
Postprocessing is controlled by graphs. To edit and create graphs, click the graph icon.

![image](https://github.com/user-attachments/assets/7fb04f87-c8d1-4c44-8a36-9615aa66c2bf)

![image](https://github.com/user-attachments/assets/f6aa66f3-b314-4458-84ef-d5b7c79ca10b)

For the beginning, we will create a very easy graph. Right click and add a `Mediapart`-Node under `Input`. Also add a `Save Video` and `Save Audio` from their respective categories.

![image](https://github.com/user-attachments/assets/e5a52fd6-5599-4a63-b6c3-2b910444473f)

Each Node consists of Inputs, Parameters and Outputs. Some parameters are also Inputs and can be linked (like `Path`). Some are not linkable (like `Copy Stream`). To connect an output to an input, simply drag the output to the input. You cannot connect two sockets of a different type though. Also select a path for the video and audio file. The extension will be added automatically.

![image](https://github.com/user-attachments/assets/70a26509-580f-4478-8834-3b8ab9e96485)

Now save your graph and close the editor.

Head back to the settings and select your newly created graph as the default processing graph.

## Media Clips
A graph does not act on the whole video, but on a selection. To create a media clip, navigate to your starting point in the timeline and press `I` (like In) or `↦`. To select an end point, navigate and press `O` (like Out) or `↤`.

![image](https://github.com/user-attachments/assets/1df9f4d6-46ec-454d-9b91-50f6ab9a148f)

To confirm your selection, press `Enter` or the bookmark-button. A new window will show, where you can give this clip a name and color for easier recognition. The Processing Graph is prefilled with the default graph we set earlier. When you hit apply, the clip will be created and added to the queue.

![image](https://github.com/user-attachments/assets/997f44cf-98d7-461d-b32a-53fcd1007668)

The media list will now also show the media clip

![image](https://github.com/user-attachments/assets/64e5c4e2-aad1-46f3-96ec-9b375bebfc28)

When you click on a media clip, your playhead will skip to the beginning of that clip. With a right-click, you can edit, delete or add the clip to the queue. When you hover over the clip in the detailed timeline, a green outline will be shown. To move a clip, hold right click in the detailed timeline. The green outline will show you, which clip you are moving (either beginning, end, or the whole clip).

![image](https://github.com/user-attachments/assets/4f999e4c-6ff6-4eef-aad5-7c11a6d384bf)

You can also edit the clip by clicking the clip header in the small timeline.

## Processing
To start processing, hit `Start` in the Queue-Area. A new window will open showing you the progress.

![image](https://github.com/user-attachments/assets/ba9e33c6-4b87-4fc8-99e0-b9e8b350254b)

To get a more detailed view of the processing, click the magnifier. A new window will open and show you, which nodes are currently executing, are finished or have failed. You'll also see a detailed log of each node.

![image](https://github.com/user-attachments/assets/dce3a017-0ed7-4356-8524-1a71d0be4f47)
