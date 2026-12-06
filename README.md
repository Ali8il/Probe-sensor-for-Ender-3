# Probe-sensor-for-Ender-3



# What is this?
This is an alternative to the BlTouch for the Ender 3 3d printer. It is possible to make it fully by yourself with the right items. You can configure it with Marlin on the Ender 3 with some bed levelling code. This is the cheapest alternative I could come up with
<img width="730" height="645" alt="image" src="https://github.com/user-attachments/assets/556b5492-ea29-4afd-92aa-4a8bfb8f220d" />

# Why?
My friend has an Ender 3 and I also had an Ender 3. Other probe sensors could cost up to 20 USD and I wanted to make one myself before, but didnt have the time. Now that I have one I am sharing it with other people.

# How do I use it? 
Screw it on to the stock print head and configure the Marlin firmware for it. Kinda basic but its designed around it. IMPORTANT: make a small cube for the build plate, when its done, the allen key can click into place permanently using it and leave the hotend to print

# How do the electronics work?
The LDR detects if the flag is moved and sends a signal by lowering its resistance. A constant light source is given via the green led, which the light dependent resistor is most sensitive to. Schematic if anyone is wondering:
<img width="646" height="318" alt="image" src="https://github.com/user-attachments/assets/04f6b511-6e32-43f4-b16e-1b51ffee35ce" />

# How do I build it?
You first print all the necessary files (any filament should work, except TPU for obvious reasons). Then you make the pcb using this guide, if the holes are too small then make the PCB ~150x bigger. https://www.youtube.com/watch?v=PLliKgzKKUI
You can use the pcb schematic with a 3rd party service too! PCB files are in the PCB folder
<img width="601" height="527" alt="image" src="https://github.com/user-attachments/assets/b897f959-bc51-42d9-ae4f-676d18491b32" />

Then assemble the parts according to the assembly. Glue is not suggested for the flag holder or the flag itself, as those should be replaceable. Bend the pins on the PCB if they do not fit The pcb should be glued according to the assembly (can also be melted to it). After that, screw on the top screw and write the Marlin firmware with it using a INPUT_PULLUP declaration.



Also it should look something like this at the end:
