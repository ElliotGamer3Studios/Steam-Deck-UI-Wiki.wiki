# Table of Contents

-   [Overview](./wiki#Overview)
-   [Important Information](./wiki#Important-Information)
-   [FAQ](./wiki#FAQ)
-   [Movies](./wiki#Movies)
    -   [Power On / Enter Gaming Mode Video](./wiki#Power-On--Enter-Gaming-Mode-Video)
    -   [Suspend Animation (Enter Sleep Mode)](./wiki#Suspend-Animation-enter-sleep-mode)
    -   [Suspend Animation From Throbber (Enter Sleep Mode)](./wiki#suspend-animation-from-throbber-enter-sleep-mode)
-   [Images](./wiki#Images)
    -   [Spinner Logo](./wiki#Spinner-Logo)

---

# Overview

This is a wiki on the files used by SteamOS UI that can be changed to make a custom UI for the Steam Deck. 
It does not explain how to use desktop mode UI editors, but rather the elements of SteamOS such as the
powering on video, enter sleep animation, and others. I am not providing information on anything other than client-side visuals and/or sounds. This is a work in progress and I plan to work on it when I have time.
    
The Information located on this [Home Page](./wiki) has:
-    Some information on how to change the UI
-    Information on the most common files I've have seen questions about changing (Power On Animation)
-    Information on some commonly present UI elements (Steam logo with the spinner)
-    Temporarily all information on the Movies Folder
-    FAQ

The other pages (linked below) contain information on the other files. These are auto-generated using a program I wrote. These pages may contain incomplete information until I am able to manually review and verify each. If there is information on a file that conflicts with information on the Home Page, use the Home page.

-   [Images Folder](./wiki/Images-Folder#Table-of-Contents)
    -   [Images / Controller Folder](./wiki/Images-Controller-Folder#Table-of-Contents)
-   [Sounds Folder](./wiki/Sounds-Folder#Table-of-Contents)

---

# Important Information

-   To navigate to the location of the files you will need to show hidden files in your file explorer or use the terminal.
-   Any changes to the files are done at your own risk.
    -   I do not think that Value will ban you, but if they do it is not my fault.
    -   If you lose your files, that is on you.
    -   If your deck stops working, that is on you.
    -   If you break something, that is on you.

Any custom file must be the exact size as the original or it will be overwritten, you will need to use the terminal to resize the file.
Use the command `truncate -s <size> <file>` to do this.
`<size>` is the size of the file in bytes and `<file>` is the name of the file.
The custom file needs to be named the same as the original file.

When converting to a `*.WEBM` file, convert from a `*.MP4` file to a `*.WEBM` file. If you convert directly from a format such as `*.GIF` to `*.WEBM` it will cause it to not playback correctly. To fix this, convert from `*.GIF` to `*.MP4` to `*.WEBM`.

---

# FAQ

Doesn't Steam OS now not require this to override the UI?
> For some elements of the UI such as the boot, suspend, and suspend from throbber movies/animations, yes. Information can be found in the Steam OS Update Blog. If you are looking to replace the boot animation or the suspend animation, the updated official method is better due to less restrictions on size and length of the clip. However, for other element of the UI, such as the spinner, the new method is not supported yet. Therefore, this wiki will continue to provide information based on the old method for all elements due to the amount of work that would be required to update the wiki every time a new UI element becomes supported

Does changing something like the Power On Video require unlocking your memory?
> I don't believe this is required. Just make sure the size and name are the same as the original.

Why does X just get erased and replaced after a power cycle or when switching to gaming mode?
> Some likely causes are:
> -    The file is not exactly the same size, name, and/or type as the original it is replacing
>  -    The file is not the UI element you think it is. (This should be less common of an issue as I improve this guide)
>  -    The file is not strictly client-side (If there is even a chance it is this, I suggest to stop messing with it.)
>  -    For videos, you could have had a bad conversion to the .WEBM format.

Do Steam OS updates reset the changes?
> At the moment, it appears that Steam OS updates do not reset changes. However, this could change and is dependent on the type of update (i.e. UI updates). I suggest backing up any of the originals you plan to change, and keeping a copy of your custom visuals/sounds.

# Movies

## Power On / Enter Gaming Mode Video

### Notes

> The video for powering on the steam deck is also used for the transition from desktop to gaming mode. The video can contain audio.

### Information

 <table>
    <tr style="text-align:center;border:solidline;">
    <th>File Name</th>
    <th>File Size (bytes)</th>
    <th>Dimensions</th>
    <th>Frame Rate</th>
    <th>Audio Allowed</th>
    <th>File Type</th>
    <th>File Location</th>
    <th>Tested</th>
    </tr>
    <tr style="text-align:center;">
    <td>deck_startup.webm</td>
    <td>1840847</td>
    <td>450 x 450</td>
    <td>60</td>
    <td>Yes</td>
    <td>WEBM Video</td>
    <td>/home/deck/.steam/steam/Steam/steamui/movie/deck_startup.webm</td>
    <td>Yes</td>
    </tr>
 </table>

---

## Suspend Animation (Enter Sleep Mode)

### Notes

> This animation is used when entering sleep mode.[Suspend Animation From Throbber (Enter Sleep Mode)](./wiki#suspend-animation-from-throbber-enter-sleep-mode) is used with the deck performs an upload to the cloud save.
> It appears that upon waking from sleep the latter half of the animation is played, but I have not tested this theory.
> I have not test a clip with audio yet

### Information

 <table>
    <tr style="text-align:center;border:solidline;">
    <th>File Name</th>
    <th>File Size (bytes)</th>
    <th>Dimensions</th>
    <th>Frame Rate</th>
    <th>Audio Allowed</th>
    <th>File Type</th>
    <th>File Location</th>
    <th>Tested</th>
    </tr>
    <tr style="text-align:center;">
    <td>deck-suspend-animation.webm</td>
    <td>160008</td>
    <td>450 x 450</td>
    <td>60</td>
    <td>Unknown</td>
    <td>WEBM Video</td>
    <td>/home/deck/.steam/steam/Steam/steamui/movie/deck-suspend-animation.webm</td>
    <td>Yes</td>
    </tr>
 </table>

---

## Suspend Animation From Throbber (Enter Sleep Mode)

### Notes

> This is the suspend animation when it is performing an update to the cloud save.

### Information

 <table>
    <tr style="text-align:center;border:solidline;">
    <th>File Name</th>
    <th>File Size (bytes)</th>
    <th>Dimensions</th>
    <th>Frame Rate</th>
    <th>Audio Allowed</th>
    <th>File Type</th>
    <th>File Location</th>
    <th>Tested</th>
    </tr>
    <tr style="text-align:center;">
    <td>deck-suspend-animation-from-throbber.webm</td>
    <td>323401</td>
    <td>450 x 450</td>
    <td>60</td>
    <td>Unknown</td>
    <td>WEBM Video</td>
    <td>/home/deck/.steam/steam/Steam/steamui/movie/deck-suspend-animation-from-throbber.webm</td>
    <td>Yes</td>
    </tr>
 </table>

---

# Images

## Spinner Logo

### Notes

> Runs when shutting down the deck. I am unsure if the spinner logo is used for anything else. I also do not know where the spinning animation is located.

### Information

 <table>
    <tr style="text-align:center;border:solidline;">
    <th>File Name</th>
    <th>File Size (bytes)</th>
    <th>Dimensions</th>
    <th>Frame Rate</th>
    <th>Audio Allowed</th>
    <th>File Type</th>
    <th>File Location</th>
    <th>Tested</th>
    </tr>
    <tr style="text-align:center;">
    <td>steam_spinner.png</td>
    <td>1606930</td>
    <td>210 x 210</td>
    <td>N/a</td>
    <td>No</td>
    <td>PNG Image</td>
    <td>/home/deck/.steam/steam/Steam/steamui/images/steam_spinner.png</td>
    <td>Yes</td>
    </tr>
 </table>

---