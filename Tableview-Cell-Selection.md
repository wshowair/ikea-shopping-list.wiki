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

## Triggers point of View
When the user touches down a cell, it becomes in Highlighted State but when the user lift up his finger (touch up) the cell starts to move to Selected State and UITableView notifies its delegate through [tableView:willSelectRowAtIndexPath:][6]. The becomes in Selected State when [tableView:didSelectRowAtIndexPath:][7] is delivered to the delegate.

# Sequence of Messages upon selecting a cell
I have created the following Sequence Diagram to have better visual implementation to exchanged messages when user selects a cell 

![Message Sequence Diagram Image][8] 

Note that second setHighlighted:animated message is to unhighlight the previous highlighted cell (if any). Also no animation when selecting a cell as opposite to unselecting where it is usually done with animation. This is the default action for any UITabelViewCell as when the user selects a cell, usually he is navigating to detailed scene so there is no need to animate the selection but upon getting back to the tableview again, it is HIG requirement to indicate to the user the cell whose detailed view was just displayed.

# Different ways to select a cell programatically



[1]:https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewCell_Class/index.html#//apple_ref/occ/instp/UITableViewCell/selectedBackgroundView
[2]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewDelegate_Protocol/#//apple_ref/occ/intfm/UITableViewDelegate/tableView:willDisplayCell:forRowAtIndexPath:
[3]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewCell_Class/index.html#//apple_ref/occ/instp/UITableViewCell/selectionStyle
[4]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewCell_Class/index.html#//apple_ref/occ/instp/UITableViewCell/selected
[5]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewCell_Class/index.html#//apple_ref/occ/instp/UITableViewCell/highlighted
[6]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewDelegate_Protocol/index.html#//apple_ref/occ/intfm/UITableViewDelegate/tableView:willSelectRowAtIndexPath:
[7]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewDelegate_Protocol/index.html#//apple_ref/occ/intfm/UITableViewDelegate/tableView:didSelectRowAtIndexPath:
[8]: https://dl.dropboxusercontent.com/s/tbdqk4q3v6cpzmq/Cell%20Selection%20Sequence%20Diagram.png