## Image Processing Tools

### Background
This is the implementation of some small tools I used in the process of game development. I hope it will be of help to everyone. I'll keep refining them, and you're welcome to join in the improvement.

### Requirement Scenarios
- **Image splitting and merging**: In game development, downloaded assets are often bundled together. In such cases, you need to split or merge images.
- **Generating Cocos atlases**: As those who have used Cocos know, packing multiple images into a single atlas can enhance efficiency.
  - **Introduction to Cocos atlases**: https://docs.cocos.com/creator/3.8/manual/zh/asset/atlas.html
  - **Recommended Cocos tools**: The recommended tools for Cocos are chargeable and not very practical for simple scenarios.
- **Image style conversion**: This involves some interesting experiments. To make further headway, AI needs to be incorporated.
  - **Changing the background of ID photos**: The algorithm still has some imperfections.
  - **Anime or pixel style**: Implemented using OpenCV, the effect isn't ideal, but it's suitable in certain situations.
- **Adding hats to avatars**: Just for fun. Implemented solely with OpenCV, the result isn't satisfactory.

### Usage
#### Image splitting and merging
https://github.com/user-attachments/assets/ab5a4716-f495-4482-b489-70c2e0eb93fd
#### Generating Cocos atlases
https://github.com/user-attachments/assets/37722f21-0f8f-4fc2-aee2-a011063f5c0e
#### Style conversion and adding hats to avatars: This is for entertainment purposes. You can explore it on your own.