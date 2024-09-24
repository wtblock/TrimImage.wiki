# Welcome to the TrimImage wiki!

This is a simple command line program to trim pixels from all sides of an image and to force a specific aspect ratio.

Executing the program without any parameters will display usage information:

![image](https://github.com/user-attachments/assets/1f9b557f-ab7a-4688-85c2-80825bb345f5)

Some scanner applications can automatically crop multiple images from a single scan. It is common for those types of applications to make mistakes that will force the user to manually open the images, one at a time, in an editor and clean up the mistakes. This defeats the purpose of automatically cropping the images if you still must edit each of the photographs.

Also, it can be useful to force images to have consistent aspect ratios which traditionally required the user to manually edit each photograph.

TrimImage addresses both issues.

## Trimming Images

I'm in the process of digitizing thousands of family photos from albums over fifty years old. Whenever possible, I carefully detach the photos from the card stock and scan them with my "Epson FF-680W," which works wonderfully. However, with the oldest albums, the photos are often so adhered to that attempting to remove those risks damaging the pictures.

In such cases, I must use my flatbed scanner, which is integrated into my "HP Color LaserJet Pro MFP M283cdw," to scan the whole album page. Typically, this involves opening the scanned image in an editor and manually cropping each photo. Consequently, I searched online for a software that could automate this task and found "VueScan," which operates the scanner and automatically stores each photo as an individual file, rather than one single image of the album page like the following:

![image](https://github.com/user-attachments/assets/7b49a12b-3253-48fc-8d8d-7c37ebd7ce6a)

VueScan initially generates a preview of the page and automatically delineates each image, providing the user with a visual guide for how the photos will be cropped. Handles are affixed to one of the images, allowing for fine-tuning of the crop. Clicking on the other images enables similar adjustments. In the examples provided, the outlines accurately reflected the intended cropping of the photographs. Below is a depiction of the preview screen:

![image](https://github.com/user-attachments/assets/bc1ca235-c4f7-41c3-8796-17f128503943)

As you can see, the outlines do not need any adjustments, so I was able to proceed to the scan which generates the individual image files. An overview is presented in the application to show what the output image will look like:

![image](https://github.com/user-attachments/assets/fa05017e-1dc9-4fe4-a948-9a8764f3a819)






