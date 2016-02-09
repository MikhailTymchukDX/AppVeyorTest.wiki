


# LineChart ([demo](http://ajaxcontroltoolkit.devexpress.com/LineChart/LineChart.aspx))

 The LineChart control enables you to render a line chart from one or more series of values. This control is compatible with any browser that supports SVG including Internet Explorer 9 and above. This control can display two types of LineCharts: Basic and Stacked. 



## Properties

| Name | Description |
| --- | --- |
| AreaDataLabel |  Enables you to set text/label that will be shown in the tooltip and describe an area data value  |
| BaseLineColor |  Enables you to set the color of the chart's base lines  |
| CategoriesAxis |  Provides a set of values for the category axis to create a line chart  |
| CategoryAxisLineColor |  Enables you to set the color of the category axis lines  |
| ChartType |  Enables you to render two types of line charts: Basic or Stacked  |
| ClientSeries |  Provides a list of series to the client side _**Remarks:**_ _The Series property is required for designer experience support because the editor always prevents the property's capability to provide values to the client side as ExtenderControlProperty at runtime_ |
| DisplayValues |  Whether or not show series values.  |
| Series |  Provides a list of series  |
| TooltipBackgroundColor |  Enables you to set a background color of the tooltip box  |
| TooltipBorderColor |  Enables you to set a border color of the tooltip box  |
| TooltipFontColor |  Enables you to set a font color of the tooltip box  |
| ValueAxisLineColor |  Enables you to set a color of a value axis line  |
| ValueAxisLines |  Enables you to set interval size for a value axis line  |


## Client properties

**areaDataLabel**

 Enables you to set text/label that will be shown in the tooltip and describe a area data value 

_Getter name:_ get_areaDataLabel()

_Setter name:_ set_areaDataLabel(value)



**baseLineColor**

 Enables you to set a color of the chart's base lines 

_Getter name:_ get_baseLineColor()

_Setter name:_ set_baseLineColor(value)



**categoriesAxis**

 Provides a set of values for the category axis to create a line chart 

_Getter name:_ get_categoriesAxis()

_Setter name:_ set_categoriesAxis(value)



**categoryAxisLineColor**

 Enables you to set a color of category axis lines 

_Getter name:_ get_categoryAxisLineColor()

_Setter name:_ set_categoryAxisLineColor(value)



**chartHeight**

 Enables you to customize chart height 

_Getter name:_ get_chartHeight()

_Setter name:_ set_chartHeight(value)



**chartTitle**

 Enables you to set the chart's title 

_Getter name:_ get_chartTitle()

_Setter name:_ set_chartTitle(value)



**chartTitleColor**

 Enables you to set a font color of the chart's title 

_Getter name:_ get_chartTitleColor()

_Setter name:_ set_chartTitleColor(value)



**chartType**

 Enables you to render two types of line charts: Basic or Stacked 

_Getter name:_ get_chartType()

_Setter name:_ set_chartType(value)



**chartWidth**

 Enables you to customize chart width 

_Getter name:_ get_chartWidth()

_Setter name:_ set_chartWidth(value)



**clientSeries**

 Provides a list of series 

_Getter name:_ get_clientSeries()

_Setter name:_ set_clientSeries(value)



**displayValues**

 Whether or not show series values. 

_Getter name:_ get_displayValues()

_Setter name:_ set_displayValues(value)



**theme**

 Enables you to control the appearance of a line chart with a CSS file 

_Getter name:_ get_theme()

_Setter name:_ set_theme(value)



**tooltipBackgroundColor**

 Enables you to set a background color of the tooltip box 

_Getter name:_ get_tooltipBackgroundColor()

_Setter name:_ set_tooltipBackgroundColor(value)



**tooltipBorderColor**

 Enables you to set a border color of the tooltip box 

_Getter name:_ get_tooltipBorderColor()

_Setter name:_ set_tooltipBorderColor(value)



**tooltipFontColor**

 Enables you to set a font color of the tooltip box 

_Getter name:_ get_tooltipFontColor()

_Setter name:_ set_tooltipFontColor(value)



**valueAxisLineColor**

 Enables you to set a color of a value axis line 

_Getter name:_ get_valueAxisLineColor()

_Setter name:_ set_valueAxisLineColor(value)



**valueAxisLines**

 Enables you to set interval size for a value axis line 

_Getter name:_ get_valueAxisLines()

_Setter name:_ set_valueAxisLines(value)



## Client methods

**calculateInterval()**

 Calculates a distance interval for the value axis 



**calculateMinMaxValues(chartType)**

 Calculates minimum and maximum values of specified data 

_Params:_

* **chartType**
    * _Type:_ Sys.Extended.UI.LineChartType
    * _Description:_ Chart type


**calculateValueAxis()**

 Calculates label values for the value axis to display on the chart 



**drawAxisValues()**

 Writes horizontal and vertical axis values of the chart 



**drawBackgroundHorizontalLines()**

 Draws background horizontal lines of the chart 



**drawBackgroundVerticalLines()**

 Draws background vertical lines of the chart 



**drawBaseLines()**

 Draws base lines of the chart 



**drawLegendArea()**

 Draws legends of the chart 



**drawLines()**

 Draws lines on the chart 



**initializeSVG()**

 Creates SVG and its initial content 



# LineChartSeries ([demo](http://ajaxcontroltoolkit.devexpress.com/LineChartSeries/LineChartSeries.aspx))





## Properties

| Name | Description |
| --- | --- |
| Data |  Provides data for a particular series  |
| LineColor |  Enables you to set a line color for a particular series  |
| Name |  The name of the LineChart series  |
