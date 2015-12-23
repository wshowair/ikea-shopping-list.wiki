# 1. Non-Sticky Tableview header Problem
[`tableHeaderView`][1] is a special property to set Global Header for the whole table view. The problem is that while scrolling I wanted to display and animate this header. Sometimes it holds important information that you want to display in front of the user all the time while scrolling.

# 2. UITableView & Section Header Solution
In Tableview with Plain Styles, a Section Views are pinned as long as the user is scrolling in the respective section. So If you have only one section It will stick all the time. You just need to implement [`- headerViewForSection:`][2]. But What if you have more than one section? You should think in different way.
 
# 3. Embed UITableView in UIViewController
The trick here is to add a tableview with a sibling view (that represents the sticky header) to a normal UIViewController view. What I did not like about this solution ,after implement [here in this code version][3], is that the bouncing effect is only applied to the tableview while the header sticks fixed in size and position all time. It did not give this kind of smooth user experience to the user. I might think of adding Bouncing animation to such fixed header or see [UITableview embedded in UIScrollview][7]
## 3.1 Technical Notes
Many developers were complaining about vertical spacing between top edges of both UITableView and its first child cell.In my case, I found out that there is _64points_ so I have to set the [contentInset][5] as follows:

```self.listsTableView.contentInset = UIEdgeInsetsMake(-64,0,0,0);```
The reason behind this as i think is in some cases if you have a navigation bar and you are adding scroll view, as fullscreen view so you will need this 64point spacing from the top. By the way it is gonna be automatically 32 points on landscape orientation.

#4. UITableview embedded in UIScrollview
Since UITableview inherits from UIScrollview, this means that technically, I have nested UIScrollviews. The outer scrollview will give the the missing bouncing effect for the fixed header. And now **It looks as if**, it is definitely part of the whole UITableview.
## 4.1 Technical Notes
1. Make sure that you follow [Auto Layout Guidelines for UIScrollviews][4]. Both of tableview and custom header view are embedded into wrapper view which is the only child of the Outer ScrollView.
2. I centred the _Outer ScrollView wrapper_ vertically in its Parent (Outer Scroll View). Accordingly, the height of the Outer Scroll View is always as the height of the device screen. In turn, the user can't really scroll the outer scroll view vertically. Hence the header is sticky all the time. On the other hand, If I set a fixed height to the Outer Scroll View (563 points for example), then tried to scroll vertically through the outer scroll view, The fixed header will disappear which is not required at all. Actually If for future cases, I wanted to use a fixed height instead, I have to make sure that sticky header frame origin.y is always equals to contentOffset.y as Content Offset always represent which part is currently visible from the scrolling content. 
3. Initial implementation for this technique can be found [here in this code version][6]


## 4.2 Enhancements
1. You need to find a suitable way to  prevent the tableview (inner scrollview) from bouncing away from Header view (when contentOffset reaches zero)
2. It is better to Stick the header even if Outer Scroll View is bouncing because tableview reaches the end of its contents.

5. Embed UITableViewController in Container View
The good point about this idea is that you don't have to change any UITableViewController code, Just embed it in View Controller Containment view as [answered here][8]
 
[1]: https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableView_Class/index.html#//apple_ref/occ/instp/UITableView/tableHeaderView
[2]:https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITableView_Class/index.html#//apple_ref/occ/instm/UITableView/headerViewForSection:
[3]:https://github.com/Wael-Showair/ikea-shopping-list/commit/8deb22fd8dcf72767b64a3b8abc2c9d707d3ad7a
[4]:https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/AutolayoutPG/WorkingwithScrollViews.html#//apple_ref/doc/uid/TP40010853-CH24-SW1
[5]:https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIScrollView_Class/index.html#//apple_ref/occ/instp/UIScrollView/contentInset
[6]:https://github.com/Wael-Showair/ikea-shopping-list/commit/a063ec6370899f6664b48013006853f5f239c2f4
[7]:https://github.com/Wael-Showair/ikea-shopping-list/wiki/Tableview-with-Sticky-Header-%28Stationary-View%29/_edit#4-uitableview-embedded-in-uiscrollview
[8]:http://stackoverflow.com/questions/23969587/is-it-possible-to-have-a-fixed-uitableview-header-while-using-sections#answer-34173227