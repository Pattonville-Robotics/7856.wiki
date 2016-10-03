# Autonomous
For this year's game, all autonomous are named with the form TeamcolorStartingpositionProcesses. So when we are on red team, starting near the corner vortex, and have a process of going to the center (C), then going to the beacons (B), and finally parking on the corner vortex (V), we will have an Autonomous with the name of RedVortexCBV.

Steps to create an autonomous:
1. Your class must extend LinearOpMode
2. Declare your fields right below the class declaration
3. Underneath your fields, type in `runOpMode()` and press enter
4. Inside the `runOpMode` method, call `initialize()` and `waitForStart()`. You may notice that `initialize()` is not yet defined. We'll fix that in a minute.
5. Below those calls, write the processes you want the autonomous to do
6. At the bottom of your class, create a method called `initialize()` that instantiates all the fields you declared at the top of the class.

Sample Autonomous:
``