
A collection of examples to get you started.

All the `tp*` file types in the downloads offered below are for direct import into Touch Portal (.tpz = page, .tpb = button).
You may need to right-click (context menu) on the links and "Save As.." for the downloads to work properly.

Some of the examples use TP global Values for testing with. For example a common one has the name/id of "**test.dynamic_icon_value_1**".
If you download some of the button examples, you would need to create/have this Value defined in the TP Values tab.
I use a TP Slider with a "Set Value" connector to change the value for testing.

---
<details open>
<summary>Table of Contents</summary>

- [Basic Single-Action Icons](#basic-single-action-icons)
  - [Simple Round Gauge On a Button](#simple-round-gauge-on-a-button)
  - [Usage from Events tab](#usage-from-events-tab)
    - [Simple Round Gauge](#simple-round-gauge)
    - [Simple Bar Graph](#simple-bar-graph)
    - [Sample Icon Use](#sample-icon-use)
- [Layered Image Icons](#layered-image-icons)
  - [Turn Coordinator Gauge](#turn-coordinator-gauge)
  - [LCD Gauge from Images](#lcd-gauge-from-images)
  - [Stopwatch Example Page](#stopwatch-example-page)
- [Tiled Icons](#tiled-icons)
  - [Basic Horizontal Progress Bar](#basic-horizontal-progress-bar)
  - [Interactive Dial Control](#interactive-dial-control)
  - [Hue-shifting Vertical Meter Bar](#hue-shifting-vertical-meter-bar)

</details>


---
---

## Basic Single-Action Icons

---
### Simple Round Gauge On a Button

<img src="examples/basic/round-gauge-on-button--image.png" />

Here is an example of using a Simple Round gauge with a button's On Event tab. The image updates whenever the test Global Value changes.

<a href="examples/basic/round-gauge-on-button-event.png"><img src="examples/basic/round-gauge-on-button-event-thmb.png" /></a>

- Download Example: <a href="examples/basic/DynamicIcons_SimpleRoundGaugeWithTestValue.tpb">DynamicIcons_SimpleRoundGaugeWithTestValue.tpb</a>

---
### Usage from Events tab

#### Simple Round Gauge

Using the Touch Portal Open Hardware Monitor Plugin state, this will generate a Cyan colored radial gauge with no background and no shadow.

<a href="examples/basic/SimpleRoundGauge-Sample.png"><img src="examples/basic/SimpleRoundGauge-Sample-thmb.png" /></a>

#### Simple Bar Graph

Using the Touch Portal Open Hardware Monitor Plugin state, this will generate a Blue colored bar graph with no background and each bar with have a width of 10px

<a href="examples/basic/SimpleBarGraph-Sample.png"><img src="examples/basic/SimpleBarGraph-Sample-thmb.png" /></a>

#### Sample Icon Use

In order to use the icons created above, they first have to have been started to be generated. So at least one action needs to fire that will tell the plugin to generate a new state with the name you have provided. Once that is done here is an example of how to use that icon to change the icon on the button you have.

<a href="examples/basic/SimplRoundGauge-IconSample.png"><img src="examples/basic/SimplRoundGauge-IconSample-thmb.png" /></a>



---
---
## Layered Image Icons

---
### Turn Coordinator Gauge
This DI example stacks and transforms 4 separate images to create an animated airplane gauge.

<a href="examples/tc-gauge/turn-coordinator.jpg"><img src="examples/tc-gauge/turn-coordinator.jpg" /></a>

- Button: <a href="examples/tc-gauge/DynamicIcons_TurnCoordinator_example.tpb">DynamicIcons_TurnCoordinator_example.tpb</a>
- Images: <a href="examples/tc-gauge/turn-coordinator-gauage-images.zip">turn-coordinator-gauage-images.zip</a><br />
  (unzip into your DI plugin's default image path folder, which by default is the TP data folder, merging with existing "images" directory if you have one)

The button example requires a Global Value for testing with. The one in the button has the name/id of "test.dynamic_icon_value_1"
which you may need to create separately. I use a TP Slider with a "Set Value" connector to change the value for testing.

Here is the flow which sets up and animates the gauge composite image using Dynamic Image actions (click for full-size).

<a href="examples/tc-gauge/event-flow.png"><img src="examples/tc-gauge/event-flow-thmb.png" /></a>

---
### LCD Gauge from Images

<img src="examples/lcd-gauge/lcd-gauge-image.png" />

This example uses individual images of LCD digits (0-9) to create a 3-digit speedometer readout.

- Button: <a href="examples/lcd-gauge/DynamicIcons_LCD_Gauge_Example.tpb">DynamicIcons_LCD_Gauge_Example.tpb</a>
- Images: <a href="examples/lcf-gauge/lcd-gauge-number-images.zip">lcd-gauge-number-images.zip</a><br />
  (unzip into your DI plugin's default image path folder, which by default is the TP data folder, merging with existing "images" directory if you have one)

The button example requires a Global Value for testing with.

Here is the flow which sets up and animates the gauge composite image using Dynamic Image actions (click for full-size).

<a href="examples/lcd-gauge/event-flow.png"><img src="examples/lcd-gauge/event-flow-thmb.png" /></a>

---
### Stopwatch Example Page
This DI example stacks and transforms 3 separate images to create a working stopwatch animation with moving second and minute hands,
and adds a dynamic text layer showing the current time overlaid on the stopwatch image. This is an actual working stopwatch, even
w/out the dynamic image part -- it uses some simple Touch Portal actions to work and also displays the time as plain-text (the larger text
at the bottom).

<a href="examples/stopwatch/stopwatch-page.jpg"><img src="examples/stopwatch/stopwatch-crop-thmb.jpg" /></a>

- Download: <a href="examples/stopwatch/DynamicIcons-Stopwatch-Demo-v3.tpz">DynamicIcons-Stopwatch-Demo-v3.tpz</a>

The download includes all required images, as well as two TP Global Values used by the script. If you happen to have installed
an earlier version of this page, first go and delete any Global Values that start with "mp.timer" and the "sw" folder in your
Touch Portal data folder's "images" directory.

Here is the flow which sets up and animates the stopwatch face composite image using Dynamic Image actions (click for full-size).

<a href="examples/stopwatch/event-flow.png"><img src="examples/stopwatch/event-flow-thmb.png" /></a>

---
---
## Tiled Icons

Tiled icons require multiple button spaces to display, so each button which will be displaying part of the final image needs an On Event handler to show its tile.  Only one button, or event, needs to actually create and update
the Dynamic Icon definition.


---
### Basic Horizontal Progress Bar

<img src="examples/basic/linear-prog-bar-image.png" />

Here is an example of using a Linear Progress Bar with a button's On Event tab. It spans 3 button spaces of a page.

This is the event flow on the first (or "main") button of the tile group, which has the actions to generate the icon.
In the screenshot above it is the button on the far left and the progress bar grows from left to right.

The image updates whenever the test Global Value changes.

<a href="examples/basic/linear-prog-bar-event-flow-1.png"><img src="examples/basic/linear-prog-bar-event-flow-1-thmb.png" /></a>

This progress bar tiles across 3 button spaces. The other 2 buttons just need simple event handlers to update the button's icon whenever the corresponding state changes. Note the slightly different state names.

Button/tile 2, to the right of button 1:<br />
<a href="examples/basic/linear-prog-bar-event-flow-2.png"><img src="examples/basic/linear-prog-bar-event-flow-2-thmb.png?" /></a>

Button/tile 3, to the right of button 2:<br />
<a href="examples/basic/linear-prog-bar-event-flow-3.png"><img src="examples/basic/linear-prog-bar-event-flow-3-thmb.png?" /></a>

- Tile 1 Button: <a href="examples/basic/DynamicIcons_HorizontalProgressBar_Tile1_main.tpb">DynamicIcons_HorizontalProgressBar_Tile1_main.tpb</a> (main button)
- Tile 2 Button: <a href="examples/basic/DynamicIcons_HorizontalProgressBar_Tile2.tpb">DynamicIcons_HorizontalProgressBar_Tile2.tpb</a>  (copy and edit the state names for tile 3)

---
### Interactive Dial Control

<img src="examples/tiled-dial/tiled-dial-image.png" />

This example uses an image of a knob/dial to reflect some value. It can also be used to change the same value, providing what essentially looks like a working "dial" control

It spans 2 button spaces of a page, with the dial image centered. This way each of the two buttons can be used to increase or decrease the value separately.

This is the event flow on the first (or "main") button of the tile group, which has the actions to generate the icon.
In the screenshot above it is the button on the far left. It also acts as a button to decrement a test TP Value.

The left side of the image, tile 1, updates whenever the test Global Value changes.

<a href="examples/tiled-dial/main-button-flows.png"><img src="examples/tiled-dial/main-button-flows-thmb.png" /></a>

This knob tiles across 2 button spaces. The other button just needs a simple event handler to update the button's icon whenever the corresponding state changes. Note the slightly different state names.

Button/tile 2, to the right of button 1:<br />
<a href="examples/tiled-dial/right-button-flows.png"><img src="examples/tiled-dial/right-button-flows-thmb.png" /></a>

- Tile 1 Button: <a href="examples/tiled-dial/DynamicImages_Tiled_Dial_Example_Tile1_main.tpb">DynamicImages_Tiled_Dial_Example_Tile1_main.tpb</a> (main button)
- Tile 2 Button: <a href="examples/tiled-dial/DynamicImages_Tiled_Dial_Example_Tile2.tpb">DynamicImages_Tiled_Dial_Example_Tile2.tpb</a>
- Dial Image: <a href="examples/tiled-dial/encoder-dial-3.png">encoder-dial-3.png</a>

---
### Hue-shifting Vertical Meter Bar

<img src="examples/hue-prog-bar/vert-prog-bar-hue-rotate-image1.png" />
<img src="examples/hue-prog-bar/vert-prog-bar-hue-rotate-image2.png" />
<img src="examples/hue-prog-bar/vert-prog-bar-hue-rotate-image3.png" />

This somewhat more complex example uses a combination of static images, a drawing filter, a Linear Progress Bar,
and a Text layer to create a "meter" type display across 3 vertically-stacked buttons.
The Event flow is fully documented with comments.

This is the event flow on the first (or "main") button of the tile group, which has the actions to generate the icon.
In the screenshot above it is the button at the top.

The image updates whenever the test Global Value changes.

<a href="examples/hue-prog-bar/event-flow-main.png"><img src="examples/hue-prog-bar/event-flow-main-thmb.png" /></a>

This progress bar tiles across 3 button spaces. Same as with all other tiled icons, the other buttons just need simple event handlers to update the button's icon whenever the corresponding state changes.

For example button/tile 2, underneath button 1:<br />
<a href="examples/hue-prog-bar/event-flow-tile2.png"><img src="examples/hue-prog-bar/event-flow-tile2-thmb.png" /></a>

- Tile 1 Button: <a href="examples/hue-prog-bar/DynamicIcons_VerticalHueProgressBar_Tile1_main.tpb">DynamicIcons_VerticalHueProgressBar_Tile1_main.tpb</a> (main button)
- Tile 2 Button: <a href="examples/hue-prog-bar/DynamicIcons_VerticalHueProgressBar_Tile2.tpb">DynamicIcons_VerticalHueProgressBar_Tile2.tpb</a> (copy and edit the state names for tile 3)
- Images: <a href="examples/hue-prog-bar/vu_bar_images.zip">vu_bar_images.zip</a><br />
  (unzip into your DI plugin's default image path folder, which by default is the TP data folder, merging with existing "images" directory if you have one)
