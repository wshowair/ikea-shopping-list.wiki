In cases where textfields as children views to UIViewControllers (other than UITableViewControllers), when user taps on a text field, it might be obscured by the populated keyboard. As per [apple documentation][1], the suggested solution is to embed text field in a scrollview, then when the keyboard is shown, you do the following:
1. calculate its height (since it is different according to device orientation and device type).
2. increase the bottom inset of both scroll view & scroll indicator using the keyboard height.
3. check whether the text field is hidden by the keyboard by checking if the scroll view frame contains the origin point of the text field or not.

So I have created a dedicated category for UIScrollView class, initial version has been [committed here][2]

# 1. Considerations of UIScrollView Category Solution
To make this category usable for future projects, I came across some problems:

## 1.1 TextField is not direct child view to ScrollView
In this case, I can't compare the frame of the scrollview to the origin of the text field since these values are referenced to different coordinate systems. By definition the [frame/origin][5] are measured relative to parent view. I must unify the coordinate system of measurement by converting origin of descendent text field to the parent view of scroll view. Fortunately, UIKit provide [bunch of useful methods][3] such as[
`- convertPoint:toView:`][4] for such conversions

## 1.2 TextField is located just above the expected keyboard height
In this case, the text field will be partially obscured by the keyboard. The reason is that the scrollview frame will contain the origin point of the text field , hence no scrolling will take place and the result is what is indicated in this image.

![TextField is partially obscured by keyboard][6]

To solve this problem, simply, change the condition to check whether the scrollview frame contains the whole frame of text field (instead of its origin). Thus the some scrolling will take place and the text field will not be obscured by the keyboard at all independent on its location on the screen.

## 1.3 TextField is totally off the screen
In some cases when you create textfield programmatically then populate the keyboard automatically. If the textfield was totally off-screen, (This by the way is probable to happen on small screens such as iPhone 4S (which has 480 points height), You will find that the textfield will be at the top of the screen and if there is a navigation bar at the top, the text field will be partially obscured by the navigation bar as indicated in this image:

![TextField obscured by the navigation bar after scrolling][7]

To solve this problem, add a guard condition if the textfield origin is beyond the screen height, then decrease the origin vertical point (by the height of the text field) to which the scroll view will scroll. Hence, the textfield will be almost centred vertically in the screen while the keyboard is shown. Please note that this is correct as long as the textfield height is reasonable not to be obscured again by the keyboard.
 
[1]: https://developer.apple.com/library/ios/documentation/StringsTextFonts/Conceptual/TextAndWebiPhoneOS/KeyboardManagement/KeyboardManagement.html#//apple_ref/doc/uid/TP40009542-CH5-SW7
[2]:https://github.com/Wael-Showair/ikea-shopping-list/blob/fd7e0c9a9daf290d33105fcd7aac29f5fab6a538/iKea%20Shopping%20List/views/UIScrollView%2BObscuringKeyboard.m
[3]:https://developer.apple.com/library/ios/documentation/General/Conceptual/Devpedia-CocoaApp/CoordinateSystem.html
[4]:https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIView_Class/#//apple_ref/occ/instm/UIView/convertPoint:toView:
[5]:https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/ViewPG_iPhoneOS/WindowsandViews/WindowsandViews.html#//apple_ref/doc/uid/TP40009503-CH2-SW6
[6]:https://www.dropbox.com/s/macsafjbd3460vb/textfield%20intersect%20with%20keyboard.png?raw=1
[7]:https://www.dropbox.com/s/i9rtxin1h8u6t0k/textfield%20at%20the%20top.png?raw=1