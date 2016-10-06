Setting are held in **JSON**-file. There are 8 objects, representing every [motor](https://github.com/hidronautics/control/wiki/Motors)  
This is an example of one of this objects:  
`{`  
`"code": "VL",`  
`"enabled": true,`  
`"inverse": false,`  
`"slot": 3,`  
`"k_backward": 1.0,`  
`"k_forward": 1.0`  
`}`  
_"code"_ - code of the [motor](https://github.com/hidronautics/control/wiki/Motors)  
_"enabled"_ - state of the motor (true/false)  
_"inverse"_ - is motor connected inverse (true/false)  
_"slot"_ - position of motor data in the message to onboard controller (0-7 inclusively)  
_"k_backward"_ - speed coefficient for reverse rotation of the [motor](https://github.com/hidronautics/control/wiki/Motors) in "code" position (double from 0.0 to 1.0)  
_"k_forward"_ - speed coefficient for straight rotation of the [motor](https://github.com/hidronautics/control/wiki/Motors) in "code" position (double from 0.0 to 1.0)  