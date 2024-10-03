I've used exact same project for both tests. It has 9 View Layers, with a lot of passes each of them. It has Simplify enabled to limit all textures to 1K, limit subdivisions to 3, and child particles to 0.5. Tested on a RX570 4GB and a RTX3060 12GB, so I've increased for the RTX textures to 2K, subdivisions to 6, and child particles to 1. 

I have tested in RX570 4GB with Blender render different resolutions until get GPU error, and it was between 850 × 474 and 875 × 487. That is key to see what SRT can do...

# Test 1: 

### MacOS Sonoma, Asus ATI RX570 4GB, AMD Ryzen 5 5600x, 48GB RAM

## Blender render:

![Test_01](https://github.com/user-attachments/assets/23cd28ae-affb-4753-8a9b-396b652c6236)

- At 850 × 474: render finished after 8min.
- At 875 × 487: "Out of GPU memory" error after 2min.

## SRT4 render:

### 4 splits (2 × 2): 

![SRT Render - 1280 x 720](https://github.com/user-attachments/assets/2f4d9ac0-4fe9-4c87-a3b1-424f05596edf)

- At 1280 × 720: render finished after 18min.

![SRT Render - 1920 x 1080 - 4splits](https://github.com/user-attachments/assets/28bf3a36-60d6-4b7c-b13b-7b3fc1db2165)

- At 1920 × 1080: render finished after 29min 20sec.

### 6 splits (3 × 2): 

![SRT Render - 2560 x 1440 - 6splits](https://github.com/user-attachments/assets/e51c6627-59de-4426-9b13-fe5371807638)

- At 2560 × 1440: render finished after 48min.

### 12 splits (4 × 3): 

![SRT Render - 1920 x 1080 - 12splits](https://github.com/user-attachments/assets/d1df18ec-f8c8-4607-b68e-988c1c45c3d8)

- At 1920 × 1080: render finished after 57min.


- At 3840 × 2160: GPU error at split 12, after 1h 42min. Rendered again (only last split), and finished after 2h 13min. Total time: 4h 21min.

### 96 splits (12 × 8):

- At 2560 × 1440: render finished after 3h 23min.
- At 3840 × 2160: GPU error at split 48, after 2h 8min. Rendered again (from split 48), and finished after 2h 13min. Total time: 4h 21min.

### 192 splits (16 x 12):

- At 3840 × 2160: render finished after 5h 57min.

## Results:

Blender rendered up to 880 × 460 (aprox.), while SRT rendered 3840 × 2160 on same computer, GPU, project and settings. Not tested 384 splits.

Obviously, the more the splits, the more the amount of time. With 6 splits almost finishes 1080 resolution, in 38 minutes (which means that at 12 splits is more than enough to finish it). But if you render with 24 splits the same resolution, it took almost double the time than with 6 splits. So it is important to adjust number of splits for each project, in order to minimize render times. 

##

# Test 2: 

### Windows 10, Asus DUAL RTX 3060 12GB, AMD Ryzen 3 1200x, 40GB RAM

## Blender render:

- Above 6144 × 3456: "Out of GPU memory" after 13min.

SRT 6 splits (3 × 2): 

- At 6144 × 3456: render finished after 26min.
- At 8192 × 4608: render finished after 56min.

SRT 12 splits (4 × 3): 

- At 15360 × 8640: render finished after 2 hours and 12 minutes.

Blender rendered up to 6016 × 3384 (aprox.), while SRT rendered up to 15360 × 8640 on same computer, GPU, project and settings. 

16K EXR Multilayer image, yes. With 8 View Layers, and a lot of passes each one of them. But here is the problem: 12 EXR split files rendered, 14.9GB. To be able to work with that, we need a really good computer (Blender's RAM memory reaches 300GB while previewing, only one View Layer, and it takes almost 6 minutes to show up). 
