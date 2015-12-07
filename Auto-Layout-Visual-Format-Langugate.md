# Align Leading Edges
Apple [Official Documentation][1] for Auto Layout Visual Format Language is not clear how can I use this language to align edges of views. In New Item Modal Screen, I needed to create UILabel (to indicate error message to the user) programmatically and I have to align its leading edge to the relative UITextField. I wanted to use Visual Format Language to add such constraint.

According to [``` 
+ constraintsWithVisualFormat:options:metrics:views: ```][2], You can set the options argument to different values so that the visual representation does not always reflect horizontal/vertical spacing. It can be AlignLeadingEdges as I want.

Code Sample

``` objective-c

NSString* leadingConstraintsExpression = @"V:[errorMsgLabel][aTextField]";

NSDictionary* viewsDictionary = NSDictionaryOfVariableBindings(aTextField,errorMsgLabel);

NSArray* leadingConstraints = [NSLayoutConstraint 
                                  constraintsWithVisualFormat:leadingConstraintsExpression
                                                      options:NSLayoutFormatAlignAllLeading 
                                                      metrics:nil 
                                                        views:viewsDictionary];

[self.view addConstraints:leadingConstraints];

```

[1]: https://developer.apple.com/library/mac/documentation/UserExperience/Conceptual/AutolayoutPG/VisualFormatLanguage.html#//apple_ref/doc/uid/TP40010853-CH27-SW1

[2]: https://developer.apple.com/library/ios/documentation/AppKit/Reference/NSLayoutConstraint_Class/index.html#//apple_ref/occ/clm/NSLayoutConstraint/constraintsWithVisualFormat:options:metrics:views: