It is worth mentioning that if you are using UITableViewController, you almost got nothing to worry about selecting a cell. For example, If you navigate to detailed page of any cell then returned back, the UITableViewController automatically animating cell deselection as suggested by HIG. On the other hand, If I embed UITableView inside a ViewController, I have to deselect the current cell in `-viewDidAppear:(BOOL)animated` method which is not a big deal. This is just for reference.

# 1. Set Custom background color for selected cell
It is as simple as setting [selectedBackgroundView][1] property in `UITableViewCell` class **provided that** the [selectionStyle][3] property is **NOT SET** to `UITableViewCellSelectionStyleNone`
``` objective-c
    cell.selectedBackgroundView = [[UIView alloc] init];
    cell.selectedBackgroundView.backgroundColor = [UIColor orangeColor];
```
I think the best location to set this property is while the implementation of 
[- tableView:willDisplayCell:forRowAtIndexPath:][2]

Note that `backgroundView` and `selectedBackgroundView` — Provide a background view (when a cell is unselected and selected) to display behind all other views of the cell. Besides `backgroundColor` cell property.

# 2. Selection versus Highlight
## 2.1 Appearance point of view
[Selected Cell:][4]
> The selection affects the appearance of labels, image, and background. When the selected state of a cell is set to YES, it draws the background for selected cells with its title in white. 

The background will be drawn based on `selectionStyle` & `selectedBackgroundView` values. I could not really see any white titles as Apple documentation mentioned. I just see the background changes as expected.

[Highlighted Cell:][5]

> The highlighting affects the appearance of labels, image, and background. When the highlighted state of a cell is set to YES, labels are drawn in their highlighted text color (default is white).

>Note that for highlighting to work properly, you must fetch the cell’s labels using the textLabel and detailTextLabel properties and set each label’s highlightedTextColor property; for images, get the cell’s image using the imageView property and set the UIImageView object’s highlightedImage property.

Again I don't really see that the default highlighted text color is white.

So I conclude that selected cell appearance affects the background of the cell while the highlighted cell affects the labels text colors as well as the image (if highlightedImage property is set)

## 2.2 Triggers point of View
When the user touches down a cell, it becomes in Highlighted State but when the user lift up his finger (touch up) the cell starts to move to Selected State and UITableView notifies its delegate through [tableView:willSelectRowAtIndexPath:][6]. The becomes in Selected State when [tableView:didSelectRowAtIndexPath:][7] is delivered to the delegate.

# 3. Sequence of Messages upon selecting a cell
I have created the following Sequence Diagram to have better visual implementation to exchanged messages when user selects a cell 

![Message Sequence Diagram Image][8] 

Note that second setHighlighted:animated message is to unhighlight the previous highlighted cell (if any). Also no animation when selecting a cell as opposite to unselecting where it is usually done with animation. This is the default action for any UITabelViewCell as when the user selects a cell, usually he is navigating to detailed scene so there is no need to animate the selection but upon getting back to the tableview again, it is HIG requirement to indicate to the user the cell whose detailed view was just displayed.

# 4. Different ways to select a cell programatically
Rule of thumb: tableview must be responsible for maintaining the selection state of all its cells. 
There are two ways ways to select a cell programmatically either through UITableView or UITableViewCell. **By selection here I mean without navigating to the Detailed View of the cell.**
The UITableViewCell method is only used to tell the cell how to render itself while the UITableView is having smart logic to make sure for example that at any point of time, only one cell is always selected (as long as `allowsMultipleSelection` is set to `NO`). That's why I would prefer to use UITableView methods most of the time.

## 4.1 UITableView Selection Methods
* [- selectRowAtIndexPath:animated:scrollPosition:][10]
* [- deselectRowAtIndexPath:animated:][11]

## 4.2 UITableViewCell Selection Methods
* [- setSelected:animated:][9]
* [- setHighlighted:animated:][12]

Whenever you start using such methods would, you are responsible to revert this operation by yourself. For example: If for some reason you select the UITableViewCell programmatically using the `setSelected:animated:`, then you tap on any cell, then it will get highlighted simultaneously with your manually-selected cell. So you are responsible to unselect it by yourself. I am really not sure why I might exactly need to call such methods manually?

# 5. Cell Selection Animation
* If you want to change the selection animation duration or property (by default it is background), You have to create a custom UITableViewCell then override [- setSelected:animated:][9]. Just Make sure to trigger super's implementation otherwise you could have unanticipated effects on other selection-related behaviours.
* If you don't want the superclass to make any styling changes as a result of the selection, just set the cell's `selectionStyle` property to `UITableViewCellSelectionStyleNone`

[1]:https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewCell_Class/index.html#//apple_ref/occ/instp/UITableViewCell/selectedBackgroundView
[2]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewDelegate_Protocol/#//apple_ref/occ/intfm/UITableViewDelegate/tableView:willDisplayCell:forRowAtIndexPath:
[3]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewCell_Class/index.html#//apple_ref/occ/instp/UITableViewCell/selectionStyle
[4]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewCell_Class/index.html#//apple_ref/occ/instp/UITableViewCell/selected
[5]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewCell_Class/index.html#//apple_ref/occ/instp/UITableViewCell/highlighted
[6]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewDelegate_Protocol/index.html#//apple_ref/occ/intfm/UITableViewDelegate/tableView:willSelectRowAtIndexPath:
[7]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewDelegate_Protocol/index.html#//apple_ref/occ/intfm/UITableViewDelegate/tableView:didSelectRowAtIndexPath:
[8]: https://dl.dropboxusercontent.com/s/tbdqk4q3v6cpzmq/Cell%20Selection%20Sequence%20Diagram.png
[9]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewCell_Class/index.html#//apple_ref/occ/instm/UITableViewCell/setSelected:animated:
[10]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableView_Class/index.html#//apple_ref/occ/instm/UITableView/selectRowAtIndexPath:animated:scrollPosition:
[11]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableView_Class/index.html#//apple_ref/occ/instm/UITableView/deselectRowAtIndexPath:animated:
[12]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewCell_Class/index.html#//apple_ref/occ/instm/UITableViewCell/setHighlighted:animated:
[13]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableViewDelegate_Protocol/index.html#//apple_ref/doc/uid/TP40006942-CH3-SW21