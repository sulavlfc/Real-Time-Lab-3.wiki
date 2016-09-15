Welcome to the Real-Time-Lab-3 wiki!


This lab is divided into 2 parts : 

1.) In the first part , we've used Microsoft Cognitive Services for emotion analysis of face captured through webcam. When program is executed a window appears with two buttons "Open Camera" and "Find Emotions". When "Open Camera" button is clicked, it opens Windows Camera App where we take picture and crop the face area with size 200 x 200 pixels.![Main Window](https://s16.postimg.org/4m3tr8vth/Capture1.jpg)
![Camera Window](https://s16.postimg.org/ld5rcqadx/Capture2.jpg)


Now when apply button is clicked, the cropped picture is displayed in the main window and the same image is sent to Microsoft Cognitive Services for emotion analysis. The result obtained after emotion analysis are different types of emotions and their probability value. 

![](https://s22.postimg.org/s2ou502yp/Capture3.jpg)

2.) In the 2nd part, we have reconstructed a vidoe using the Key Frame technique. For this we,downloaded soccer videos  from youtube and then edited and split the videos using ffmpeg. The keyframe of the video was then detected with the help of MainFrameDetection. Once the keyframe has been detected, we the reconstructed  new video using the key frames. 

![](https://s14.postimg.org/45klegh7l/14302723_1307482215929523_420662669_n.jpg)