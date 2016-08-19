# TodaysGoalsViewController

This view is divided into two main views: The progress ring at the top and current stats at the bottom.

Progress ring uses [KDCircularProgress](https://github.com/kaandedeoglu/KDCircularProgress). A tutorial can be found [here](https://www.andrewcbancroft.com/2015/07/09/circular-progress-indicator-in-swift/).
  

This is a list of the outlets available in view controller:

```swift
//Progress ring section
    
    @IBOutlet weak var progressCircle: KDCircularProgress!
    @IBOutlet var stepsToGoal: UILabel! //Default set to 10000
    @IBOutlet var currentTime: UILabel!
    @IBOutlet var currentSteps: UILabel!
    @IBOutlet var uploadVideoButton: UIButton!
    
    //Top left
    @IBOutlet var currentActivityTime: UILabel!
    
    //Top right
    @IBOutlet var currentUploadCount: UILabel!
    @IBOutlet var abstinentPayoutCount: UILabel!
    
    //Bottom left
    @IBOutlet var goalPayout: UILabel!
    @IBOutlet var payoutIfWearingWatch: UILabel!
    
    //Bottom right
    @IBOutlet var totalEarned: UILabel!
    @IBOutlet var abstinenceEarned: UILabel!
    @IBOutlet var exerciseEarned: UILabel!
```

Line 55 uses ```func newAngle()``` to calculate the angle that the progress bar will fill up to based on the current step count and the maximum step count. 
```swift
progressCircle.animateToAngle(newAngle(), duration: 1, completion: nil)
```

![](https://github.com/cl305/StepUp/blob/master/Wiki%20Images/TodaysGoals.png)

