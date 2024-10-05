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

![SRT Render - 3840 x 2160 - 12splits](https://github.com/user-attachments/assets/d2a357a5-019e-4811-aebd-0b7b19f56b9c)

- At 3840 × 2160: GPU error at split 12, after 1h 42min. Rendered again (only last split), and finished after 9min 42sec. Total time: 1h 54min.

### 96 splits (12 × 8):

- At 2560 × 1440: render finished after 3h 23min.

### 192 splits (16 x 12):

- At 3840 × 2160: render finished after 5h 57min.

## Results:

Blender rendered up to 870 × 485 (aprox.), while SRT rendered 3840 × 2160 on same computer, GPU, project and settings. I didn't tested higher resolutions, but we can guess the results. I think I can render 8K resolution with around 40-50 splits, and so on...

Obviously, the more the splits, the more the amount of time. At 1080 resolution, with 4 splits in 29min 20sec. Same resolution, but with 12 splits, took almost double the time. 4k resolution with 12 splits, 2h, while with 192 splits 6h. So it is important to adjust number of splits for each project, in order to minimize render times. 

##

# Test 2: 

### Windows 10, Asus DUAL RTX 3060 12GB, AMD Ryzen 3 1200x, 40GB RAM

## Blender render:

![SRT Render RTX 1](https://github.com/user-attachments/assets/2d6a97fa-d25d-4b00-b8f2-3973809eeb6a)

- Above 5900 × 3300 (approx.): "Out of GPU memory" after 13min.

## SRT4 render:

### SRT 3 splits (3 × 1): 

![SRT Render RTX 2](https://github.com/user-attachments/assets/af40236b-79fc-43e8-ad09-028a9e017893)

- At 8192 × 4608: render finished after 51min.

### SRT 12 splits (4 × 3): 

![40_srt](https://github.com/user-attachments/assets/18629fb3-9df2-4497-be1f-0b152297ab54)

- At 15360 × 8640: render finished after 2h 12min, failed in Composition stage. But nothing to do with GPU.

The error was a corrupted 4th tile file. So I removed that tile, and rendered again (only that tile): Same result, corrupted file. I've checked the image importing it to Composition Editor in a new Blender project, and the image is not corrupted at all. 

![41_srt](https://github.com/user-attachments/assets/39afcbbf-0c25-4110-b984-18870b52a02e)

The reason is Ryzen 3 1200x processor, which can't handle that amount of data, and Blender has timeouts for some processes (like View Layers list of an EXR file), so it eventually doesn't find any View Layer in the list (since the list has not been retrieved yet).

I've copied all 9 tiles along with Blender project to my other computer (Ryzen 5 5600x, OSX Sonoma, RX570 4GB), and rendered again (since no tile is overwrited, the process continues at Composition stage). No error occurred, 4th tile is not corrupted. 

![42_srt](https://github.com/user-attachments/assets/870a984b-ab99-4fa8-b3b0-2d7148b07671)

So at 15360 × 8640, tiles finished in 2h 10min, and in the other computer, Composition finished in 44min. Total time: 2h 54min.

## Results:

Blender rendered up to 5850 × 3270 (approx.), while SRT rendered up to 15360 × 8640 on same computer (all tiles at least), GPU, project and settings. Since Ryzen 3 1200x can't handle that amount of data, which is not related to Blender, SRT or GPU.

![16K Composition Editor](https://github.com/user-attachments/assets/f7403a2d-7fd4-4876-ad01-d6b905c6854f)

16K EXR Multilayer image, yes. With 9 View Layers, and a lot of passes each one of them. But here is the problem: 9 EXR split files rendered, 10.7GB. To be able to work with that, we need a really good computer (Blender's RAM memory reaches 150GB while previewing, only one View Layer, with Denoise nodes muted, and it takes almost 5 minutes to show up). 
