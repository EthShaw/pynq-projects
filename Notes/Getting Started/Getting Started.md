Time to get started using my nearly infinite (read: somewhat limited) knowledge of FPGAs!

[A PYNQ-Z2 Guide for Absolute Dummies — Part I: Getting Started with PYNQ | Medium](https://blog.umer-farooq.com/a-pynq-z2-guide-for-absolute-dummies-part-i-fun-with-leds-and-switches-47dd76abf9a9)

**Board must be connected to a valid Ethernet link to keep the 125MHz clock from resetting every 2 seconds because that clock comes from the Ethernet.**

Default IP of device is 192.168.2.99.

Make sure the two jumpers (highlighted in blue below) are in the correct positions for USB power and SD Card loading:
![[PYNQ Jumper Setup Diagram.webp]]

Some other potentially useful articles:
* [Add Pynq-Z2 board to Vivado - element14 Community](https://community.element14.com/technologies/fpga-group/b/blog/posts/add-pynq-z2-board-to-vivado)
* [My first project on Zynq using Vivado from Scratch - PYNQ-Z2 - FPGA lover](https://fpgalover.com/boards/pynq-z2/90-my-first-project-on-zynq-using-vivado-from-scratch-pynq-z2)

**To add PYNQ board files to Vivado:**

UPDATE: You can also just hit "Refresh" on the Vivado board list page
and the PYNQ-Z2 should show up. Notes on importing from files left below
for posterity.

1. Put the PYNQ board files somewhere on your disk (in this case I have them in `<repo root>/pynq-z2-board-files`).
2. Edit `%APPDATA%/Xilinx/Vivado/init.tcl` (path different on non-Windows systems). Create it if it doesn't exist. Add the following line:
```tcl
set_param board.repoPaths [list "full/path/to/pynq/board/files/A.0]
```
3. Restart Vivado

When you're creating a new project and get to the page for selecting your part or board, the pynq-z2 should show up in the boards list.
