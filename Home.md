# File Info for the Steam Deck UI

Written by ElliotGamer3

---

## Table of Contents

-   Overview
-   Important Information
-   Movies
    -   Power On / Enter Gaming Mode Video
    -   Enter Sleep Animation
-   Images
    -   Spinner Logo
-   Sounds
    -   Bumper End

---

## Overview

<p>
    This is a wiki on the files used by SteamOS UI that can be changed to make a custom UI for the Steam Deck. 
    It does not explain how to use desktop mode UI editors, but rather the elements of SteamOS such as the
    powering on video, enter sleep animation, and others. This is a work in progress and I plan to work on it when I have time.
</p>

---

## Important Information

-   To navigate to the location of the files you will need to show hidden files in your file explorer or use the terminal.
-   Any changes to the files are done at your own risk.
    -   I do not think that Value will ban you, but if they do it is not my fault.
    -   If you lose your files, that is on you.
    -   If your deck stops working, that is on you.
    -   If you break something, that is on you.
<p>
    To ensure that your custom file fits the required size, you will need to use the terminal to resize the file. Use the following command:
    `truncate -s <size> <file>`
    Where `<size>` is the size of the file in bytes and `<file>` is the name of the file.
    The custom file needs to be named the same as the original file.
</p>

---

# Movies

## Power On / Enter Gaming Mode Video

### Notes:

> <p>
>     The video for powering on the steam deck is also used for the transition from desktop to gaming mode. The video can contain audio.
> </p>

### Information:

> <table>
>    <tr style="text-align:center;border:solidline;">
>    <th>File Name</th>
>    <th>File Size (bytes)</th>
>    <th>Dimensions</th>
>    <th>Frame Rate</th>
>    <th>Audio Allowed</th>
>    <th>File Type</th>
>    <th>File Location</th>
>    </tr>
>    <tr style="text-align:center;">
>    <td>deck_startup.webm</td>
>    <td>1840847</td>
>    <td>450 x 450</td>
>    <td>60</td>
>    <td>Yes</td>
>    <td>WEBM Video</td>
>    <td>/home/deck/.steam/steam/Steam/steamui/movie/deck_startup.webm</td>
>    </tr>
> </table>

---

## Enter Sleep Animation

### Information:

> <table>
>    <tr style="text-align:center;border:solidline;">
>    <th>File Name</th>
>    <th>File Size (bytes)</th>
>    <th>Dimensions</th>
>    <th>Frame Rate</th>
>    <th>Audio Allowed</th>
>    <th>File Type</th>
>    <th>File Location</th>
>    <th>Tested</th>
>    </tr>
>    <tr style="text-align:center;">
>    <td>deck-suspend-animation.webm</td>
>    <td>160008</td>
>    <td>450 x 450</td>
>    <td>60</td>
>    <td>Unknown</td>
>    <td>WEBM Video</td>
>    <td>/home/deck/.steam/steam/Steam/steamui/movie/deck-suspend-animation.webm</td>
>    </tr>
> </table>

---

# Images

## Spinner Logo

### Notes:

> <p>
> Runs when shutting down the deck. I am unsure if the spinner logo is used for anything else. I also do not know where the spinning animation is located.
> </p>

### Information:

> <table>
>    <tr style="text-align:center;border:solidline;">
>    <th>File Name</th>
>    <th>File Size (bytes)</th>
>    <th>Dimensions</th>
>    <th>Frame Rate</th>
>    <th>Audio Allowed</th>
>    <th>File Type</th>
>    <th>File Location</th>
>    <th>Tested</th>
>    </tr>
>    <tr style="text-align:center;">
>    <td>steam_spinner.png</td>
>    <td>1606930</td>
>    <td>210 x 210</td>
>    <td>N/a</td>
>    <td>No</td>
>    <td>PNG Image</td>
>    <td>/home/deck/.steam/steam/Steam/steamui/images/steam_spinner.png</td>
>    <td>Yes</td>
>    </tr>
> </table>

---

# Sounds

## Bumper End

### Information:

> <table>
>    <tr style="text-align:center;border:solidline;">
>    <th>File Name</th>
>    <th>File Size (bytes)</th>
>    <th>Dimensions</th>
>    <th>Frame Rate</th>
>    <th>Audio Allowed</th>
>    <th>File Type</th>
>    <th>File Location</th>
>    <th>Tested</th>
>    </tr>
>    <tr style="text-align:center;">
>    <td>bumper_end.wav</td>
>    <td>189776</td>
>    <td>N/a</td>
>    <td>N/a</td>
>    <td>Yes</td>
>    <td>WAV Audio</td>
>    <td>/home/deck/.steam/steam/Steam/steamui/sounds/bumper_end.wav</td>
>    <td>No</td>
>    </tr>
> </table>

---

