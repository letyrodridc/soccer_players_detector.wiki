Soccer Players Detector

# Introduction

This project combines several digital image processing algorithms in order to detect players in soccer broadcasting videos in real-time.

The real-time requirement makes that there is just a small time available between two frames to make the detection. This is one of the challenges of the project.

To deal with it, it uses assembly language to process each frame in a faster way.

So, digital image processing algorithms where implemented in Assembler Intel x64 using SIMD arquitecture and they were tested in a computer with an Intel Core i3.

## Limited time-frame to processing each image

The main process is implemented using C++ with the OpenCV Library. First, the video is loaded and it determines the size of each frames and the FPS (frames per second). Then, the processing begin image by image. Each one is send to the filters implementations in assembly and the result is returned to C++ where the visualization is made. There is just 1/FPS seconds per frame to achieve this objective. In case that less time is needed, the program wait idle to complete the time. This makes the video be shown at real speed.

## Filtering images

In a soccer game broadcasting, there is several frames where players aren't show: fan's shots, animations, broadcasters, players close-ups, etc. The process must filter those images. It would be interested just in field shots.

- Image for detection example
[[https://github.com/letyrodridc/soccer_players_detector/blob/master/imgs/tomadeteccion.png|alt=field]]

- Examples of images where no detection is perform
[[https://github.com/letyrodridc/soccer_players_detector/blob/master/imgs/animacion.png|alt=animation]]
[[https://github.com/letyrodridc/soccer_players_detector/blob/master/imgs/jugadorcerca.png|alt=closeup]]
[[https://github.com/letyrodridc/soccer_players_detector/blob/master/imgs/tribuna.png|alt=fans]]

## Image Processing

So, each frame is process in assembler by several filter just with the objective to find the soccer players in scene.

This is a diagram of the filters run:

[[https://github.com/letyrodridc/soccer_players_detector/blob/master/imgs/process.png|alt=fans]]

## All processing achieved in time

The main goal is to detect players in just a frame of time. For a 25 FPS video, the players detection should take less than 40 ms. 

For example, this is the graph of time taken for each frame in the sample video: 

[[https://github.com/letyrodridc/soccer_players_detector/blob/master/imgs/times.png|alt=time]]
 
## Results

- Nice detection:

[[https://github.com/letyrodridc/soccer_players_detector/blob/master/imgs/aceptable.png|alt=ok]]

- Players on the edges aren't detected (needs improvement)

[[https://github.com/letyrodridc/soccer_players_detector/blob/master/imgs/jugadoresenbordes.png|alt=soso]]

- Noisy animations

[[https://github.com/letyrodridc/soccer_players_detector/blob/master/imgs/molestaanimacion.png|alt=soso]]

- Noisy little papers in field

[[https://github.com/letyrodridc/soccer_players_detector/blob/master/imgs/molestospapelitos.png|alt=soso]]

For more detail information about each filter implementation refers to (in Spanish):

[[https://github.com/letyrodridc/soccer_players_detector/blob/master/ORGA2-TP_FINAL_LRODRIGUEZ-INFORME-v2.pdf]]




