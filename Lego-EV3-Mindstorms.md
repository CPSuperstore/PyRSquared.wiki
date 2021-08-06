The [Lego EV3](https://www.lego.com/en-ca/product/lego-mindstorms-ev3-31313) robotics kit is a kit which allows you to easily build robots using Lego. 
Traditionally, to use Python to interact with an EV3 brick, you would need to install a custom OS.

But fear not! There is another way! We can send direct hardware commands to the brick and control it without installing anything!

### Credits
The Lego EV3 library is an object-oriented wrapper for the [ev3-dc Library](https://pypi.org/project/ev3-dc/).

In addition, the following resources were used for understanding the hardware commands which are sent to and from the Lego EV3 brick:
- https://www.mikrocontroller.net/attachment/338591/hardware_developer_kit.pdf
- http://ev3directcommands.blogspot.com/2016/

### Connecting to the Brick

Start by importing the library and instantiating the `EV3` class with one of its class methods.

```python
import PyRSquared.lego_ev3 as lego_ev3

ev3 = lego_ev3.EV3.bluetooth_connection(brick_id_or_mac_address)
```

Here are some notes on the `bluetooth_connection` class method.

- Bluetooth is the most reliable way to connect to the brick, however it may stop working after a few runs. In this case go to the settings tab (with the wrench icon) and scroll down and click on the Bluetooth option. Scroll up to the "Connections" option, and select your computer. In the following menu, select "Disconnect".

- Your computer must have Bluetooth on for this to work. Checking this first will save you hours of hair pulling.

- `brick_id_or_mac` - The ID of the brick/MAC address of the brick to connect to. This can be found by going to the settings tab (with the wrench icon) and scrolling down and selecting the "Brick Info" option. The value is listed under "ID:"

In addition, `usb_connection` or `wifi_connection` could be used. Neither method takes any parameters and is not recommended for use with multiple bricks.

When you are finished with the EV3 brick, be sure to call the `.close()` method to safely close the connection to the brick.