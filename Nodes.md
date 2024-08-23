# Input Nodes
## Mediapart
![image](https://github.com/user-attachments/assets/d945f3a0-2cf7-4f7b-8bf3-cfc0bfc933af)

This node will link you to your input clip. A graph can have at most one node of this type. If a graph contains this node, it is marked as clip-bound. If it does not have this node, it is marked as static.

**Outputs**:
- **Video**: The cut video clip from the main video file
- **Audio**: The raw audio of the video clip
- **Name**: The name of the clip as given in the create clip dialog and shown in the main UI
- **_Additional Parameters_**: This node may contain additional Parameters as defined in the parameter list of the graph

**Parameters**:
- **Copy Stream**: When checked, ffmpeg will not convert the input media to mp4 but directly copy the stream. This is significantly faster, but may lead to errors in other nodes that expect a specific format. Test your graph if you really need to uncheck this.

## Path
![image](https://github.com/user-attachments/assets/972c8b9d-f2ff-4eb3-b091-4a8ae888fe64)

This node allows you to select a path and use it in multiple places throughout the graph

## Temporary Path
![image](https://github.com/user-attachments/assets/38d55bd8-1f92-44ee-af98-b5639b422dec)

This node returns the temporary path for the current graph execution. All data in this path will be deleted once the graph completes. Usefull for temporary storage for an upload without a local backup copy.

## String
![image](https://github.com/user-attachments/assets/3a021763-ddd7-4158-bcb5-4649db638b56)

This node gives you a string that you can set and reuse throughout the graph. The text box allows only a single line of text. To enter multiple lines, click the button beside the textbox.

## Date
Forgot that one...

## Thumbnail
![image](https://github.com/user-attachments/assets/57538d56-1cfa-49ec-8a59-3c855e5d58b0)

Lets you reuse a thumbnail in your graph. The white area will show you a preview of the thumbnail. The buttons from left to right are
- Open
- Revert
- Edit

When you edit a thumbnail, it will be unlinked from its source, so that when you edit the source, your edited copy is not affected. To restore the link and get all changes to the original, hit the revert button.

# Video
## Save Video
![image](https://github.com/user-attachments/assets/198a20ff-3edc-488a-8fae-b8f08596fdfb)

This node will save the Video file as mp4. The path needs to contain a filename, which can be set using the `Operations > Combine Path`-Node. The input path does not need to contain a file extension, the output path will contain the full path to the file including the correct extension.

## Upload Video
![image](https://github.com/user-attachments/assets/effe3757-ae14-4945-99e6-abc42ee1f826)

This node will upload a video to youtube. See `Youtube` for more information.

# Audio
## Load Audio
![image](https://github.com/user-attachments/assets/1e05c368-3f8c-4be4-96a1-b37cbc4a49ef)

Loads an audio file from disk

## Save Audio
![image](https://github.com/user-attachments/assets/57b12cd1-cac8-4d50-95f6-6a1cfb12dbac)

Will save the audio as mp3. The path needs to contain a filename, which can be set using the `Operations > Combine Path`-Node. The input path does not need to contain a file extension, the output path will contain the full path to the file including the correct extension.

## Merge Audio
![image](https://github.com/user-attachments/assets/fd2c4457-d3d9-40dd-91f6-75c14de6ff60)

This node will merge two audio files, i.e. glue them together. The two Audio files need to have the same bitrate and bitdepth.

## Resample Audio
![image](https://github.com/user-attachments/assets/d592ba94-533b-4086-9f88-ca97bda825d1)

Resample an audio stream to the desired bitrate and bitdepth.

## Normalize Audio
![image](https://github.com/user-attachments/assets/ea251d29-ea31-4bb0-b5fc-3134b609c81f)

Normalize an audio stream to the desired loudness measured in the LUFS-measurement. Youtube and Spotify will normalize your videos to around -14 LUFS, Apple Podcast to around -16 LUFS.

## Compressor
![image](https://github.com/user-attachments/assets/4a13a714-82c3-4f6b-bb52-396b6c2a11eb)

Compressor for Audio. The graph in the middle is a preview of the compression curve. _Note: I'm not sure if it works as it should at the moment_

## Set Metadata
![image](https://github.com/user-attachments/assets/bd6a1739-3fea-475c-842c-5d639450c81a)

This will set the metadata for this audio. The metadata will be written by the `Save Audio`-Node. This node should be placed right before the `Save Audio`-Node, as other audio nodes remove this data.

# Youtube
## Enable Youtube support
To enable the youtube-nodes, you'll need a `client_secret.json`. To get this file,
1. Create a google account
2. Head to the [google cloud console](https://console.cloud.google.com/)
3. Create a new project, if you don't already have one. Setting up payment is not necessary, as the api we're using is free.
4. Under `Api & Services`, click `Activate Api or Service` and look for the `Youtube Data API v3`
5. Once enabled, head back to `Api & Services` > `Credentials`
6. Create a new OAuth-Client-ID for Desktop-Apps
7. Right beside the client key, there should be an option to download a json file
8. Rename the downloaded json to `client_secret.json` and place it in the same directory as your main executable

Notes:
- By default, the OAuth Consent Screen App has the status `testing`. In this state, refresh tokens are only valid for 7 days, compared to indefinitely for the `production` status
- When authorizing for an app while in testing, there will be a big warning that this app is not trusted.
- You _can_ manage multiple youtube channels, but it is advised to put the OAuth-Screen into the `production`-status, because when reauthenticating there will be no indicator for which account this reauthentication is meant to happen.

## Upload Video
![image](https://github.com/user-attachments/assets/7f21f876-6369-4b04-96dc-4f1f628005bb)

This node allows you to upload a video to youtube. It will return the video you just uploaded, e.g. to add it to a playlist.

**Parameters**:
- **Account**: The account you want to upload your video to
- **Status**: The publication status of the video
- **Category**: The category of your video
- **Video**: The video file itself
- **Title**: The title for your video
- **Description**: The description for your video
- **Thumbnail**: The thumbnail for your video. The Thumbnail will be rendered and all variables will be replaced. See the Thumbnail Editor or the `Operations > Replace Variables`-Node for more Info.

## Add to Playlist
![image](https://github.com/user-attachments/assets/0d4b423d-6cd4-469c-85c1-40e173c5b52b)

This node adds one or multiple videos to a playlist

## Remove from Playlist
![image](https://github.com/user-attachments/assets/c14f3769-a98a-46a1-826e-a7918f3b9210)

This node removes one or multiple videos from a playlist

## Privacy Status
![image](https://github.com/user-attachments/assets/6dcb5bb7-4703-4082-b29e-cd682a9ebf8c)

Changes the privacy status of one or multiple videos

## Get All Videos
![image](https://github.com/user-attachments/assets/0186a4e0-b40c-4bee-bf67-7ca052390dc3)

Get all videos from a channel. Usefull for static graphs, can be filtered by other nodes by date, playlist or status.

# Files
## WebDav Upload
![image](https://github.com/user-attachments/assets/474fbb1b-3276-44d4-9b9c-5a8bd5a59ec0)

Uploads a file using the webdav-protocol. Path segments that do not exist will be created.

# Convert
## Convert Date
![image](https://github.com/user-attachments/assets/c620a4de-ba7a-4c23-8d40-df1776133892)

Converts a date to a string using the specified format, e.g. to build a path from it.

# Operations
## Combine Path
![image](https://github.com/user-attachments/assets/2517256e-4d04-4f16-83ec-559144b6e3b6)

Append a string to a path. The string will be a sub-path to the alread existing path.

## Render Thumbnail
![image](https://github.com/user-attachments/assets/0dd6f708-1f14-4086-a404-62963dd32ca1)

Renders a thumbnail into a file and replaces all variables.

## Replace Variable
![image](https://github.com/user-attachments/assets/4ea8128b-6545-48d4-943c-8e3560416fb0)

Replaces all Variables in a string. Variables are denoted by `{..}`. The Names inside the brackets must match one of the Parameters of the graph or `Name` for the name of the clip. To add custom formatting to supported parameter types, add your format string after a pipe (e.g. `{date|yyyy-MM-dd}`). Currently only the date type supports custom formatting.

## Combine Text
![image](https://github.com/user-attachments/assets/dcabe23b-7f40-431b-bf22-2c8edb708d30)

This node will join two strings together

## Add to Date
![image](https://github.com/user-attachments/assets/906c2aa7-1131-4837-bd62-d5c92671fd7b)

Adds the specified interval to a date (`Heute` means `today`, translation is missing). The value denotes how many intervalls are added or subtracted from the date.

## Find relative date
![image](https://github.com/user-attachments/assets/4ad4cb71-bf05-4433-ac34-66fa2064180a)

Finds the nearest date relative to the given date.

## Filter by Playlist
![image](https://github.com/user-attachments/assets/e45e9589-7cbd-49c5-be8d-36c672a49557)

This node will filter a list of Videos by whether or not they are part of a specific playlist

## Filter by Date
![image](https://github.com/user-attachments/assets/cbd00100-336f-4170-b32f-53edddf9ee80)

Filter a list of videos by their publication date

## Filter by Status
![image](https://github.com/user-attachments/assets/f373d20a-7243-4b78-9a5c-6dfd6c4a1bcd)

Filter a list of videos by their publication status

## Print Videolist
![image](https://github.com/user-attachments/assets/2b3a60e7-3c6f-41cc-842c-f7ee2201c284)

This node will print all videos that are currently part of the list as a Debug-Level message into the log for debugging and verification purposes