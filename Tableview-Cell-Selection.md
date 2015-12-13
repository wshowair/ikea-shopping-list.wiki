# Set Custom background color for selected cell

Note that `backgroundView` and `selectedBackgroundView` — Provide a background view (when a cell is unselected and selected) to display behind all other views of the cell. Besides `backgroundColor` cell property.

It is as simple as setting [selectedBackgroundView][1] property in `UITableViewCell` class **provided that** the [selectionStyle][3] property is **NOT SET** to `UITableViewCellSelectionStyleNone`
``` objective-c
    cell.selectedBackgroundView = [[UIView alloc] init];
    cell.selectedBackgroundView.backgroundColor = [UIColor orangeColor];
```
I think the best location to set this property is while the implementation of 
[- tableView:willDisplayCell:forRowAtIndexPath:][2]

The tableview must be responsible for maintaining the selection state of all its cells. The UITableViewCell method is only used to tell the cell how to render itself

# Selection versus Highlight
## Appearance point of view
[Selected Cell:][4]
> The selection affects the appearance of labels, image, and background. When the selected state of a cell is set to YES, it draws the background for selected cells with its title in white. 

The background will be drawn based on `selectionStyle` & `selectedBackgroundView` values. I could not really see any white titles as Apple documentation mentioned. I just see the background changes as expected.

[Highlighted Cell:][5]

> The highlighting affects the appearance of labels, image, and background. When the highlighted state of a cell is set to YES, labels are drawn in their highlighted text color (default is white).

>Note that for highlighting to work properly, you must fetch the cell’s labels using the textLabel and detailTextLabel properties and set each label’s highlightedTextColor property; for images, get the cell’s image using the imageView property and set the UIImageView object’s highlightedImage property.

Again I don't really see that the default highlighted text color is white.

So I conclude that selected cell appearance affects the background of the cell while the highlighted cell affects the labels text colors as well as the image (if highlightedImage property is set)
  
# Sequence of Events/messages upon selecting a cell
# Different ways to select a cell programatically



[1]:https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewCell_Class/index.html#//apple_ref/occ/instp/UITableViewCell/selectedBackgroundView
[2]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewDelegate_Protocol/#//apple_ref/occ/intfm/UITableViewDelegate/tableView:willDisplayCell:forRowAtIndexPath:
[3]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewCell_Class/index.html#//apple_ref/occ/instp/UITableViewCell/selectionStyle
[4]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewCell_Class/index.html#//apple_ref/occ/instp/UITableViewCell/selected
[5]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewCell_Class/index.html#//apple_ref/occ/instp/UITableViewCell/highlighted