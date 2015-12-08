# Display of Error Message relevant to Text Field
I wanted to display error message based on user input from text field but I did not find dedicated method for this purpose. So I decided to do one :). Where can I start, I might use any third-party library/framework for this but I don't prefer this option right now. I would like to use original iOS framework classes so that I get all future updated for _UITextField_ class directly. Category is the secret key to achieve my target, it helps me to extend the functionality of specific class even if I don't own the source code. Besides, I don't have to replace every _UITextField_ object with another _CustomUITextField_.

`UITextField+Additions.h`
``` objective-c
@interface UITextField (Additions)
-(void) displayErrorIndicators;
-(void) removeErrorIndicators;
-(void) displayErrorMessage: (NSString*) message;
-(void) removeErrorMessage;
#define ERROR_MSG_TAG       13
@end
```
The interesting point here is the creation of error messages dynamically using Auto Layout Constraints in `displayErrorMessage`. I create an object from _UILabel_, set its tag property to _ERROR_MSG_TAG_ then align its leading edge with the relevant text field as explained in [Align Leading Edges using Auto Layout][1].

**Benefit of custom UITextField Category**
This solution is modular and I can use for future project just by importing `UITextField+Additions.h` and adding `UITextField+Additions.m` to project. How awesome is that :)

[1]: https://github.com/Wael-Showair/ikea-shopping-list/wiki/Auto-Layout-Visual-Format-Langugate#align-leading-edges