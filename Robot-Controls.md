# Subsystem Command Functions
## Hatch:
### Static State (Collector in, beak gripped, shooter pistons retracted)
* Button A (While held): Beak release (for human feeder station)
* Button B (While held): Fire shooter --> time delay for XXms --> Beak Release
* Button C (While held): Collector out, intake wheels running, beak released
* Button C (When released): Intake wheels stop, collector up --> time delay from piston sensor in XXms --> Beak grip

## Cargo:
### Static State (Collector in, Shooter in upper position
* Button D (While held): Collector out, intake running --> time delay --> shooter to lower position, shooter wheels intake
* Button D (When released): Shooter wheels stop, intake wheels stop, shooter to upper position --> Look for encoder position of shooter --> intake up
* Button E: Toggle shooter position from upper (cargo ship) to middle (rocket)
* Button F (while held): Run shooter wheels out

## Climber:
### Static state (Gripper closed)
* Button G (toggle): Gripper toggle
* Direction pad: Climber out / in at constant power

# Gamepad Mappings
## Driver Gamepad
* L Joystick Y - Throttle
* R Joystick X - Rotation
* L Bumper - Eject Beak
* L Trigger - Release beak (held)
* R Bumper - Camera Toggle
* R Trigger - Eject cargo
* D Pad up/down - Climber arm up/down
* Button A - Toggle climber piston
## Operator Gamepad
* Button A - Release beak (held, grip when released)
* Button Y - Eject hatch (held, withdraw pistons when released)
* Button ? - Intake hatch (held, arm up and grip when released)

* Button B - Intake cargo (held, arm and intake up when released)
* Button ? - Toggle shooter position (cargo ship <-> rocket)
* R Trigger - Eject cargo
* R Joystick Y - Manually control shooter position

* L Joystick Y -Manually control climber position
* Button ? - Toggle climber piston
## Button Board
* Button 1 - On command, when in range, drive to hatch (and optionally place)
