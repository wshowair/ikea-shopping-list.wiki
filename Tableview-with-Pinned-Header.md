# Non-Sticky Tableview header
[`tableHeaderView`][1] is a special property to set Global Header for the whole table view. The problem is that while scrolling I wanted to display and animate this header. Sometimes it holds important information that you want to display in front of the user all the time while scrolling.

# Solution 1: UITableView & Section Header
In Tableview with Plain Styles, a Section Views are pinned as long as the user is scrolling in the respective section. So If you have only one section It will stick all the time. You just need to implement [`- headerViewForSection:`][2]. But What if you have more than one section? You should think in different way.
 
# Solution 2: UIViewController with Tableview
The trick here is to add a tableview with a sibling view (that represents the sticky header) to a normal UIViewController view. What I did not like about this solution ,after implement [here in this code version][3], is that the bouncing effect is only applied to the tableview while the header sticks fixed in size and position all time. It did not give this kind of smooth user experience to the user.


[1]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableView_Class/index.html#//apple_ref/occ/instp/UITableView/tableHeaderView
[2]:https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableView_Class/index.html#//apple_ref/occ/instm/UITableView/headerViewForSection:
[3]:https://github.com/Wael-Showair/ikea-shopping-list/commit/8deb22fd8dcf72767b64a3b8abc2c9d707d3ad7a