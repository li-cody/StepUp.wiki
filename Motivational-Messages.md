# Overview

The motivational messages section of the app is divided into three separate views and corresponding controllers: MMView, EditMessageView, and AddMessageView. Most of the data passing is done in MMViewController. EditMessageViewController and AddMessageViewController are simply responsible for loading in messages as well as handling segues out of the view. 

# MMViewController

Here is a list of the outlets available:

```swift
    @IBOutlet weak var addButton: UIBarButtonItem!
    @IBOutlet weak var menuButton: UIBarButtonItem!
```

This function simply segues from the EditMessageView back to this view. 
```swift
    @IBAction func cancel(segue:UIStoryboardSegue) {
        
    }
```

This function saves the message entered into the text field in the AddMessageView and passes it back to this view so that it can be updated and displayed in this class' table view. 
```swift
 @IBAction func done(segue: UIStoryboardSegue) {
        let messageDetailVC = segue.sourceViewController as! AddMessageViewController
        messageArray.append(messageDetailVC.message)
        print(messageDetailVC.message)
        self.tableView.reloadData()
    }
```

This function saves the edited message entered into the text field in the EditMessageView and passes it back to this view so that it can be updated and displayed in this class' table view. 
```swift
@IBAction func saveToMainViewcontroller (segue: UIStoryboardSegue) {
        let detailViewController = segue.sourceViewController as! EditMessageViewController
        let index = detailViewController.index
        let editString = detailViewController.editedMessage
        messageArray[index!] = editString!
        self.tableView.reloadData()
        
    }
```

This function allows the user to edit a message by tapping on it. It simply passes the String contained in the tapped row of the table of messages via a segue into the EditMessageView. 
```swift
    override func prepareForSegue(segue: UIStoryboardSegue, sender: AnyObject?) {
        if segue.identifier == "edit" {
            let path = tableView.indexPathForSelectedRow
            let detailViewController = segue.destinationViewController as! EditMessageViewController
            detailViewController.index = path?.row
            detailViewController.modelArray = messageArray
            
        }
    }
```
![](https://github.com/cl305/StepUp/blob/master/Wiki%20Images/Messages.png)

# EditMessageViewController

The outlet below is the only one available in this class:
```swift
    @IBOutlet weak var editMessageField: UITextField!
```

![](https://github.com/cl305/StepUp/blob/master/Wiki%20Images/EditMessage.png)

# AddMessageViewController

Here is a list of available outlets:

```swift
    @IBOutlet weak var cancelButton: UIBarButtonItem!
    @IBOutlet weak var messageField: UITextView!
```

![](https://github.com/cl305/StepUp/blob/master/Wiki%20Images/AddMessage.png)