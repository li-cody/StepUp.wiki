## StatisticsViewController

This view is split into three different parts: a regular view that has a picker view embedded into it that allows you to change which type of data is displayed by the chart, the chart view itself in the middle, and the categorical statistics in the views at the bottom. 

The graph is displayed using [Charts](https://github.com/danielgindi/Charts). A tutorial can be found [here](https://www.codebeaulieu.com/56/How-To-Make-Beautiful-iso-charts-by-example). 



Here are a list of outlets available in this controller class:

```swift
    @IBOutlet var chartView: LineChartView!
    @IBOutlet var menuButton: UIBarButtonItem!
    @IBOutlet var graphStepsPicker: UIPickerView!
    @IBOutlet var statOptionButton: UIBarButtonItem!
    
    @IBOutlet var past24HoursLabel: UILabel!
    @IBOutlet var sevenDayAvgLabel: UILabel!
    @IBOutlet var allTimeAvgLabel: UILabel!
    @IBOutlet var moneyEarnedLabel: UILabel!
    @IBOutlet var nextVidLabel: UILabel!
    @IBOutlet var goalsCompleteLabel: UILabel!
```



The following lines are used to initialize the dataset and then configure it by passing it through the ```setChart()``` function.  
```swift
    months = ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"]
    let unitsSold = [20.0, 4.0, 6.0, 3.0, 12.0, 16.0, 4.0, 18.0, 2.0, 4.0, 5.0, 0]
    setChart(months, values: unitsSold)
```

#setChart(dataPoints: [String], values: [Double])

The above function takes in two equally sized arrays, with the first array being the x-values and the second array being the y-values.

The following lines are used to configure different aspects of the chart. ```chartView.noDataText``` sets the default message that appears when a chart view has not been populated with a data set. ```chartView.descriptionText``` sets a small line of text on the chart that describes what the data is. ```chartView.animate()``` sets the animation type of the data being loaded into the chart once the view has been loaded. 

```swift
      chartView.noDataText = "You need to provide data for the chart."
      chartView.descriptionText = ""
      chartView.animate(xAxisDuration: 2.0, yAxisDuration: 2.0, easingOption: .EaseInBounce)
      chartView.xAxis.labelPosition = .Bottom
      var legend = chartView.legend
      legend.enabled = false       
```

The following lines are used to populate the chart view with a configured data set. ```dataEntries``` is initialized as a ChartDataEntry array and is then populated with the data set.  ```chartDataSet``` initializes the y-values of the data set, and the appearance of the graph is then configured. 

```swift
      //Chart data
      var dataEntries: [ChartDataEntry] = []
        
      for i in 0..<dataPoints.count {
          let dataEntry = ChartDataEntry(value: values[i], xIndex: i)
          dataEntries.append(dataEntry)
      }
        
      let chartDataSet = LineChartDataSet(yVals: dataEntries, label: "Steps Walked")
      chartDataSet.setColor(UIColor(red: 0/255, green: 61/255, blue: 245/255, alpha: 1))
      chartDataSet.setCircleColor(UIColor(red: 0/255, green: 61/255, blue: 245/255, alpha: 1))
      chartDataSet.circleHoleColor = UIColor(red: 0/255, green: 61/255, blue: 245/255, alpha: 1)
       
      let chartData = LineChartData.self(xVals: dataPoints, dataSet: chartDataSet)
        
      chartView.data = chartData
```

![](https://github.com/cl305/StepUp/blob/master/Wiki%20Images/Statistics.png)

