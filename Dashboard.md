# Dashboard View Controller

The Dashboard view currently consists of a table view with a navigation bar on top. Embedded in the navigation bar is a menu button that takes you back to the side menu. 

![](https://github.com/cl305/StepUp/blob/master/Wiki%20Images/DashBoard.png)

The only outlet from the view is menuButton, which corresponds to the menu button that appears in the navigation controller in the top left.

The code that links the segue between the menu button and the side menu is:
```swift
if self.revealViewController() != nil {
            menuButton.target = self.revealViewController()
            menuButton.action = "revealToggle:"
            self.view.addGestureRecognizer(self.revealViewController().panGestureRecognizer())
}
```
