###Summary
In order to increase the RAID 0 speed, we decided to use hardware raid system. We need to design IP core which will stripe the data across the eMMC host controllers.

###Requirements of HW RAID 0
  1. Needed to initialize the eMMC card through the HW RAID 0 like one single device with big memory
  2. Needed to organize the driver extended CID reading from eMMC cards through data line, due to memory size increase needed to implement some logics where CID will be recalculated
  3. Hw RAID 0 will be constructed inside the eMMC HC, in order to not much increase usage of logic elements
  4. Needed to implement some logics where will be updated super blocks 

### Content:
* State Machine