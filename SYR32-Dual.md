### Dual 32mm OD Disposable Syringe Pump (2x60ml) 


### Function
A [double shaft Nema 17 stepper](http://www.robotdigg.com/product/207/Double+shaft+nema17+stepper+motor)
with a [FLYN17-5 flywheel](https://github.com/firepick/FirePump/blob/master/STL/FLYN17-5.stl)
turns a [H20 GH19](https://github.com/firepick/FireGear/blob/master/H20/STL/GH19.stl) pinion
that drives a [H20 GH23M8](https://github.com/firepick/FireGear/blob/master/H20/STL/GH23M8.stl) gear
at a 19:23 gear ratio. The GH23M8 gear transfers stepper power to an M8 screw that engages an M8
square nut embedded into a syringe plunger drive clamp made out of two 
[SYR32P syringe plunger clamp half] (https://github.com/firepick/FirePump/blob/master/STL/SYR32P.stl) parts.

The flange of the 32mm OD Medint 60ml syringe body is held in place by snap-in syringe clamp
[SYR32B](https://github.com/firepick/FirePump/blob/master/STL/SYR32B.stl). The Luer lock
tip is held securely by slide-on syringe tip clamp 
[SYR32T](https://github.com/firepick/FirePump/blob/master/STL/SYR32T.stl).

For operator protection, you should also mount the 
[X80CVR gear cover](https://github.com/firepick/FirePump/blob/master/STL/X80CVR.stl)
over the H20 gears, which might otherwise catch and trap hair, clothing or fingers, etc.

### Lubrication
The gears can be lubricated with mineral or vegetable oil. The syringes are typically single-use
disposable, which normally require no lubrication. However, it is possible to lubricate them
with non-petroleum lubricants (e.g., olive oil) for use with compatible gases (e.g. air).

### Control and Power
Many options exist for control and power. Here's an example of a working combination:

* 12V power
* DRV8824 stepper driver 
* FireStep
* Arduino Due 
* FireMC

Adjust the stepper driver VREF to limit current so that components do not overheat.
In particular, keep steppers below 135F when running or when idle by reducing VREF.

