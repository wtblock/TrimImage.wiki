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

The issue is evident in the image above, as the final crop doesn't align with the preview screen's display. There's a narrow strip of cardstock, approximately forty pixels wide, at the image's top. Currently, it's necessary to manually crop each output image file, which means I'm visiting the editor as frequently as I did prior to using VueScan. However, the key improvement is that I now have separate files for each photo instead of just one. This is advantageous as it allows for the creation of a program to automatically trim these individual files, which is precisely the purpose of TrimImage.

The image presented is a classic instance of an event from the past captured in a series of photographs, thirty-seven to be exact:

![image](https://github.com/user-attachments/assets/7cd899e1-dece-4561-b3fa-8f41ada2fa79)

Each image displays a forty-pixel error at the top, and one image shows a seventy-pixel error. To demonstrate how it functions, I will execute the TrimImage program in the command prompt:

![image](https://github.com/user-attachments/assets/a8caf3fa-863c-4315-a457-c700ab5ebac4)

The command line is: 

    TrimImage . t=70 b=5 l=5 r=5

The dot after the program indicates that the current folder is being used and the other parameters represent top, bottom, left, and right in pixels. For this command to work, TrimImage must be in the executable path, otherwise an entire pathname to the executable would be required. The five-pixel correction to the side other than the top was necessary because some of the images had minor errors along those sides.

As the program runs, a status update ticker shows which image is currently being processed and the changes made to its dimensions. The original images remain unaltered, while the modified versions are stored in a sub-folder named "Corrected." In this instance, all thirty-seven images were adjusted in under ten seconds. The outcomes can be found in the "Corrected" folder as shown here:

![image](https://github.com/user-attachments/assets/31e8f935-3556-4277-a314-8ac4de7173d0)

After reviewing the results, I move the corrected images back to the original folder and delete the corrected folder.

## Forcing Aspect Ratio

This procedure calculates the trimming necessary to force the image to use a specified aspect ratio. This is important to me because I publish my scanned images in a Microsoft Word document, and I want the images to line up neatly on a page.

![image](https://github.com/user-attachments/assets/c960fed9-d558-4e9f-abb6-a888e005c242)

Without the ability to force the aspect ratio, an orderly grid like you see above is not possible. Most photographs are near to a 3:2 aspect ratio, so that is the standard I have adopted for my books. If the image is in portrait mode, TrimImage with reverse the aspect given to be 2:3. Now that all the images have been cleaned up with the trimming done above, I will run another command to set the aspect ratio to 3:2:

![image](https://github.com/user-attachments/assets/d5e892ae-7b8d-42c3-9c51-783cb64815bc)

The command line is: 

    TrimImage . a=3:2

Like the trimming operation, a status is output to the screen for the user to see the progress. Again, the original photographs are not modified but are instead copied to the sub-folder "Corrected." Since a 3:2 ratio is one and a half, we can verify the results by looking at the resulting dimensions:

![image](https://github.com/user-attachments/assets/dbcfe624-2dc7-4178-bf19-937cc698cf43)

The Dimensions column is in the format of "width x height" in pixels. The highlighted landscape photograph has dimensions of 2922 x 1948. If you divide 2922 by 1948, the result is 1.5 as expected. In the following, a portrait photograph is highlighted:

![image](https://github.com/user-attachments/assets/9deaba6e-1c71-47bf-a9ef-65659fdb6a2b)

The dimensions are 1908 x 2863, so for portrait mode we divide the height by the width, 2863 / 1908, which yields the expected 1.5.










