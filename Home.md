### Problem: I can't open the app!

Currently this app is unsigned code and macOS does not like that. Right click and select open, then open again. 

### Problem: I can;t open the video:

The application at this time doesn't display the download state, you may have to wait a bit. Also, if you are running an older macOS, it may not support HEVC 4k 240 FPS video

### Can you add different resolution support or different formats?

No. These are the only URLs Apple provides to the videos. If you'd like to change the frames-per-second or resolution, Quicktime can export to different resolutions and you can control the slow motion effect within it. Alternately, Handbrake may work at converting the videos.

### Can you add more videos or let me add my own videos to my system preferences? 

No. There are applications that do offer alternatives to Apple's screen savers and wallpapers. I've investigated letting users customize videos and in my very quick surface test, it doesn't appear that it is editable without going into the SQLlite database. A portion the DB is encrypted. 

If you're a developer, you may want to poke around yourself. I am not a macOS developer by trade, hence why this is written in the bloatware known as Electron.



