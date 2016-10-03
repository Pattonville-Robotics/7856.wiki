# Autonomous
For this year's game, all autonomous are named with the form TeamcolorStartingpositionProcesses. So when we are on red team, starting near the corner vortex, and have a process of going to the center (C), then going to the beacons (B), and finally parking on the corner vortex (V), we will have an Autonomous with the name of RedVortexCBV.

Steps to create an autonomous:  
1. Your class must extend LinearOpMode  
2. Declare your fields right below the class declaration  
3. Underneath your fields, type in `runOpMode()` and press enter  
4. Inside the `runOpMode` method, call `initialize()` and `waitForStart()`. You may notice that `initialize()` is not yet defined. We'll fix that in a minute.  
5. Below those calls, write the processes you want the autonomous to do  
6. At the bottom of your class, create a method called `initialize()` that instantiates all the fields you declared at the top of the class.  
7. Before the class definition, register your autonomous with `@Autonomous(name = "Sample Autonomous", group = OpModeGroups.TESTING)`

Sample Autonomous: 
`

@Autonomous(name = "Sample Autonomous", group = OpModeGroups.TESTING)  
public class RedVortexCBV extends LinearOpMode {

    private EncoderDrive drive;

    @Override
    public void runOpMode() throws InterruptedException {
        initialize();
        waitForStart();

        drive.moveFreely(0.7, 0.7);
        drive.moveInches(Direction.FORWARD, 5, 0.7);
        drive.sleep(5000);

        telemetry.addData("TeleOp", "Finished Autonomous");
    }

    public void initialize() {
        drive = new EncoderDrive(hardwareMap, this, new RobotParameters.Builder().driveGearRatio(2).encodersEnabled(true).build());
        telemetry.addData("init", "Initialized");
    }
}`

# Tele-Op
It is only necessary to have one Tele-Op class. The controls should be designed to fit the desires of the designated driver, because ultimately he or she will be driving the robot in a match.

Steps to create a Tele-Op (Many of these steps are the same for autonomous):  
1. Your class must extend LinearOpMode  
2. Declare your fields right below the class declaration  
3. Underneath your fields, type in `runOpMode()` and press enter  
4. Inside the `runOpMode` method, call `initialize()` and `waitForStart()`. You may notice that `initialize()` is not yet defined. We'll fix that in a minute.  
5. Then, right under `waitForStart()`, create a `while(opModeIsActive())` loop, and inside call `doLoop()` and `idle()`. Again, the `doLoop()` method is not defined either.  
6. At the bottom of your class, create a method called `initialize()` that instantiates all the fields you declared at the top of the class.  
7. Below the `initialize()` method, create a `doLoop()` method. This method is responsible for all processes carried out during Tele-Op, which is continuously called in the `while` loop. It should contain all controls for the robot, such as driving and toggles.  

Sample Tele-Op:

        @TeleOp(name = "Sample TeleOp", group = OpModeGroups.TESTING)  // Registers the OpMode
        public class SampleTeleOp extends LinearOpMode {

            // Fields
            private EncoderDrive drive;
            private ToggleableGamePad gamePad1;

            @Override
            public void runOpMode() throws InterruptedException {
                initialize();
                waitForStart();

                while (opModeIsActive()) {      // Runs continuously as long as the opMode is active
                    doLoop();  // Calls the method below that carries out all TeleOp controls
                    idle();
                }
            }

            public void initialize() {
                drive = new EncoderDrive(hardwareMap, this, new RobotParameters.Builder().driveGearRatio(2).encodersEnabled(true).build());
                gamePad1 = new ToggleableGamePad(this.gamepad1);
            }

            public void doLoop() {

                drive.moveFreely(gamepad1.left_stick_y, gamepad1.right_stick_y);   // Joystick y-values control driving
                
                // Add any toggle buttons or other controls here

            }

        }