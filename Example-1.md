Sample python script [ivport_test_A.py](/ivmech/ivport/blob/master/ivport_test_A.py) is switching camera with using GPIO levels by user input. Before using it, required dependency `python-rpi.gpio` have to be installed with `sudo apt-get install python-rpi.gpio` command from the Terminal.

```python
...
import RPi.GPIO as gp

gp.setwarnings(False)
gp.setmode(gp.BOARD)

gp.setup(7, gp.OUT)
gp.setup(11, gp.OUT)
gp.setup(12, gp.OUT)

gp.output(7, False)
gp.output(11, False)
gp.output(12, True)
...
```
### Starting Ivport Switching

Therefore it can be started with `sudo python ivport_test_A.py` from the Terminal;

It asks which camera wanted to use with `Enter Selection (q for quit):`

1,2,3,4 can be entered for selection camera. Let the script running.

### Taking Photograph

From another terminal connection it is possible to take photograph;

`Enter Selection (q for quit):1`

`raspistill -o camera1.jpg`

***

`Enter Selection (q for quit):2`

`raspistill -o camera2.jpg`

***

`Enter Selection (q for quit):3`

`raspistill -o camera3.jpg`

***

`Enter Selection (q for quit):4`

`raspistill -o camera4.jpg`

***
[[Example 2]]