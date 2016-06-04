# The well known problem
The Yootheme states that putting (or nesting) widgets inside widgets is not supported (e.g. see this [post](https://yootheme.com/support/question/81539)). If you do that, then usually you will face a situation that your widget is not rendered correctly. In case of a Map widget, if you will put it inside another widget (for example, inside a [switcher](http://yootheme.com/demo/widgetkit/joomla/index.php/home/switcher)), then the map will have incorrect rendering and will display invalid region. For example, this is correct rendering with MapEx widget:

![Map widget settings with URLs and links](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-map-ex/images/mapex-widget-inside-uikit-switcher.jpeg)

Incorrect rendering of standard Map widget in the same situation:
![Map widget settings with URLs and links](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-map-ex/images/map-widget-inside-uikit-switcher.jpeg)

The similar problem happens, when you try to put a widget inside a modal (lightbox) - this situation is described in details [here](https://github.com/rvalitov/widgetkit-map-ex/wiki/How-to-show-map-in-lightbox).

# The solution provided by the MapEx widget
The problem mentioned above is a great disappointment for many users! But MapEx widget lacks such limitation. With MapEx you can put the widget inside any other widget or UIKit component, for example the MapEx can be nested inside the following:

- [Switcher Widget](http://yootheme.com/demo/widgetkit/joomla/index.php/home/switcher)
- [Accordion Widget](http://yootheme.com/demo/widgetkit/joomla/index.php/home/accordion)
- [UIKit tabs](http://getuikit.com/docs/tab.html)
- [UIKit switcher](http://getuikit.com/docs/switcher.html)
- [UIKit modal](http://getuikit.com/docs/modal.html)

The MapEx widget works inside other widgets that are not mentioned above, too. If you experience any problems, please, report about this by posting an issue in the tracker [here](https://github.com/rvalitov/widgetkit-map-ex/issues).