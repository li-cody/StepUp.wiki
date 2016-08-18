# CalendarViewController

This view consists of three parts: the calendar view, the scrolling table view below it, and the navigation bar on the bottom (for some reason XCode wasn't allowing me to add menu buttons to the navigation bar at the top...). 

The calendar is displayed using [CalendarView](https://github.com/n8armstrong/CalendarView). 

```dateArray``` is a String array from which the scrolling table view uses to populate its rows. 

```swift
var dateArray : [String] = ["August 16, 2016", "August 17, 2016", "August 18, 2016", "August 19, 2016", "August 20, 2016", "August 21, 2016"]
```

```func calendarDidSelectDate``` is called whenever a date is selected by the user.
```swift
   func calendarDidSelectDate(date: Moment) {
        self.date = date
        print("hey")
    }
```

![](https://github.com/cl305/StepUp/blob/master/Wiki%20Images/Calendar.png)