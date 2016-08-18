# RecordCOViewController

Here is a list of all of the outlets in the controller class:

```swift
@IBOutlet weak var menuButton: UIBarButtonItem!
@IBOutlet weak var recordButton: UIButton!
```
The below function uses the UIImagePickerController API to access the camera on the iPhone (specifically in this case to record video). The video recorder is the stock camera UI and video is automatically stored on the phone and accessed via the Photo app. 

```swift
@IBAction func recordCOReading(sender: AnyObject) {
        if (UIImagePickerController.isSourceTypeAvailable(.Camera)) {
            if UIImagePickerController.availableCaptureModesForCameraDevice(.Front) != nil {
                imagePicker.sourceType = .Camera
                imagePicker.mediaTypes = [kUTTypeMovie as String]
                imagePicker.allowsEditing = false
                imagePicker.delegate = self
                
                presentViewController(imagePicker, animated: true, completion: {})
            }
        }
    }
```

![](https://github.com/cl305/StepUp/blob/master/Wiki%20Images/RecordCO.png)



