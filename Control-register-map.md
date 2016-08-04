The Host Driver needs to determine the base address of the register set by a Host System specific method

|Spec. register name | offset| Width, [bits]| AXI_Slave RTL register name|
---|---|---|---|
|Argument2 |0x00|32|slv_reg0|
|Block size|0x04|16|slv_reg1|
|BLock count|0x06|16|slv_reg1|
|Argument1|0x08|32|slv_reg2|
|Transfer mode|0x0c|16|slv_reg3|
|Command|0x0e|16|slv_reg3|
|Response0|0x10|32|There no slv_reg|
|Response1|0x14|32|There no slv_reg|
|Response2|0x18|32|There no slv_reg|
|Response3|0x1c|32|There no slv_reg|
|Present State|0x24|32|slv_reg9|
|Host control1|0x28|8|slv_reg10|
|Power control|0x29|8|slv_reg10|
|Block gap control|0x2A|8|slv_reg10|
|Wakeup control|0x2B|8|slv_reg10|


something somewhere