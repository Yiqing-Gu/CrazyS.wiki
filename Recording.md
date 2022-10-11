### 1. Save as a video

In gazebo, there is a recording icon in the following picture.

![](https://z3.ax1x.com/2021/11/07/Il6pqJ.png)

After clicking the button, there will be three available formats: MP4, OGV and V4L.

Choose a file type you want. After clicking the button, recording will start automatically and you will see the icon is twinkling.

The camera of recording is as same as the camera in the simulation. In other words, everything will be recorded including changing the angle of view in simulation.

You can click twinkling icon to stop recording. After stopping, a window will pop out to let you choose saving path and recording will be saved.

Go to corresponding file path and double click to open your recording.

***

### 2. Save as a logging

If you want to save as a logging and play it in Gazebo again in the future,

Click logging icon in the following picture.

![](https://z3.ax1x.com/2021/11/07/IlIacR.png)

Choose a saving path first. After choosing saving path, click the red dot in the window to start recording.

Click the red dot again to stop and save logging.

To play back your simulation, go to the folder which contains log file according to the saving path you chose. The default name is "state.log".

Open a terminal. Use command `gazebo -u -p state.log` and your simulation will be recurred.