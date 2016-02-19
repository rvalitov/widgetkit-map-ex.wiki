# How to use Widgetkit MapEx with ZOO Elements
ZOO is an addon for Joomla! developed by Yootheme, [read more about ZOO](http://yootheme.com/zoo/). The widget can be used with and without ZOO. The instruction below describes how to use the MapEx widget with ZOO.

This screenshots and information here refer to CMS Joomla! 3.4.x with ZOO 3.3.15.

## Usage in Categories or Types Mode

### :one: Setup the App and its App Types

First of all we have to create or edit the _App_ and its _Types_ which we later want to use with our MapEx Widget.

Open the desired _App_ in the _App Manager_ of the ZOO control panel:   

Components :arrow_right: ZOO :arrow_right: App Manager ![Zoo App Manager Configuration Icon](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-map-ex/images/ZOO/appmanagericon.jpg)

Click _Edit Elements_ of the App Type you want to use with MapEx:

![Editing elements ZOO elements for MapEx widget](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-map-ex/images/ZOO/editElements.jpg)

Add a new Image Element and name it _Map Marker Icon_ (or whatever you like).

Create a Google Maps Element and name it _Location_ (or whatever you like), if it doesn't already exist in your App Type:

![Creating elements for ZOO and Map widget](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-map-ex/images/ZOO/createElements.jpg)

Save your Changes.

**Note:** You don't need to assign those Elements in a Template View. We just need to create it for a later use in the Widget.

### :two: Edit the Elements

Create or Edit a ZOO Item for the App Type we modified before. You now should have at least one new _Element_ for the _Map Marker Icon_.

Now choose your desired Marker Icon File for this Item and make sure you defined a _Location_ in the Google Maps Element:

![Editing Zoo items for Map widget](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-map-ex/images/ZOO/editZooItem.jpg)

Save the Element and Repeat those Steps for every Item that you want to be visible on the MapEx Widget.

### :three: Create Map Widget and connect it with ZOO Items

#### Category or App Type

Now we create a new MapEx Widget and set _Source_ to _ZOO_:

![Creating Map widget for ZOO](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-map-ex/images/ZOO/createWidget.jpg)

In the Widget settings select your App as _App_ option.

As _Mode_ we can choose _Categories_ and then select the relevant _Category_ or _Types_ and choose the _Type_ of those items we want to show on our map.

Increase the _Limit_ of items that will be loaded by the Widget if needed.

Now you must link the items of the ZOO to the map Widget. You need to add two Custom Fields to do that:

1. _location_ for the position on the map;
2. _custom_pin_path_ for the Map Custom Icon.

![ZOO Custom fields for Map widget](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-map-ex/images/ZOO/addCustomFields.jpg)

If you use the Mode Categories, then it is important that you edit the Custom Fields for each Type that you want to be visible on the map.

**Important: you must give names the Custom Fields as described above, the Widget always uses _location_ as Location parameter and _custom_pin_path_ as path for the Custom Marker Image.**

Finally we have to change the _Settings_ in our MapEx Widget to activate the Custom Marker mode. Open the _Settings_ interface of the widget and set the _Marker Pin Icon_ option to _Custom_:
  
![Custom Marker Map widget](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-map-ex/images/ZOO/activateCustomMarkerOption.jpg)

Now insert your MapEx Widget on your web page where you want it and we're done. 

### :four: The result
The final result looks as follow:

![MapEx widget with ZOO example](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-map-ex/images/ZOO/result.jpg)

_P.S. Many thanks to Marco Rensch for providing these instructions!_