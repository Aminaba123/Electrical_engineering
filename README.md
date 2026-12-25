# Electrical_engineering


I keep adding new materical.


# Plant technician to controls and instrumentation: North American workbook

## YouTube 

https://www.youtube.com/watch?v=an4W_FCx97c&list=PLROjU11IhFtwQ2XSh_0dv68KvKScun3GC

https://www.youtube.com/@PLCSKILLS/videos

https://www.udemy.com/course/electrical-equipment-maintenance-testing-troubleshooting/?couponCode=PMNVD2025


## Udemy

https://www.udemy.com/course/complete-plc-programming/

https://www.udemy.com/course/complete-plant-design-with-plc-hmi-and-field-devices/?couponCode=PMNVD2025

https://www.udemy.com/course/industrial-electrical-automation-1-hardwired-logic/?couponCode=PMNVD2025

https://www.udemy.com/course/ladder-logic-plc-programming-for-beginners/

https://www.udemy.com/course/mastering-industrial-instrumentation-and-process-control/?couponCode=PMNVD2025

Below is the roadmap from Claude

https://ibiblio.org/kuphaldt/socratic/sinst/index.html

https://openoregon.pressbooks.pub/motorcontrols/part/lesson-5/

https://docs.factoryio.com/tutorials/allen-bradley/sample-micrologix/

https://nkgowda13.github.io/portfolio/DetailedProjects/Sorting/box_sorting.html

https://plcprogramming.io/blog

https://www.udemy.com/course/plc-programming-from-scratch/?couponCode=PMNVD2025

## Four levels from technician to controls

Work through the levels in order: each one uses the skills of the level before it.

| Level | Typical job titles | You can do this alone | Proof for employers |
| --- | --- | --- | --- |
| 1. Electrical | Electromechanical or maintenance technician | Find why a motor will not run | 5 solved fault reports, one motor schematic |
| 2. Instrumentation | Instrumentation and control technician | Calibrate and troubleshoot a 4–20 mA loop | Calibration records, one loop drawing |
| 3. PLC and controls | Controls or automation technician | Find a stopped sequence online and fix it safely | Lift station project with test sheet |
| 4. Integration | Controls or robotics specialist | Connect a robot, PLC, HMI and safety system | Robot cell project with video |

The cases are realistic training scenarios written for this workbook, not records from a named plant. The readings are chosen to be consistent with the fault.

**Weekly routine, about 10 hours**

1. Watch or read one topic: 2 hours.
2. Solve one case before opening its answer: 2 hours.
3. Build part of a project: 5 hours.
4. Answer five questions aloud, as in an interview: 1 hour.

## North American ground rules

Do not test live equipment alone while you are learning. Practise at 24 V DC, in simulation, or in a supervised lab.

