### Dual 32mm OD Disposable Syringe Pump (2x60ml) 


* [Video: Overview](https://youtu.be/kuCvYYarRLI)
* [Video: Teflon tape wrapped M8 bolt smooths motion](https://youtu.be/XLEW1CirYFk)

<a href="https://raw.githubusercontent.com/wiki/firepick/FirePump/images/SYR32.png"><img 
    src="https://raw.githubusercontent.com/wiki/firepick/FirePump/images/SYR32.png" height=200px></a>

### Function
A [double shaft Nema 17 stepper](http://www.robotdigg.com/product/207/Double+shaft+nema17+stepper+motor)
with a [FLYN17-5 flywheel](https://github.com/firepick/FirePump/blob/master/STL/FLYN17-5.stl)
turns a [H20 GH17](https://github.com/firepick/FireGear/blob/master/H20/STL/GH17.stl) pinion
that drives a [H20 GHI32M8](https://github.com/firepick/FireGear/blob/master/H20/STL/GHI32M8.stl) internal
herringbone gear
at a 17:32 gear ratio. The GHI32M8 gear transfers stepper power to an M8 screw that engages an M8
square nut embedded into a syringe plunger drive clamp made out of two 
[SYR32P syringe plunger clamp half] (https://github.com/firepick/FirePump/blob/master/STL/SYR32P.stl) parts.

The flange of the 32mm OD Medint 60ml syringe body is held in place by snap-in syringe clamp
[SYR32B](https://github.com/firepick/FirePump/blob/master/STL/SYR32B.stl). The Luer lock
tip is held securely by slide-on syringe tip clamp 
[SYR32T](https://github.com/firepick/FirePump/blob/master/STL/SYR32T.stl).

For operator protection, you should also mount the 
[X80CVR gear cover](https://github.com/firepick/FirePump/blob/master/STL/X80CVR.stl)
over the H20 gears, which might otherwise catch and trap hair, clothing or fingers, etc.

### Requires

* 20x60x400mm extrusion with 6mm slots 
* 8x22x7mm 608 skate bearings (2)
* Teflon tape (as used for plumbing) for snug M8 fit within dual bearings
* NEMA17 dual-shaft stepper motor 1.5A (1)
* M8x140mm fully threaded bolt (1)
* M8 square nut (1)
* M8 nut to lock M8 bolt into bearings--snug but not tight (2)
* M8 washer between GHI32M8 and 608 bearing
* M5x10mm screw (6)
* M5x12mm screw (2)
* M5x16mm screw (2)
* M5 extrusion nuts (10)
* M3 set screw (3)
* M3x6mm screw (4)
* M3x20mm screw (3)
* M3 nut (6)
* [FLYN17-5 flywheel](https://github.com/firepick/FireGear/wiki/FLYN17-5)
* [X60N17 stepper mount](https://github.com/firepick/FirePump/blob/master/STL/X60N17.stl)
* [GH17 pinion gear](https://github.com/firepick/FireGear/blob/master/H20/STL/GH17.stl)
* [GHI32 internal herringbone load gear](https://github.com/firepick/FireGear/blob/master/H20/STL/GHI32M8.stl)
* [SYR32P syringe plunger clamp half] (https://github.com/firepick/FirePump/blob/master/STL/SYR32P.stl) (2)
* [SYR32B syringe body clamp](https://github.com/firepick/FirePump/blob/master/STL/SYR32B.stl)
* [SYR32T syringe tip holder](https://github.com/firepick/FirePump/blob/master/STL/SYR32T.stl)

### Lubrication
Lubrication affects pump performance:

* **M8 Screw** apply grease
* **Syringe** since syringes are typically single-use disposable, they will degrade rapidly and become unusably sticky even when lubricated
* **Gears** the gears run fine without lubrication

### Control and Power
Many options exist for control and power. Here's an example of a working combination:

* 12V power
* DRV8824 stepper driver 
* FireStep
* Arduino Due 
* FireMC

Adjust the stepper driver VREF to limit current so that components do not overheat.
In particular, keep steppers below 135F when running or when idle by reducing VREF.

