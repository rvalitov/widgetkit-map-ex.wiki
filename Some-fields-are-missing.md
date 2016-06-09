# The Problem
Sometimes you may face a situation when in the _Content_ interface of the MapEx some fields are not displayed:

* Custom Pin Image
* Custom Pin Anchor X
* Custom Pin Anchor Y

These fields are marked on the following screenshot:
![Map Widget Missing Custom Fields](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-map-ex/images/missing-fields.jpg)

This happens, because MapEx uses the Widgetkit for rendering, and Widgetkit sometimes doesn't show all the required fields. Probably it's a bug of some versions of the Widgetkit.

# Solution
Unfortunately, this problem can't be solved by the MapEx. You have 2 options how to solve this problem:

* Upgrade the Widgetkit to a newer version
* Add the fields manually (**recommended**)

## How to add missing fields manually

### How to manage fields
There's a button _Manage Fields_ In the _Content_ interface at the bottom of the page. If you click it, then you will see a button to add a _New Field_, see the screenshot below:

![Widget Manage Fields](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-map-ex/images/new-field.jpeg)

You will need to add a new field using this button for every field that is missing. For each field you will need to enter _label_, _name_ and _type_ according to the specification below.

### Adding _Custom Pin Image_ field
Please, configure this field with the following values (please, enter them **exactly** as they are here):

| Label  | Name | Type |
| -------| ---- | ---- |
| Custom Pin Image  | custom_pin_path  | Media |

The screenshot:

![Custom Pin Image Field for Map Widget](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-map-ex/images/field-custom-pin-image.jpeg)

### Adding _Custom Pin Anchor X_ field
Please, configure this field with the following values (please, enter them **exactly** as they are here):

| Label  | Name | Type |
| -------| ---- | ---- |
| Custom Pin Anchor X (px)  | custom_pin_anchor_x  | Text |

The screenshot:

![Custom Pin Anchor X Field for Map Widget](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-map-ex/images/field-custom-pin-x.jpeg)

### Adding _Custom Pin Anchor Y_ field
Please, configure this field with the following values (please, enter them **exactly** as they are here):

| Label  | Name | Type |
| -------| ---- | ---- |
| Custom Pin Anchor Y (px)  | custom_pin_anchor_y  | Text |

The screenshot:

![Custom Pin Anchor X Field for Map Widget](https://raw.githubusercontent.com/wiki/rvalitov/widgetkit-map-ex/images/field-custom-pin-y.jpeg)