| Topic | Canada | United States |
| --- | --- | --- |
| Common plant power | 600Y/347 V, also 480 V and 208Y/120 V | 480Y/277 V, also 208Y/120 V |
| Common control power | 120 V AC and 24 V DC | 120 V AC and 24 V DC |
| Installation code | Canadian Electrical Code, CSA C22.1 | National Electrical Code, NFPA 70 |
| Electrical work safety | [CSA Z462:24](https://webstore.ansi.org/standards/csa/csaz4622024) | NFPA 70E |
| Lockout | [CSA Z460:20](https://webstore.ansi.org/standards/csa/CSAZ4602020) | [OSHA 1910.147](https://www.osha.gov/laws-regs/regulations/standardnumber/1910/1910.147) |
| Industrial robots | [CSA Z434:26](https://webstore.ansi.org/standards/csa/CSAZ4342026) | ANSI/A3 R15.06-2025 |

**Lockout sequence.** The site’s written procedure always comes first.

1. Tell the people affected and stop the machine normally.
2. Isolate every energy source: electrical, air, hydraulic, gravity, spring and heat.
3. Apply your own lock and tag. Keep your own key.
4. Release stored energy: bleed air, block loads, and wait for the drive’s DC bus to discharge.
5. Try to start the machine, then return the control to off.
6. Check your tester on a known live source, test for absence of voltage, then check the tester again. Z462:24 requires this verification at each point of work.

**Licensing in Quebec.** Trade certification is [compulsory for industrial electricians](https://www.jobbank.gc.ca/marketreport/requirements/16889/QC). It usually needs a four- or five-year apprenticeship, or more than five years in the trade plus some courses. [Instrumentation technician certification](https://ns.jobbank.gc.ca/marketreport/requirements/22631/22446) is voluntary in the other provinces and is not offered in Quebec. Ask each employer which tasks need a certificate.

## The troubleshooting method

Measure before you replace anything, and test the middle of the circuit first so each reading removes about half of the possible causes.

1. **Make it safe.** Look for people, stored energy and motion that could restart.
2. **Ask the operator.** What happened, when, and what changed?
3. **See the fault yourself.** Read the HMI alarm, drive code and I/O lights before resetting.
4. **Decide what should happen.** Use the schematic and the PLC logic.
5. **Split the circuit in half.** Test at the PLC input or output, a terminal strip or a fuse.
6. **Prove the cause.** Explain every reading, not just one of them.
7. **Fix, test and record.** Run several cycles, then write what will stop it happening again.

**Fault report to copy for each case**

| Field | What to write |
| --- | --- |
| Symptom | What the operator saw, with the alarm text |
| Safety | Lockout used, or why live testing was needed and who authorized it |
| Readings | Test points, expected value, actual value |
| Root cause | The failed part and why it failed |
| Repair | Part, setting or wire changed |
| Proof | Test run and number of good cycles |
| Prevention | Inspection, spare part, alarm or design change |

## Level 1: electrical technician cases

Write your own diagnosis before opening each answer.

### Case 1.1: The conveyor starter will not pull in

A distribution centre has a 480 V, 5 hp conveyor with a 120 V AC control circuit. The control order is X1, fuse, Stop, Start with seal-in contact, coil, overload contact, X2. Nothing happens when Start is pressed.

| Test while Start is held | Reading |
| --- | --- |
| X1 to X2 | 121 V |
| Coil’s left terminal to X2 | 121 V |
| Across the coil | 0 V |
| Across the overload contact | 121 V |

- Show diagnosis for case 1.1

  The overload contact is open. An open contact in a series circuit has the full source voltage across it. The fuse, Stop and Start are good because 121 V reaches the coil.

  Do not just press reset. Lock out, turn the conveyor by hand, and compare motor current on all three phases with the nameplate. A seized roller bearing is a likely cause here.

  **Prevention:** add bearing checks and record running current each quarter.

### Case 1.2: The motor hums but does not turn

A 600 V pump motor hums for a few seconds, then the overload trips. Under load, the three fuses measure 0.1 V, 0.1 V and 340 V from top to bottom.

- Show diagnosis for case 1.2

  The third fuse is open, so the motor is single-phasing. A good fuse has almost no voltage across it. A blown fuse can show a large voltage across it.

  Measuring only phase to phase below the fuses can mislead you, because voltage can feed back through the motor windings.

  Find out why it blew: check the motor’s insulation, cable and contactor before fitting a new fuse of the correct type and rating.

### Case 1.3: The drive trips only when stopping

A PowerFlex 525 runs a large fan at 480 V. It shows F005 each time the fan slows down. Someone recently changed the deceleration time from 30 s to 5 s.

- Show diagnosis for case 1.3

  [F005 is overvoltage](https://manualslib.com/manual/1225268/Allen-Bradley-Powerflex-525.html?page=135) on the DC bus. The heavy fan acts as a generator while it slows, and pushes energy back into the drive.

  Restore a longer deceleration time, or let it coast if the process and safety review allow it. If it must stop quickly, size a braking resistor. Also check that the supply voltage is not high.

  **Prevention:** save drive parameters and record who changes them.

### Case 1.4: A 24 V fuse blows at the same machine step

A packaging machine blows a 2 A control fuse every time output O:7 turns on. O:7 feeds a clamp solenoid through a moving cable track.

- Show diagnosis for case 1.4

  The timing points to the O:7 branch. Lock out, disconnect the solenoid wire at the terminal strip, and test the cable for a short to 0 V and to ground while bending it.

  If the cable is good, compare the coil’s resistance with a matching spare. Repair the cable with a flex-rated type and correct its bend radius. Never fit a larger fuse.

### Case 1.5: The drive reports a ground fault after washdown

A food plant motor trips on ground fault each morning after cleaning. With the motor leads disconnected from the drive, insulation resistance to ground is 0.2 MΩ.

- Show diagnosis for case 1.5

  Moisture in the motor, cable or junction box is likely. Separate the cable from the motor and test each one to find the wet part. A common minimum for low-voltage motors is 5 MΩ, but follow the motor maker and site rule.

  **Always disconnect the drive before using an insulation tester.** Its high test voltage can destroy the drive.

  **Prevention:** use the right enclosure rating, glands and drip loops.

## Level 2: instrumentation technician cases

Tell operations before touching a loop, and put the controller in manual. Alarms and shutdowns connected to that loop may act.

The formula to know for a linear 4–20 mA signal:

```latex
PV = LRV + \frac{I - 4}{16} \times (URV - LRV)
```

LRV and URV are the low and high ends of the range. On a 0–100 psi transmitter, 12 mA is 50 psi.

### Case 2.1: The tank level shows −25%

A water plant’s level transmitter has a 0–10 ft range. The HMI suddenly shows −25%. The loop supply is 24.2 V, and the meter in series reads 0 mA.

- Show diagnosis for case 2.1

  Zero current scales to (0 − 4) ÷ 16 = −25%, so the loop is open. The tank is not necessarily empty.

  Check voltage along the loop. If 24 V reaches one side of a terminal and not the other, that is the open point. Check fused terminals, wires cut during recent work and the transmitter connector.

  **Prevention:** alarm a bad signal below about 3.6 mA, and never let it look like a real level.

### Case 2.2: The pressure reads low everywhere

A 0–100 psi steam transmitter gives these as-found results against a calibrated reference.

| Applied pressure | Expected | As found |
| --- | --- | --- |
| 0 psi | 4.00 mA | 3.52 mA |
| 50 psi | 12.00 mA | 11.52 mA |
| 100 psi | 20.00 mA | 19.52 mA |

- Show diagnosis for case 2.2

  The error is −0.48 mA at every point, which is −3% of span or −3 psi. An equal error at every point is a zero shift. A span error would grow with pressure.

  Isolate and vent the transmitter by the site procedure, do a zero trim, then repeat all points up and down. Record as-found and as-left values.

  On a steam line, also check the condensate in the impulse line. Its weight adds a fixed pressure that must be allowed for.

### Case 2.3: The oven gets hotter and the display goes down

A type K thermocouple was replaced on a bakery oven. The reading falls as the oven heats.

- Show diagnosis for case 2.3

  The thermocouple is connected backwards. In North American ANSI colours, **red is the negative wire** on a thermocouple. For type K, yellow is positive.

  Stop heating until the reading is proven, because the controller may keep adding heat. Correct the polarity, confirm type K extension wire is used all the way, and check the independent high-limit.

### Case 2.4: The flow swings up and down

A flow loop cycles every 40 seconds. In manual, with a fixed output, the flow becomes steady. In automatic, the output ramps slowly while the flow jumps in steps.

- Show diagnosis for case 2.4

  The loop itself makes the cycle, because it stops in manual. A slow output ramp with step changes in flow suggests a sticking control valve.

  With approval, move the output in small 0.5% to 1% steps in manual and watch when the valve moves. Check packing friction, air supply and the positioner before changing the PID tuning.

### Case 2.5: Half flow displays as 71%

A differential pressure flowmeter was replaced. The true flow is 50%, but the HMI shows about 71%. The transmitter output is 12 mA.

- Show diagnosis for case 2.5

  Flow follows the square root of differential pressure. At 50% flow, the differential pressure is 25%. The new transmitter already takes the square root and correctly sends 50%, or 12 mA.

  The PLC then takes it again: √0.50 = 0.71. Use square root extraction in one place only and write that on the loop drawing.

### Case 2.6: The signal jumps when a drive starts

A 4–20 mA signal is steady until a nearby drive runs, then it moves by ±4%. The signal cable shares a tray with the motor cable, and its shield is grounded at both ends.

- Show diagnosis for case 2.6

  Electrical noise from the drive is entering the signal, and the two shield grounds may add a ground loop. Compare the reading with the drive stopped and running to prove it.

  Move the signal cable away from motor cable, use shielded twisted pair, and ground its shield at one end, usually the panel. Check the motor cable’s own shield and grounding too. A software filter should not be the first repair.

## Level 3: PLC and controls cases

Before going online, confirm the right controller, save a backup, and look for active forces. An online edit or a force can move a machine.

### Case 3.1: The output light is on but the valve does not move

The PLC output LED for a clamp valve is on. The output terminal measures 24 V DC. At the solenoid connector, the voltage is 0 V.

- Show diagnosis for case 3.1

  The program and output card are doing their job. The fault is between the panel and the solenoid.

  Measure at the field junction box to split the cable run. Check both the 24 V wire and the 0 V return, because a broken return also stops the valve. If 24 V does reach the coil, check the coil, then the air supply and the valve itself.

### Case 3.2: The machine stops at step 40 with no alarm

A filler stops about twice a shift. The sequence stays at step 40, “clamp closed”. The clamp is closed, but its proximity sensor’s input is off. Tapping the sensor bracket turns it on.

- Show diagnosis for case 3.2

  Step 40 is waiting for a sensor that is loose or too far from its target. Lock out, reset the gap to the sensor’s specification, and tighten the bracket.

  The missing alarm is a second problem. Add a timer to each step so the HMI can say “Step 40: clamp closed sensor not made after 3 s”.

  **Do not force the input to keep production running.** The PLC would believe the clamp is closed when it is open.

### Case 3.3: A remote I/O rack drops off the network

Studio 5000 shows module fault 16#0204 on a remote rack after a new camera was installed. The rack’s power is good, and ping replies come and go.

- Show diagnosis for case 3.3

  Code 16#0204 is a connection request timeout. The timing makes a duplicate IP address the first suspect.

  Disconnect the camera and ping again. If the address still replies with the rack also unplugged, a third device is using it. Compare MAC addresses in the switch or ARP table.

  Give the camera a free address and update the IP list. If there is no duplicate, check the cable, switch port errors and connectors.

### Case 3.4: The controller faults on a new recipe

A CompactLogix goes to major fault, type 4, code 20, when an operator chooses recipe 21. The recipe array is Recipe\[20\].

- Show diagnosis for case 3.4

  The array index is out of range. Recipe\[20\] has elements 0 to 19, so both 20 and 21 are invalid.

  Check the number before using it, reject a bad entry on the HMI and keep the last valid recipe. Clear the fault only after checking that the machine is safe to restart.

### Case 3.5: A motor output ignores its manual button

Pressing Manual makes the first rung true, but the motor stays off. The cross-reference shows two OTE instructions for Motor\_Run.

- Show diagnosis for case 3.5

  The later rung overwrites the first one in the same scan. The last OTE wins.

  Make two internal bits, Auto\_Request and Manual\_Request. Then use one output rung that combines them with the mode, permissives and faults.

## Level 4: robot cell cases

Only trained people enter a robot cell. Lock it out, or use the approved manual reduced-speed procedure with the enabling device in your hand.

### Case 4.1: The robot and PLC wait for each other

A palletizer stops in automatic with no robot fault. The PLC sends command 1. The robot’s command echo is 0.

- Show diagnosis for case 4.1

  The robot has not accepted the command. Check in this order: motors on, program running in automatic, the robot at its “wait for command” line, then the group input value on the pendant.

  If the robot sees 0 while the PLC sends 1, check the network and the I/O mapping. A byte or bit offset is common after a configuration change.

  Add a handshake timeout that names the missing signal.

### Case 4.2: The gripper drops one box in fifty

Vacuum is −60 kPa at pickup and falls to −35 kPa during the fast turn. The boxes are dustier than usual.

- Show diagnosis for case 4.2

  The grip is leaking under acceleration. Check the cups, filter, tubing and box surface, then compare vacuum with a clean box.

  Repair the leak first. Then review the vacuum threshold, acceleration and payload data.

  **Recovery:** detect the loss, stop in a controlled way, keep people out, and make the operator confirm that the dropped box is removed. The robot must not simply continue its count.

### Case 4.3: Every pick is off by the same distance after a crash

An ABB robot hit a fixture. All positions are now 4 mm off in the same tool direction.

- Show diagnosis for case 4.3

  A constant offset in the tool direction suggests a bent gripper or moved tool. Do not re-teach every point.

  Inspect the tool and mounting, then check the tool centre point against a fixed pointer. Check the axis synchronization marks too. If the marks do not line up, a trained person must follow ABB’s calibration procedure.

  Repair or redefine the tool, then prove the path at reduced speed.

### Case 4.4: The guard door stops the cell at random

The dual-channel door switch reports a discrepancy. Channel A opens and closes correctly. Channel B sometimes changes 0.8 s late.

- Show diagnosis for case 4.4

  The safety controller is correctly rejecting two channels that disagree. Check door alignment, the switch, and channel B’s wiring and terminals.

  Replace the faulty part with an approved equivalent and repeat the safety validation. **Never jumper the channel or lengthen the discrepancy time to hide the fault.**

## End-to-end projects

Build these three in order; together they cover pumps, instruments, data and robots. I checked the lift station and handshake logic in a Python simulation. The Structured Text, RAPID and SQL below have not been compiled, so expect small fixes in your software.

### Project A: municipal lift station with two pumps

**Real use:** cities pump wastewater from a wet well. One pump normally runs, the second helps at high level, and the pumps alternate to share wear.

**Client requirements**

- Level range is 0–10 ft on 4–20 mA.
- The lead pump starts at 6 ft, the lag pump at 8 ft, and both stop at 2 ft.
- The lead pump changes after each cycle.
- If one pump fails, the other takes over.
- If the transmitter fails, two float switches control the pumps.

| Tag | Signal | Meaning |
| --- | --- | --- |
| rMA | Analog input | Level signal, mA |
| bHighFloat | Digital input | TRUE at high level |
| bLowFloat | Digital input | TRUE while the low float is wet |
| bP1Auto, bP2Auto | Digital inputs | Selector in Auto and overload healthy |
| bP1Running, bP2Running | Digital inputs | Starter auxiliary contact |
| bReset | Digital input | Fault reset |
| bPump1, bPump2 | Digital outputs | Starter commands |
| bAlarm | Digital output | Alarm light and remote alarm |

```iecst
PROGRAM LiftStation
VAR_INPUT
    rMA : REAL;
    bHighFloat, bLowFloat, bReset : BOOL;
    bP1Auto, bP2Auto, bP1Running, bP2Running : BOOL;
END_VAR
VAR_OUTPUT
    bPump1, bPump2, bAlarm : BOOL;
END_VAR
VAR
    rLevel : REAL;
    bBad, bLead, bLag, bReady1, bReady2, bFail1, bFail2 : BOOL;
    nLead : INT := 1;
    tFail1, tFail2 : TON;
    fCycle : F_TRIG;
END_VAR

// 1. Scale the level and detect a bad signal
rLevel := (rMA - 4.0) * 10.0 / 16.0;
bBad := (rMA < 3.6) OR (rMA > 21.0);

// 2. A pump that does not confirm running within 5 s has failed
tFail1(IN := bPump1 AND NOT bP1Running, PT := T#5S);
tFail2(IN := bPump2 AND NOT bP2Running, PT := T#5S);
IF tFail1.Q THEN bFail1 := TRUE; END_IF
IF tFail2.Q THEN bFail2 := TRUE; END_IF
IF bReset THEN bFail1 := FALSE; bFail2 := FALSE; END_IF
bReady1 := bP1Auto AND NOT bFail1;
bReady2 := bP2Auto AND NOT bFail2;

// 3. Decide how many pumps are needed
IF bBad THEN
    IF bHighFloat THEN bLead := TRUE; bLag := TRUE; END_IF
    IF NOT bLowFloat THEN bLead := FALSE; bLag := FALSE; END_IF
ELSE
    IF rLevel >= 6.0 THEN bLead := TRUE; END_IF
    IF rLevel >= 8.0 THEN bLag := TRUE; END_IF
    IF rLevel <= 2.0 THEN bLead := FALSE; bLag := FALSE; END_IF
END_IF

// 4. Change the lead pump at the end of each cycle
fCycle(CLK := bLead);
IF fCycle.Q THEN nLead := 3 - nLead; END_IF

// 5. Outputs and alarm
bPump1 := bReady1 AND ((bLead AND ((nLead = 1) OR NOT bReady2)) OR bLag);
bPump2 := bReady2 AND ((bLead AND ((nLead = 2) OR NOT bReady1)) OR bLag);
bAlarm := bBad OR bHighFloat OR (rLevel >= 9.0) OR bFail1 OR bFail2;
```

**Acceptance test**

- [ ] At 6 ft, only the lead pump starts.
- [ ] At 8 ft, both pumps run, and they stay on at 4 ft.
- [ ] At 2 ft, both stop. The other pump leads the next cycle.
- [ ] With the running signal removed, the second pump takes over after 5 s.
- [ ] At 0 mA, the alarm turns on and the floats control both pumps.

**Hand over:** P&ID sketch, motor schematic, I/O list, program, HMI screen, completed test sheet and a two-minute video.

Wet wells can hold deadly gas and explosive atmospheres. Never enter one for practice; this project is for simulation or a bench model.

### Project B: chiller data and downtime report

**Real use:** a food plant needs glycol at 28°F. Production wants to know which faults cost the most time.

1. Simulate the glycol temperature, one compressor and one pump in your PLC.
2. Start the compressor at 30°F and stop it at 26°F. Add a minimum off time of 5 minutes to protect it.
3. Allow the compressor only with proven glycol flow and healthy pressure switches.
4. Alarm at 34°F after 2 minutes, so a short disturbance does not alarm.
5. Store each fault’s start and end time in Microsoft SQL Server.
6. Rank the top five causes and recommend one repair.

```sql
CREATE TABLE FaultLog (
    FaultID   INT IDENTITY PRIMARY KEY,
    Machine   NVARCHAR(50) NOT NULL,
    FaultName NVARCHAR(100) NOT NULL,
    StartTime DATETIME2 NOT NULL,
    EndTime   DATETIME2 NULL
);

SELECT TOP (5) FaultName,
       COUNT(*) AS Stops,
       SUM(DATEDIFF(SECOND, StartTime, EndTime)) / 60.0 AS DownMinutes
FROM FaultLog
WHERE EndTime IS NOT NULL
  AND StartTime >= DATEADD(DAY, -7, SYSDATETIME())
GROUP BY FaultName
ORDER BY DownMinutes DESC;
```

**Acceptance test**

- [ ] A flow loss stops the compressor.
- [ ] A quick stop and start respects the 5-minute off time.
- [ ] Ten test faults appear once each, with correct times.
- [ ] A database failure does not stop the chiller control.

**Hand over:** alarm list, trend screen, database script and a one-page recommendation.

### Project C: robot palletizing cell

**Real use:** a robot takes cases from a conveyor and stacks them. The PLC manages the cell, and the robot manages its own movement.

1. Draw the cell: conveyor, robot, pallet, fence, door and operator station.
2. Do a risk assessment with a qualified reviewer before choosing safeguards.
3. Build the I/O list and the handshake below.
4. Create the pick and place path in RobotStudio.
5. Add an HMI with mode, case count, current step and clear alarms.
6. Test dropped cases, a full pallet, a lost network and an open door.

| Signal | Direction | Meaning |
| --- | --- | --- |
| nCmd | PLC to robot | 0 = none, 1 = pick and place |
| nEcho | Robot to PLC | Command the robot received |
| bExecute | PLC to robot | Permission to do the command |
| bDone | Robot to PLC | Command complete |

```iecst
// PLC side. nLast : INT; tStep : TON;
tStep(IN := (nState = nLast) AND (nState > 0) AND (nState < 100), PT := T#15S);
nLast := nState;
IF tStep.Q THEN nState := 100; END_IF

CASE nState OF
    0:   IF bRobotReady AND bCasePresent THEN nCmd := 1; nState := 10; END_IF
    10:  IF nEcho = nCmd THEN bExecute := TRUE; nState := 20; END_IF
    20:  IF bDone THEN bExecute := FALSE; nCmd := 0; nState := 30; END_IF
    30:  IF NOT bDone AND (nEcho = 0) THEN nState := 0; END_IF
    100: bExecute := FALSE; nCmd := 0;
         IF bReset AND NOT bDone AND (nEcho = 0) THEN nState := 0; END_IF
END_CASE
```

```text
! Robot side, ABB RAPID
PROC main()
    VAR num nCmd;
    WHILE TRUE DO
        WaitUntil GInput(giCmd) <> 0;
        nCmd := GInput(giCmd);
        SetGO goEcho, nCmd;
        WaitDI diExecute, 1;
        TEST nCmd
        CASE 1:
            rPickAndPlace;
        ENDTEST
        SetDO doDone, 1;
        WaitDI diExecute, 0;
        SetGO goEcho, 0;
        SetDO doDone, 0;
    ENDWHILE
ENDPROC
```

Set the 15 s timeout longer than your slowest normal cycle. After a timeout, the robot program also needs a recovery routine before the PLC can reset. Write that routine as your main challenge. The handshake is not a safety function: the door and emergency stop need safety-rated hardware.

**Hand over:** layout, risk assessment, I/O list, both programs, test sheet, recovery instructions and a video showing three faults being recovered.

## Question bank

Answer aloud in under one minute, then open the answer. These 36 questions were written for practice and are not copied from any employer or certification exam.

### Electrical

- 1\. How do you prove a circuit is de-energized?

  Isolate and lock it out. Check the tester on a known live source, test every conductor to each other and to ground, then check the tester again.
- 2\. What does a seal-in contact do?

  It keeps the starter coil energized after Start is released. If power is lost, the motor does not restart by itself.
- 3\. Why is a Stop button normally closed?

  A broken wire or loose terminal then stops the machine, instead of leaving it impossible to stop.
- 4\. What is the difference between a fuse and an overload relay?

  A fuse or breaker clears short circuits quickly. An overload protects the motor from moderate overcurrent that lasts long enough to overheat it.
- 5\. A closed contact has 120 V across it. What does that mean?

  It is actually open or has very high resistance. A good closed contact has almost no voltage across it.
- 6\. How do you reverse a three-phase motor?

  Lock out and swap any two motor phases. Confirm that reverse rotation will not damage the machine.
- 7\. What causes phase current imbalance?

  Uneven supply voltage, a poor connection, a failing contactor pole or a winding fault. Measure voltage balance first.
- 8\. Why wait after turning off a drive?

  Its DC bus capacitors stay charged. Wait the time given in the manual, then measure the bus.
- 9\. A breaker trips immediately on reset. What next?

  Do not keep resetting it. Lock out, separate the load from the cable, and test for a short or ground fault.

### Instrumentation

- 10\. Why use 4 mA for zero instead of 0 mA?

  It separates a real zero from a broken wire, and it can power a two-wire transmitter.
- 11\. A 0–200 psi transmitter sends 8 mA. What is the pressure?

  (8 − 4) ÷ 16 = 25%. The pressure is 50 psi.
- 12\. How do you measure loop current?

  Put the meter in series, or use a mA clamp or test terminals. Warn operations first, because opening the loop drops the signal to 0 mA.
- 13\. What is the difference between zero and span error?

  A zero error is equal at every point. A span error grows across the range.
- 14\. What do as-found and as-left mean?

  As-found is the result before adjustment. As-left is the result after. The first shows whether past production may have been affected.
- 15\. RTD or thermocouple?

  An RTD is usually more accurate and stable at moderate temperatures. A thermocouple covers higher temperatures and is tougher and faster.
- 16\. Why use a three-wire RTD?

  The third wire lets the input card compensate for lead resistance, if the leads are matched.
- 17\. What do P, I and D do?

  P reacts to the present error, I removes the error that remains over time, and D reacts to how quickly it is changing.
- 18\. What is a fail-closed valve?

  It closes when it loses air or signal. The safe position depends on the process: fuel often fails closed, and cooling water often fails open.

### PLC and controls

- 19\. What happens in a PLC scan?

  The basic idea is to read inputs, run logic and update outputs, repeatedly. In Logix controllers, I/O updates separately from the program scan, so important inputs are often copied to internal tags first.
- 20\. What is the difference between XIC and XIO?

  XIC is true when the bit is 1. XIO is true when the bit is 0. They check the bit, not the type of field contact.
- 21\. TON or TOF?

  TON delays turning on. TOF delays turning off, for example to keep a cooling fan running.
- 22\. What are the risks of a latch instruction?

  The bit can stay on after a mode change or power cycle. A forgotten unlatch can cause unexpected movement.
- 23\. Why use a state machine?

  Only one step is active, so the program shows exactly what it is waiting for. It also makes timeouts and recovery easier.
- 24\. What is an AOI?

  An Add-On Instruction is reusable Rockwell logic with its own parameters. A good use is identical motor control across a plant.
- 25\. PNP or NPN sensor?

  A PNP sensor switches positive voltage to the input. An NPN sensor switches the input to 0 V. The input card must match.
- 26\. How do you make an online edit safely?

  Get approval, back up, check the machine’s state, edit one small thing, test it and have a way to undo it. Then save and document the new version.
- 27\. How do you troubleshoot EtherNet/IP I/O?

  Read the module fault, then check power, link lights, IP address, duplicate addresses, switch port errors and module configuration.

### Robots, safety and projects

- 28\. What is a TCP on a robot?

  The tool centre point is the working point of the tool. If it is wrong, movements and rotations around the part are wrong.
- 29\. MoveJ or MoveL in RAPID?

  MoveJ is a joint movement and its path is not a straight line. MoveL moves the TCP in a straight line, which suits approaching a part.
- 30\. What is a work object?

  It is a coordinate system attached to a fixture or pallet. If the pallet moves, you update one frame instead of every point.
- 31\. Emergency stop or guard interlock?

  An emergency stop is a backup used by a person. An interlock works automatically when someone opens a guard. An emergency stop does not replace guarding or lockout.
- 32\. What is a Performance Level?

  ISO 13849-1 rates safety functions from PL a to PL e. The risk assessment sets the required level, and the design must reach it.
- 33\. What is the difference between FAT and SAT?

  A factory acceptance test is done before shipping. A site acceptance test proves the installed system with the real utilities and product.

### Interview stories

- 34\. Tell me about a hard fault you solved.

  Use four parts: symptom, readings, root cause and prevention. While learning, say honestly that it was a lab or simulation, for example case 2.5.
- 35\. Production tells you to bypass a guard. What do you say?

  “I can’t bypass it, because someone could be hurt. I’ll make the machine safe, diagnose the switch now and bring in the supervisor and safety team.”
- 36\. You do not know the machine. How do you start?

  Make it safe, speak to the operator, read the alarm and drawings, compare with the last backup, and split the problem in half. Ask for help early if it involves unfamiliar energy or safety systems.

## Videos, books and tools

Start with one resource per level. I checked what each page says it covers, but did not watch the videos.

| Level | Resource | Type | Use it for |
| --- | --- | --- | --- |
| 1 | [EC&M Tech Talk: motor starters](https://www.ecmweb.com/maintenance-repair-operations/motors/article/21168728/ecm-tech-talk-episode-3-getting-started-on-motor-starters) | Video | Starter parts, coil and contact checks; case 1.1 |
| 1 | [Troubleshooting Motors and Controls](https://openoregon.pressbooks.pub/motorcontrols/chapter/motor-controls-introduction/) | Open book with video list | Relays, overloads, 2- and 3-wire starters |
| 1 | [Basic Motor Control, BCcampus](https://opentextbc.ca/basicmotorcontrol/chapter/common-issues/) | Canadian open textbook | Motor circuits and finding faults |
| 2 | [Beamex and ISA: HART pressure transmitter](https://blog.beamex.com/how-to-calibrate-hart-pressure-transmitters) | Video | Calibration and trim; case 2.2 |
| 2 | [Fluke: bench calibration](https://fluke.com/en/learn/blog/calibration/pressure-transmitter-calibration-bench) | Video with transcript | Connecting and testing a transmitter |
| 2 | [Socratic Instrumentation, Tony Kuphaldt](https://ibiblio.org/kuphaldt/socratic/sinst/index.html) | Free textbook and worksheets | Main reference for loops, valves and PID |
| 3 | [Factory I/O with CODESYS](https://factoryio.com/docs/tutorials/codesys/setting-up/codesys-mb-sp16/) | Tutorial | First simulated machine |
| 3 | [PLC Programming Examples](https://plcprogramming.io/examples) | 8 worked projects | Sequences, tanks and PID |
| 3 | [SolisPLC courses](https://www.solisplc.com/courses/all) | Courses, some free | Studio 5000 and FactoryTalk View |
| 4 | [ABB RobotStudio tutorials](https://www.abb.com/global/en/areas/robotics/products/software/robotstudio-suite/robotstudio-tutorials) | Videos | Project C |
| 4 | [ABB palletizer project](https://github.com/maurilio97-p/abb-robotstudio-palletizer-sorting_pick-place) | Video, RAPID and station files | Compare with your own Project C |

**Certification to aim for later:** ISA’s CCST Level 1 needs [five years of combined education, training and work](https://www.isa.org/certification/ccst-requirements), including at least one year of related work. A related degree can count for up to four years.

## Glossary

Learn the English and French terms for interviews in Quebec; use the Farsi to check the idea.

| English | French | Farsi |
| --- | --- | --- |
| Lockout | Cadenassage | قفل‌گذاری ایمنی |
| Troubleshooting | Dépannage | عیب‌یابی |
| Root cause | Cause fondamentale | علت ریشه‌ای |
| Contactor | Contacteur | کنتاکتور |
| Overload relay | Relais de surcharge | بی‌متال |
| Fuse | Fusible | فیوز |
| Ground fault | Défaut à la terre | اتصال به زمین |
| Variable frequency drive | Variateur de fréquence | درایو کنترل دور |
| Sensor | Capteur | حسگر |
| Transmitter | Transmetteur | ترانسمیتر |
| Calibration | Étalonnage | کالیبراسیون |
| Control valve | Vanne de régulation | شیر کنترل |
| Control loop | Boucle de régulation | حلقه کنترل |
| PLC | Automate programmable | پی‌ال‌سی |
| Operator interface, HMI | Interface opérateur | رابط اپراتور |
| Interlock | Interverrouillage | اینترلاک |
| Guard | Protecteur | حفاظ ایمنی |
| Commissioning | Mise en service | راه‌اندازی |
