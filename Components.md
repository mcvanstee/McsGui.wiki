## Button
### _Description_
A Button can be clicked by using the touch event or key navigation event if the button has focus. When a button is clicked, the callback function of the event is called.

Inheritance: BaseComponent_s\
Implements: Touch_s and KeyNavigation_s

typedef **struct** button_s\
{\
&emsp; BaseComponent_s base;\
&emsp; void (*onPressed)(struct button_s *p_button);\
&emsp; void (*pressed)(struct button_s *p_button);\
&emsp; void (*onReleased)(struct button_s *p_button);\
&emsp; void (*onPressedEvent)(void);\
&emsp; void (*pressedEvent)(void);\
&emsp; void (*onReleasedEvent)(void);\
} Button_s;

### Examples
The following code example creates a Button_s, sets its Bitmap to 'FILE_KEY_ICON_BACK', sets the onReleasedEvent to 'settings_view_navigateTo', adds a new initialized Touch_s struct and sets it size.

    Button_s *p_backButton = button_new();
    button_initBmp(p_backButton, FILE_KEY_ICON_BACK);
    button_setOnReleasedEvent(p_backButton, settings_view_navigateTo);
    base_addNewInitTouch(p_backButton);
    base_setSize(p_backButton, 50, 50);

***

## Rectangle
### _Description_
### Examples

***

## Item
### _Description_
### Examples

***

## Label
### _Description_
### Examples

***

## TextBlock
### _Description_
### Examples

***

## Checkbox
### _Description_
### Examples

***

## RadioGroup
### _Description_
### Examples

***

## ListView
### _Description_
### Examples

***

## ListViewItem
### _Description_
### Examples

***

## Row
### _Description_
### Examples

***

## Column
### _Description_
### Examples

***

## Grid
### _Description_
### Examples

***