## Lesson 28: Image Processing with Python

### Getting Started

1. Color. If you have experience painting with pigments, you know that mixing red, yellow, and blue pigments can produce other colors. In fact, these three colors are the three primary colors in art, which cannot be further decomposed. In computers, we can combine red, green, and blue light in different proportions to create other colors, so these three colors are the three primary colors of light. In computer systems, we usually represent a color as an RGB value or RGBA value (where A represents the Alpha channel, which determines the transparency of the image pixel).

   | Name            | RGB Value          | Name            | RGB Value         |
   | :-------------: | :----------------: | :-------------: | :---------------: |
   | White           | (255, 255, 255)    | Red             | (255, 0, 0)       |
   | Green           | (0, 255, 0)        | Blue            | (0, 0, 255)       |
   | Gray            | (128, 128, 128)    | Yellow          | (255, 255, 0)     |
   | Black           | (0, 0, 0)          | Purple          | (128, 0, 128)     |

2. Pixel. For an image represented by a sequence of numbers, the smallest unit is a small square of a single color on the image. These small squares each have a clear position and assigned color value. The color and position of these small squares determine the final appearance of the image. They are indivisible units, commonly referred to as pixels. Each image contains a certain number of pixels, which determine the size of the image displayed on the screen. If you enjoy photography or selfies, the term pixel should be familiar to you.

### Processing Images with Pillow

Pillow is a fork derived from the famous Python image processing library PIL. Through Pillow, you can perform various operations such as image compression and image processing. You can install Pillow using the following command.

```Shell
pip install pillow
```

The most important class in Pillow is `Image`. You can read an image using the `open` function of the `Image` module and obtain an `Image` type object.

1. Reading and displaying images

   ```Python
   from PIL import Image
   
   # Read the image to get an Image object
   image = Image.open('guido.jpg')
   # Get the image format through the format attribute of the Image object
   print(image.format) # JPEG
   # Get the image size through the size attribute of the Image object
   print(image.size)   # (500, 750)
   # Get the image mode through the mode attribute of the Image object
   print(image.mode)   # RGB
   # Display the image through the show method of the Image object
   image.show()
   ```

   <img src="https://github.com/jackfrued/mypic/raw/master/20210803202628.png" width="80%">

2. Cropping images

   ```Python
   # Crop the image by specifying the crop area using the crop method of the Image object
   image.crop((80, 20, 310, 360)).show()
   ```

   <img src="https://github.com/jackfrued/mypic/raw/master/20210803202701.png" width="80%">

3. Generating thumbnails

   ```Python
   # Generate a thumbnail of the specified size using the thumbnail method of the Image object
   image.thumbnail((128, 128))
   image.show()
   ```

   <img src="https://github.com/jackfrued/mypic/raw/master/20210803202722.png" width="100%">

4. Scaling and pasting images

   ```Python
   # Read Luo Hao's photo to get an Image object
   luohao_image = Image.open('luohao.png')
   # Read Guido's photo to get an Image object
   guido_image = Image.open('guido.jpg')
   # Crop Guido's head from Guido's photo
   guido_head = guido_image.crop((80, 20, 310, 360))
   width, height = guido_head.size
   # Use the resize method of the Image object to modify the image size
   # Use the paste method of the Image object to paste Guido's head onto Luo Hao's photo
   luohao_image.paste(guido_head.resize((int(width / 1.5), int(height / 1.5))), (172, 40))
   luohao_image.show()
   ```

   <img src="https://github.com/jackfrued/mypic/raw/master/20210803202749.png" width="80%">

5. Rotating and flipping

   ```Python
   image = Image.open('guido.jpg')
   # Use the rotate method of the Image object to rotate the image
   image.rotate(45).show()
   # Use the transpose method of the Image object to flip the image
   # Image.FLIP_LEFT_RIGHT - Horizontal flip
   # Image.FLIP_TOP_BOTTOM - Vertical flip
   image.transpose(Image.FLIP_TOP_BOTTOM).show()
   ```

   <img src="https://github.com/jackfrued/mypic/raw/master/20210803202829.png" width="80%">

6. Manipulating pixels

   ```Python
   for x in range(80, 310):
       for y in range(20, 360):
           # Use the putpixel method of the Image object to modify a specified pixel
           image.putpixel((x, y), (128, 128, 128))
   image.show()
   ```

   <img src="https://github.com/jackfrued/mypic/raw/master/20210803202932.png" width="80%">

7. Filter effects

   ```Python
   from PIL import ImageFilter
   
   # Use the filter method of the Image object to apply a filter to the image
   # The ImageFilter module contains many preset filters and also supports custom filters
   image.filter(ImageFilter.CONTOUR).show()
   ```

   <img src="https://github.com/jackfrued/mypic/raw/master/20210803202953.png" width="80%">

### Drawing with Pillow

Pillow has a module called `ImageDraw`. The `Draw` function of this module returns an `ImageDraw` object. Through methods such as `arc`, `line`, `rectangle`, `ellipse`, `polygon` of the `ImageDraw` object, you can draw arcs, lines, rectangles, ellipses, polygons, and other shapes on the image. You can also add text to the image using the `text` method of this object.

<img src="https://github.com/jackfrued/mypic/raw/master/20210803203016.png" width="80%">

To draw the image shown above, the complete code is as follows.

```Python
import random

from PIL import Image, ImageDraw, ImageFont


def random_color():
    """Generate a random color"""
    red = random.randint(0, 255)
    green = random.randint(0, 255)
    blue = random.randint(0, 255)
    return red, green, blue


width, height = 800, 600
# Create an 800x600 image with white background
image = Image.new(mode='RGB', size=(width, height), color=(255, 255, 255))
# Create an ImageDraw object
drawer = ImageDraw.Draw(image)
# Get an ImageFont object by specifying the font and size
font = ImageFont.truetype('Kongxin.ttf', 32)
# Draw text using the text method of the ImageDraw object
drawer.text((300, 50), 'Hello, world!', fill=(255, 0, 0), font=font)
# Draw two diagonal lines using the line method of the ImageDraw object
drawer.line((0, 0, width, height), fill=(0, 0, 255), width=2)
drawer.line((width, 0, 0, height), fill=(0, 0, 255), width=2)
xy = width // 2 - 60, height // 2 - 60, width // 2 + 60, height // 2 + 60
# Draw a rectangle using the rectangle method of the ImageDraw object
drawer.rectangle(xy, outline=(255, 0, 0), width=2)
# Draw ellipses using the ellipse method of the ImageDraw object
for i in range(4):
    left, top, right, bottom = 150 + i * 120, 220, 310 + i * 120, 380
    drawer.ellipse((left, top, right, bottom), outline=random_color(), width=8)
# Display the image
image.show()
# Save the image
image.save('result.png')
```

> **Note**: The font file used in the code above needs to be prepared by yourself. You can choose your preferred font file and place it in the code directory.

### Brief Summary

When developing with Python, in addition to using Pillow for image processing, you can also use the more powerful OpenCV library for graphics and image processing. OpenCV (Open Source Computer Vision Library) is a cross-platform computer vision library used for developing real-time image processing, computer vision, and pattern recognition programs. In our daily work, many tedious and boring tasks can actually be handled by Python programs. The purpose of programming is to let computers help us solve problems and reduce repetitive and boring labor. Through the study of this chapter, I believe you have already experienced the fun of drawing and editing images with Python programs. In fact, Python can do much more than this. Continue your learning journey!
