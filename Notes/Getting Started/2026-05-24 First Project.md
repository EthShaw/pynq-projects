# 2026-05-24
Today I'm going to make a [first attempt at a PYNQ board project](../../project/first-project)
that tests the inputs and outputs of the board. I will be basing my work on
https://fpgalover.com/boards/pynq-z2/90-my-first-project-on-zynq-using-vivado-from-scratch-pynq-z2

I created the project and instead of selecting the part directly, used the
PYNQ-Z2 files to select the PYNQ board as my board.

I created an empty constraints file called `io.xdc` and an empty design file
called `top.v`.

Found this set of tutorials about PYNQ boards informative: [PYNQ: Introduction to Zynq](https://www.youtube.com/watch?v=VlPUKGhRj3c&list=PLjVZA8Z_co6KBmqzyHfzKnJ8LmYd7cU03&index=1)

Created a block design for IP using the "Create Block Design" under the "IP
INTEGRATOR" section on the left.

I added the Zynq processing system and ran block automation.

Started following [PYNQ-Z2 HDMI Usage - 1: TPG Output - Hackster.io](https://www.hackster.io/s91143621027/pynq-z2-hdmi-usage-1-tpg-output-95cbb6)

Under Project Manager I clicked Project Settings and under IP I opened
Repository and added the path to the [Digilent Vivado IP repository](https://github.com/Digilent/vivado-library) that I cloned.

I created the block diagram based on the hackster.io tutorial, but some of the
programming instructions were outdated. I ended up finding this tutorial
and basing some Python code on it: https://androidexperto.com/pynq-z2-hdmi-usage-1-tpg-output/

To get the TPG to output to the HDMI out, I ran the following Python code
from the built-in Jupyter PYNQ notebook:

```Python
from pynq import Overlay
from time import sleep

ol = Overlay("/home/xilinx/first_block_design.bit")

# Common Vitis/Vivado TPG register offsets
CTRL = 0x00
HEIGHT = 0x10
WIDTH = 0x18
BGPAT = 0x20

tpg = ol.v_tpg_0
tpg.write(HEIGHT, 1080)
tpg.write(WIDTH, 1920) 
tpg.write(BGPAT, 0x09) # color bars, depending on TPG version
tpg.write(CTRL, 0x81) # ap_start and auto-restart
```

Sides note: can get list of available IP with `ol.ip_dict.keys()`
