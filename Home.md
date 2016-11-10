##AXI Host Controller for Embedded Multi-Media Card

###Scope
This RTL design is to develop open hardware SD/eMMC host controller. Speed up the data exchange with memory cards in a low power consumption technology. It creates a basis for a flexible extension of a memory card massive that allows to increase capacity, read/write data rate, reliability and security by using technology like RAID.

###Introduction
This controller has been developed on standard SD and eMMC [specifications](https://github.com/subutai-io/pars/wiki/Reference-list) and integrated with embedded Linux Arasan SDHCI driver.
The controller can be separated to control and user plane. It has two AXI ports to communicate with ARM processor and one SD bus to connect with memory card (figure below). _AXI4_ or as well known as _AXI4_full_ interface is mainly used for transferring data to/from memory card. Controller is a master in AXI4 interface and directly driven by [DMA](https://github.com/subutai-io/pars/wiki/Advanced-DMA). _AXI4_Lite_ protocol cares control transactions to manage controller. Controller is slave in AXI4_Lite interface and PS side writes/reads data to [control registers](https://github.com/subutai-io/pars/wiki/Control-register-map) to manage controller.

![img_1](https://cloud.githubusercontent.com/assets/10692937/17367926/d20e1862-59b3-11e6-9ad5-a097cf89128a.png)

###Content:
  1. [Control register map](https://github.com/subutai-io/pars/wiki/Control-register-map)
  2. [Advanced DMA](https://github.com/subutai-io/pars/wiki/Advanced-DMA)
  3. [Auto CMD23 feature](https://github.com/subutai-io/pars/wiki/Auto-CMD23-feature)
  4. [Reference list](https://github.com/subutai-io/pars/wiki/Reference-list)
  5. [Performance tests](https://github.com/subutai-io/pars/wiki/Performance)
