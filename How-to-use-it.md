# How to use the dungeon crawler engine

## Important notes
* The downloadable project comes with options.rpy, screens.rpy and script.rpy if you want to have your original screens options and script files after integrating the crawler into your project, make sure that these 3 files of the crawler are deleted before you integrate it into your project (as described below).     


## Integration of the dungeon crawler
1. Download the sourcecode and then unpack or copy it so that it's root lies in your game folder.
   As example if you have a game named myGame which is located in C:\games  then the root folder of the
   dungeon crawler engine should be in c:\games\myGame\game
2. If you use your original files for option.rpy, .... instead of the ones in this project make sure that the following lines are in options.rpy:

    config.screen_width = 1366

    config.screen_height = 768

    This makes sure that the dungeon crawler is displayed correctly, as it is designed for this screen resolution (even though it SHOULD work for lesser resolutions that is so far not tested).

