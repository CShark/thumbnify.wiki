# Layout

![image](https://github.com/user-attachments/assets/0690842b-fe7b-4287-a436-be8e8e748e65)
1. **Media Library**: A list of all media files in the recording directory and their clips
2. **Video-Preview**
3. **Timeline**
4. **Processing Queue**
5. **General Actions**
6. **Shortcuts**

## Media Library
![image](https://github.com/user-attachments/assets/bc46a94b-0e2e-4e72-a525-9af28cb8716a)

Each video file is one entry in the media list. Each file can have multiple clips which will be processed individually. Each clip that has already had a successfull process run is marked with a green checkmark. Each clip that did not yet run through processing does not have a check mark.

Right clicking on the media file allows you to delete said media. **This will delete the file from the disk**.

Right clicking on a media clip allows you to edit said clip, delete it or add it to the queue if it is not already in the queue.

## Video Preview
The Preview will show the current video frame (duh.) When moving a whole clip, it will show the start and endframe side by side

![image](https://github.com/user-attachments/assets/de67ef8d-bdb8-4f6a-b64b-7e4aeda0b18b)

## Timeline-Area
### Transport controls
![image](https://github.com/user-attachments/assets/e7ce83b4-fc4a-462c-9d54-cef6df8077ef)

From left to right:
- Set In-Point of selection (`I`)
- Create clip from selection (`Enter`)
- Clear selection (`Alt+I`, `Alt+O`)
- Set Out-Point of selection (`O`)
- Play / Pause (`Space`)
- Stop

![image](https://github.com/user-attachments/assets/831fd239-d2bb-494e-bcee-5c6db5fa19f6)

- Zoom out on the second timeline
- Reset Zoom of the second timeline
- Zoom in on the second timeline

![image](https://github.com/user-attachments/assets/1fa908be-dc60-4a61-b204-9b4111854eca)

- Mute Audio (`M`)
- Set Audio Volume (0% - 300%)

### Upper Timeline
This timeline gives you an overview. It contains the whole playback time and allows for fast seeking. Each media clip has a solid colored head on this timeline. Clicking this head will reveal the same actions as right clicking the clip in the media list.

![image](https://github.com/user-attachments/assets/96d8a6ab-5972-418e-b2df-88d85ffb616b)


### Lower timeline
This is a more detailed timeline. You can scrub through the media using your left mouse button. You can move media clips using your right mouse button, if it is highlighted green.

### Shortcuts
- `↑`/`↓`: Navigate to previous/next point (start/end of media or clip, whichever is closer)
- `Ctrl`+`Shift`+`↑`/`↓`: Navigate to previous/next media file
- `←`/`→`: Move playhead backward/forward
    - Arrows only: 5s
    - +`Shift`: 0.5s
    - +`Ctrl`+`Shift`: 60s
    - +`Alt`(+`Shift`): Move green highlighted media clip
- `,`/`.`: Previous/Next Frame
- `I`/`O`: Set In/Out point of selection
    - +`Alt`: Clear In/Out point
- `Space`: Play/Pause
- `M`: Mute
- `Enter`: Create media clipfrom selection

## Processing Queue
![image](https://github.com/user-attachments/assets/8df73774-aa4a-4a0c-9447-1cc604997446)

This list contains all media clips that are shedulled to be processed. Newly created clips will be added to the list automatically. Old clips from previous sessions will not be added automatically, regardless of whether they already ran or not.

The list will contain both clip-bound graphs and static graphs. Clip-bound graphs use a media clip as a base and execute actions on that (like cutting, upload,...) and static graphs don't (like for housekeeping, clearing playlists,...)

You can add a new static graph using the `Add Graph` button. To run all shedulled graphs, press `Start`.

## General Actions
![image](https://github.com/user-attachments/assets/12edc025-6ac0-4e09-be65-2bf18b57508d)

From left to right:
- Open settings
- Open thumbnail editor
- Open graph editor
- Open log viewer
- Housekeeping

### Housekeeping
This command will gather all media files that have at least one clip and where all clips have run sucessfully (are marked with a green checkmark). It then will prompt the user if those files should be deleted from the disk.
