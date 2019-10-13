## Video Player -- Video File Synchronization

The video player can be shown by checking `Window -> Video Player` in the menu. It's purpose is to synchronize video files with the current position in signal viewer.

### How to Link Video Files to a Signal Recording

The input files are resolved from a specific description of events (the last column in Event Manager). The description must start with "video". The required format is:
```
video OFFSET FILE_URL
```
A concrete examples:
```
video 2.5 file:///tmp/video1.mp4
video 2.0 file:///C:/Users/machta/Documents/ZSBS/samples/video1.wmv
```
This means that when the current position in the signal browser overlaps with this event, the video player will open a file on path `/tmp/video1.mp4`. The file URL can be anything that [QUrl](http://doc.qt.io/qt-5/qurl.html#QUrl-2) accepts. The number at the second position is the offset of the start of the video in seconds. The length of the event determines how many seconds of the video file will be used. This can be used to display only a small part of the video. There are no other requirements on the details of the events, but it is useful to use all-channel events so that you can see when the video sample starts and ends.

In case the video events are overlapping, the video with the lower ID is selected.

### Video Format Support

#### Linux

On Linux, you need to have Gstreamer installed. If you have a video player in your distro, you probably already have it. If not, install the appropriate package. See [Qt's Multimedia Dependencies](https://doc.qt.io/qt-5/linux-requirements.html#multimedia-dependencies) for details.

#### Windows

On Windows, the `.wmv` format should work out of the box. Fox other formats (e.g. for `.mp4`) you will probably need to install third-party video codecs. Try this: [K-Lite Codec Pack](https://www.codecguide.com/download_kl.htm). I tested the *basic* version on Windows 10 with an MP4 file.

### User Controls

There are two modes the video player can be in:

* paused and
* playback

You can switch between them by pressing the play/pause button, or by pressing `Space` when you have focus on the signal viewer (to change focus click into the middle of the main window where the signal is rendered). Playback mode will automatically advance the current position until it reaches the end of the event when it stops.

You can expand the video player as you wish (possibly putting it on the second monitor) by undocking the window. You can do that by dragging the title of the window "Video Player".