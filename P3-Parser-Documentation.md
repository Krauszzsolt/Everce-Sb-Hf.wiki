## Introduction ## 
The parser component is a C++ dynamic library. It has 2 main objects and 1 auxiliary object.
## Main Objects
### CIFF
The CIFF objects primary role is to parse and store a .ciff file.

The CIFF class uses two auxiliary classes: 
* A Pixel class, which stores a pixel's data in RGBA format.
* A CIFF_format_exception class, which is derived from std::exception.

Fields:
* header_size: unsigned long long - The size of the header
* content_size: unsigned long long - The size of the content
* width: unsigned long long - The width of the image
* height: unsigned long long - The height of the image
* caption: std::string - Caption of the image
* tags: std::list<std::string> - The tags of the image
* pixels: Pixel[] - Array which stores the pixel data of the image

Methods:
* (constructors) - All of the constructors are used in usual way.
* getPixel(i: unsigned int, j: unsigned int): Pixel& - returns a specific Pixel of the image

Friend methods:
* operator>>(is: std::istream&, ciff: CIFF&): std::istream& - Parses a CIFF file from a stream
  * This method parses the file based on the specification of the CIFF files. When the file is faulty, the parser throws a CIFF_format_exception.
  * The stream needs to be binary, every input is read in a binary fashion.

### CAFF
The CAFF objects primary role is to parse and store a .caff file.

The CAFF class uses two auxiliary classes: 
* A Date class, which stores a timestamp in year, month, day, hour, minute format.
* A CAFF_format_exception class, which is derived from std::exception.
* PaddedCiffProxy class, which is a proxy class of a CIFF file. This pads an image which helps in the preview generation.

Fields:
* header_size: long long - The size of the header.
* num_anim: long long - Number of images in the animation.
* creator_date: Date - The timestamp of the creation.
* creator_len: long long - The length of the creator name.
* creator: std::string - The name of the creator.
* durations: unsigned long long[] - The duration of images in the animation.
* ciffs: CIFF[] - The images of the animations in CIFF objects.
* BigI: int - An auxilliary index which is used while parsing a file.

Methods:
* (constructors) - All of the constructors are used in usual way.
* getBitMapPreview(unsigned char* bitmap, unsigned long long size): void - Generates a .bmp preview of the CAFF file in specified size.
  * If the requested image is smaller than the original, it generates a preview using bilinear interpolation.
  * The generated .bmp file is uncompressed and doesn't uses palettes.

Friend methods:
* operator>>(is: std::istream&, caff: CAFF&): std::istream& - Parses a CAFF file from a stream
  * This method parses the file based on the specification of the CAFF files. When the file is faulty, the parser throws a CAFF_format_exception.
  * The stream needs to be binary, every input is read in a binary fashion.
  * This method invokes the stream operator of the CIFF object.

## Auxiliary Object
### Preview Provider
The primary role of this class is to export a function which can be used by an other component.
It contains a single function which from a raw CAFF file generates a preview file in .bmp format.
It also reverts the order of the pixels, so the preview picture isn't upside down. 