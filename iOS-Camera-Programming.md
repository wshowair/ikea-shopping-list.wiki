To use the camera in iOS there are two approaches to take. The first one is by using [UIImagePickerController][1] where it gives you quick access to the camera with minimal code to write. You can't really make a lot of customization using this class. The second approach is by using [AVFoundation framework][2] where you have full power over controlling almost everything in the camera such as from controls,focus,flash mode, exposure, live preview..etc
In the following sections I am going to add some note about the pros and the cons of both approaches taking into consideration the context of this app which is helping the user to open his camera and capture a photo with specific shopping item then using some sort of Optical Character Recognition (OCR), I should be able to parse the shopping item name, price & aisle number to pick-up.

# Control iPhone Camera using UIImagePickerController
The main advantage of this class is that I did not have to write a lot of code to open the camera and capture a photo. The main disadvantage is that I couldn't customize the live preview of the camera (showing the user what the camera is going to capture or record). I wanted to create a custom preview by adding  a dark overlay with a rectangular area to represent the detection area of the tag of the shopping item. There are default controls for the camera that you can control by the property [`showsCameraControls`][3] . You can even use [`cameraOverlayView`][4] to present your custom controls on top of or instead of default controls. You can have a look at [hash commit][5] as an example of my initial implementation for this special class where I added keyboard icon entry beside default camera controls on the bottom toolbar. After exploring sometime, I decided that certainly I did not want this class because of the following reasons:

1. Couldn't customize live preview of the camera (showing to the user what the camera is going to capture).

2. Didn't want to let the user take a real picture of iKea shopping item tag. Instead I wanted to process the camera frames of the live preview.

3. Couldn't have control over the view of UIImagePickerController since view hierarchy is private. [_source_][6]

4. Couldn't have control over what screen to display after processing the image. By default it displays the image taken with Retake option.

5. Didn't want to save any photos into Photo Library. Just want to process the image on the fly.

For these reasons, I decided to switch to AVFoundation framework to have control over all of previously-mentioned points. Just for my reference, it is better to use [Camera Programming Topics for iOS][7] while using UIImagePickerController class.

Note that I used File's Owner field in Nib Files during the implementation of this class.

# Control iPhone Camera using AVFoundation
In summary, you have to follow [Still and Video Media Capture][8]. I have created session using back camera as input Device and uses [AVCaptureVideoDataOutput][9] as an output for the camera so that I can process uncompressed video frames of the camera live preview. As a last step for presenting the camera view properly, I added a dedicated view DetectionArea as a subview to camera preview view. Note that I override drawRect of this new view and used UIBezierPath to draw a transparent rectangle in the middle of this view while the remaining area is having black background with opacity.
By this way, I finally got uncompressed video frames of the live preview that I can make use of them for image processing step. Also I controlled the sized of the camera preview view since It starts just below the navigation bar and on top of my custom toolbar.

It is worth mentioning that [AVFoundation Programming Guide][10] is the best resource to follow while development. There are practical code examples on how to use the framework at the end of guide home page. I just followed the first code sample and everything was straight forward.

The initial code that I have extracted from Apple source code in [this has commit][11]

[1]:https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIImagePickerController_Class/index.html#//apple_ref/doc/uid/TP40007070-CH3-SW4
[2]:https://developer.apple.com/library/ios/documentation/AudioVideo/Conceptual/AVFoundationPG/Articles/00_Introduction.html#//apple_ref/doc/uid/TP40010188
[3]:https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIImagePickerController_Class/index.html#//apple_ref/occ/instp/UIImagePickerController/showsCameraControls
[4]:https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIImagePickerController_Class/index.html#//apple_ref/occ/instp/UIImagePickerController/cameraOverlayView
[5]:https://github.com/Wael-Showair/ikea-shopping-list/commit/f16b9a20c77d01d583553b183be03f06f8b50c26
[6]:https://developer.apple.com/library/ios/documentation/AudioVideo/Conceptual/CameraAndPhotoLib_TopicsForIOS/Articles/TakingPicturesAndMovies.html#//apple_ref/doc/uid/TP40010406-SW3
[7]:https://developer.apple.com/library/ios/documentation/AudioVideo/Conceptual/CameraAndPhotoLib_TopicsForIOS/Introduction/Introduction.html#//apple_ref/doc/uid/TP40010405-SW1
[8]:https://developer.apple.com/library/ios/documentation/AudioVideo/Conceptual/AVFoundationPG/Articles/04_MediaCapture.html#//apple_ref/doc/uid/TP40010188-CH5-SW2
[9]:https://developer.apple.com/library/ios/documentation/AVFoundation/Reference/AVCaptureVideoDataOutput_Class/index.html#//apple_ref/occ/cl/AVCaptureVideoDataOutput
[10]:https://developer.apple.com/library/ios/documentation/AudioVideo/Conceptual/AVFoundationPG/Articles/00_Introduction.html#//apple_ref/doc/uid/TP40010188
[11]:https://github.com/Wael-Showair/ikea-shopping-list/commit/53c4cf99665841377b891a8ed1eb4324bb92265e