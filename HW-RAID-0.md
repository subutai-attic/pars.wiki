###Summary
In order to increase the RAID 0 speed, we decided to use hardware raid system. We need to design IP core which will stripe the data across the eMMC host controllers. We are planing to combine 2 eMMC Host Controllers into single one, where DMA's, command line's and data line's will be separate. Due to this we need to manage this 2 HC like single one with control block. One of the HC will be like master and most of the operation will be done by it.

###Requirements of HW RAID 0
  1. Needed to initialize the eMMC card through the HW RAID 0 like one single device with big memory
  2. Needed to organize the driver extended CID reading from eMMC cards through data line, due to memory size increase needed to implement some logics where CID will be recalculated
  3. Hw RAID 0 will be constructed inside the eMMC HC, in order to not much increase usage of logic elements
  4. Needed to implement some logics where will be updated super blocks 

### Content:
* State Machine

### Tasks:
- [ ] Command line response analyse (error giving card identification mostly)
- [ ] Control block (reading block descriptor, addresses for DMA's)
- [ ] Super block Updates