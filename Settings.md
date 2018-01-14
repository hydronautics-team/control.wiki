Setting are held in **JSON**-file (`config.json`). It must be located at "build"-folder, for example "build-Iceberg-Desktop_Qt_5_10_0_MinGW_32bit-Debug". It's usually located next to "control" folder with source code.  
There are 8 objects, representing every [motor](https://github.com/hidronautics/control/wiki/Motors)  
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
  
Stabilization koefficients are held under "stabilization" block. There are 4 child-blocks (depth, pitch, roll, yaw) with parameters shown below (protocol v.3):  
`"stabilization": {`  
`        "depth": {`  
`            "iborders": 0.0,`  
`            "igain": 0.0,`  
`            "k1": 0.0,`  
`            "k2": 0.0,`  
`            "k3": 0.0,`  
`            "k4": 0.0,`  
`            "pgain": 0.0`  
`        }, `  