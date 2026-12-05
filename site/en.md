---
tagline: Turns your current in-game location into a 360° panorama that you can view in the browser.
summary: Echorama is a free, unofficial Dalamud plugin for Final Fantasy XIV. It photographs your surroundings all around and stitches the images into a 360° panorama automatically.
---

## features

- **Panorama at the push of a button:** Echorama turns the camera all the way around, row by row, and takes the screenshots it needs automatically.
- **Without the user interface:** While capturing, Echorama hides the game UI and restores it afterwards.
- **Automatic stitching:** The screenshots are stitched into a 360° panorama with a 2:1 aspect ratio and saved as WebP.
- **Descriptive file names:** Every panorama carries area, weather, position and Eorzea time in its name.
- **Queue:** Several panoramas are processed in parallel in the background while you already capture the next one.
- **Configurable:** Panorama size, working folder and keeping the intermediate images are configurable, and your character can be in the shot if you like.

## details

Echorama is a free, unofficial third-party plugin for the Dalamud plugin framework and is not affiliated with Square Enix. It takes over the tedious work of shooting from many angles and stitching the images by hand.

For stitching, Echorama uses the free panorama tools of Hugin. By default a panorama is 16380 x 8190 pixels; smaller sizes can be configured.

Finished panoramas land in the `finished_panorama` folder of your working folder and can be viewed in any 360° viewer, including the panorama viewer on this site.

## install

1. Add this custom repository to Dalamud's experimental plugin sources:

```
https://raw.githubusercontent.com/RenNagasaki/MyDalamudPlugins/master/pluginmaster.json
```

2. Search for Echorama in the Dalamud plugin installer and install it.
3. Open the window with `/er` and choose a working folder for the panoramas.
4. Go to the place you want to capture and click Create Panorama.

## requirements

- Final Fantasy XIV with XIVLauncher and Dalamud
- On Linux: an installation of Hugin
- Free disk space for the screenshots and intermediate images
