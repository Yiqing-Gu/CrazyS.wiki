### 1. Save as a video

In gazebo, there is a recording icon in the following picture.

[logging tutorial.png](https://github.com/Yiqing-Gu/CrazyS/blob/master/image/logging%20tutorial.png))

After clicking the button, three available formats will appear: MP4, OGV and V4L.

Choose a desired file format and recording will start automatically. You will see an icon is twinkling as a proof.

The recording camera is as same as the one in the simulation. In other words, everything will be recorded including changing the angle of view in simulation.

You can click the twinkling icon to stop recording. After stopping, a window will pop out to let you choose a saving path.

Go to the corresponding file path and open your recording.

***

### 2. Save as a logging

If you want to save as a logging and replay it in Gazebo,

Click logging icon in the following picture.

[video tutorial.png](https://github.com/Yiqing-Gu/CrazyS/blob/master/image/video%20tutorial.png)

Choose a saving path first. And then click the red dot in the window to start recording.

Click the red dot again to stop and save logging.

To play back your simulation, go to the folder which contains log file according to the saving path you chose. The default file name is "state.log".

Open a terminal. Use command `gazebo -u -p state.log` to launch replay.