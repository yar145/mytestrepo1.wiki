
[Scrcpy – Display and Control Your Android Device via Linux Desktop](https://www.tecmint.com/scrcpy-connect-android-linux/#:~:text=Scrcpy%20(pronounced%20%E2%80%9Cscreen%20copy%E2%80%9C,(over%20TCP%2FIP).)

[How to Show Any Phone Screen on a Windows Computer](https://www.lifewire.com/show-phone-screen-on-windows-4164406)

[scrcpy](https://github.com/Genymobile/scrcpy)

Usage examples
There are a lot of options, documented in separate pages. Here are just some common examples.

Capture the screen in H.265 (better quality), limit the size to 1920, limit the frame rate to 60fps, disable audio, and control the device by simulating a physical keyboard:

scrcpy --video-codec=h265 --max-size=1920 --max-fps=60 --no-audio --keyboard=uhid
scrcpy --video-codec=h265 -m1920 --max-fps=60 --no-audio -K  # short version
Record the device camera in H.265 at 1920x1080 (and microphone) to an MP4 file:

scrcpy --video-source=camera --video-codec=h265 --camera-size=1920x1080 --record=file.mp4
Capture the device front camera and expose it as a webcam on the computer (on Linux):

scrcpy --video-source=camera --camera-size=1920x1080 --camera-facing=front --v4l2-sink=/dev/video2 --no-playback
Control the device without mirroring by simulating a physical keyboard and mouse (USB debugging not required):

scrcpy --otg


[vysor](https://www.vysor.io/)

[How to Mirror Your Android Screen to PC or Mac Without Root](https://www.makeuseof.com/tag/mirror-android-screen-pc-mac-without-root/)

