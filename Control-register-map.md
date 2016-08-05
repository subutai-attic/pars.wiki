Table below doesn't list all the control registers that are in SD specification. The controller hasn't registers related to not implemented features in current version, but these registers are commented for future use.

|Standard register name | offset| Width, [bits]| AXI_Slave RTL register name|
---|---|---|---|
|Argument2 |0x00|32|slv_reg0|
|Block size|0x04|16|slv_reg1|
|Block count|0x06|16|slv_reg1|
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
|Clock control|0x2c|16|slv_reg11|
|Timeout control|0x2e|8|slv_reg11|
|Software reset|0x2f|8|slv_reg11|
|Normal Interrupt status|0x30|16|slv_reg12|
|Error Interrupt status|0x32|16|slv_reg12|
|Normal Interrupt status enable|0x34|16|slv_reg13|
|Error Interrupt status enable|0x36|16|slv_reg13|
|Normal Interrupt signal enable|0x38|16|slv_reg14|
|Error Interrupt signal enable|0x3A|16|slv_reg14|
|Capabilities|0x40|32|There no slv_reg|
|ADMA System Address|0x58|32|slv_reg22|
|Host Control version|0xfe|16|There no slv_reg|

> **Argument 2 Register (Offset 000h)**

This register is used with the Auto CMD23 to set a 32-bit block count value to the argument of the CMD23 while executing [Auto CMD23](). If Auto CMD23 is used with ADMA, the full 32-bit block count value can be used. If Auto CMD23 is used without ADMA, the available block count value is limited by the Block Count register. 65535 blocks is the maximum value in this case.