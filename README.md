Download nemo 1.6.0
is the direct link, but please take the time to read this whole page first.
Help support the development of the nemo project by contributing to ensure its continuous improvement.
nemo
nemo reads, flashes and logs the engine computer in your Volvo (Bosch ME7 and
ME9), and it is built to be easy. Plug in the cable, press one button, and
nemo works out your car, its software and the right logging file by itself.
It is made for owners working on their own car. You do not need to know which
platform you have, which file to load or which settings to pick.
nemo writes to your engine computer. A failed or wrong write can leave the
car unable to start until it is recovered. Use a battery charger while
reading or flashing, keep a backup read of your ECU, and use it at your own
risk. There is no warranty of any kind.
The short version

    Plug in the cable and switch the ignition on.

    Press Detect car.

    If the button turns green and says "Car Detected!", you are good to go.

    Read, flash or log.
    If it does not turn green, press Send report and I will fix it. That is the
    whole idea: you should never have to work out what went wrong yourself.
    If your car answers but nemo does not know its software yet, nemo asks
    whether you want to add it. Press Read my car and nemo reads the engine
    computer in one go (memory and flash on ME7, flash on ME9), then opens Send
    report with everything filled in. Press Send, and your car gets added in an
    upcoming update.
    What's new in 1.6.0

    Fueling: the injector tab (KRKTE / TVUB) now knows 30 more ME7 softwares,

    from the older 00 / 10 / 1X / 20 / 30 series to 40GMHJ and 50GNHJ.

    Fueling: FKKVS is found at its own address on 19 more softwares, so its

    injection-time axis is read right on the older ones.

    10MMHJ: the injector tab works on it.

    VW / Audi: Check / Fix checksums refuses a Volvo file instead of reporting it

    as uncorrectable.

    VW / Audi: the speed Test no longer reports a good cable as stuck at 10400.

    VW / Audi 1037360101: Read flash works in the normal session through a

    small program nemo puts in the ECU's RAM (never flash or EEPROM) and takes

    out again. No programming session, so no flash attempt is counted, no P0602

    flag is set, and no ignition off is needed afterwards.

    VW / Audi 1037360101: Read CPU ROM saves the processor's own 32 KB

    start-up ROM, which on this ECU is what runs and differs from the flash's

    boot sector.

    VW / Audi 1037360101: the Fast logging method is in the public build.

    VW / Audi: 187500 in the Speed box and the speed Test. A 1 MB read on

    1037360101 takes about 1.5 minutes at 187500, 2.5 at 124800 and 6 at 38400.

    With an FTDI cable, set its Latency Timer to 1 ms (Device Manager, the COM

    port, Port Settings, Advanced).

    VW / Audi: the speed Test no longer takes EEPROM pages the ECU holds back for

    a cable fault.

    VW / Audi: Check / Fix checksums on a 2.7T (8D0907551M) car read no longer

    reports two false errors (the ECU's own flash counter is read as the factory

    file has it).

    Reset over Detect car is now called Disconnect.

    ME9: programs are named by their version (P010E500, P010G210 ...), not by the

    boot block's S-number, which several programs share.
    From 1.5.2

    Reset, over Detect car: ends the session with the car and forgets it,

    a full disconnect before the next car.

    Logging, Full: the live tiles now cover the whole screen and are sized

    to fit, every one of them, with nothing to scroll. Esc ends it.

    Logging, Start monitor: shows the channels ticked Live without saving a

    log file.

    Logging, your own log profiles: Save as keeps your ticks under a name,

    also after a restart.

    Logging:  in the log file name, and a VolvoTools .csv channel

    list can be loaded like an .xml.

    Logging: Flex fuel tick box on the 50WRHJ H10 file, for a bin with the

    sensorless Flex Fuel patch.

    VW / Audi: the fast init wake-up is timed more exactly, and Log all keeps

    to the 24 channels the K-line carries.
    From 1.5.1

    2006 V50 / S40 2.5T, ME9 program 1X25T05 P010C900 (software 30684642):

    after a Read, nemo loads this program's own logging file, 58 channels.

    After Detect car alone it is still logged by identifier.

    VW / Audi: Detect car puts the KKL cable the car answered on in the Cable

    box.

    VW / Audi: after a flash read nemo restarts the engine computer, so

    logging can start without ignition off and on.

    VW / Audi: Read RAM, and a Test button that finds the fastest speed

    your cable manages.

    VW / Audi: a new install starts at 38400 with fast init. Slow init is tried

    by itself when fast init gets no answer.

    VW / Audi: Audi A4 1.8T 4B0906018CH (software 1037360101) is known to the

    Ignition, Fueling and Boost control tabs: KFZW, FKKVS, TVUB, KFLDRL and

    KFLDIMX. No KRKTE for it yet.

    Send report: on a VW / Audi it now carries the flash read and the K-line

    record of each job, and names the cable. EEPROM reads are not sent.
    From 1.5

    Read and Flash no longer stop at "The engine is running" when the engine

    computer gives an engine speed no engine has (16383 rpm, seen on a 2006 V50).

    nemo asks again another way, and if it still can't tell, it asks you

    whether the engine is off.

    Battery: the engine computer's reading is only used when it agrees with the

    cable.

    ME9 software 30684642 (the 2006 program) is logged by identifier until its

    own logging file is checked on a car.

    VW / Audi: a KKL cable (FTDI, CH340, Prolific, CP210x) is found on its COM

    port and picked by itself.
    From 1.4

    VW / Audi needs no Python any more. Detect car, logging, fault codes,

    flash and EEPROM read and the checksum buttons all run inside nemo, with a

    KKL cable or a J2534 cable. There is nothing to install. nemo no longer

    puts Python files next to itself, and removes the ones 1.3 left there.

    VW / Audi logging: when nemo made the logging list itself, a channel whose

    address it could not confirm a second way is marked unconfirmed in the

    channel list.

    Recover ECU only takes the engine computer's own answer as caught.
    From 1.3

    Recover an ECU that won't start (ME7): on the Flash card, for a car left

    unable to start by an interrupted write. No Detect car needed.

    Tuning tabs: Save bin now saves into the bin you loaded and keeps one

    untouched copy beside it. The tabs share the same bin and logs as you switch.

    More cars: the 2007 ME9 program P010D600 in the tuning tabs, and Speed

    density logging on every 50WRHJ file.

    VW / Audi ME7 (1.8T and 2.7T) over the K-line, in the same screens: Detect

    car, logging, flash read and fault codes. Flashing a VW / Audi is switched

    off as a safeguard. (1.3 needed Python 3 installed for this; 1.4 does not.)
    1.3.1 changes the VW / Audi side only:

    nemo carries no helper program any more. 1.3.0 unpacked one

    (ME7Info.exe) into a VAG folder next to itself; if your antivirus

    objected to 1.3.0, that is the likely reason. Run from the same folder,

    1.3.1 deletes that copy.

    For an ECU it does not know, nemo makes the logging list from your flash

    read by itself.

    Logging: a 5120 file box, for cars running a 5120 file, so boost and the

    other pressures read true instead of half.
    From 1.2.0

    The 1999 S80 2.0T automatic (20S1 software) is now recognised, with its own

    logging file. The Ignition tab recognises it too.
    From 1.1.0, released the same day:

    The 2007 V50 2.5T (ME9) has its own logging file, and the Fueling, Boost

    control and Ignition tabs recognise it.

    Log channel names are the same on every car.

    Windows 11 with a Mongoose cable that will not connect: nemo now points

    you to the driver fix (see Cables).

    Diagnostics: ABS fault codes now have names, and the later C30, S40, V50 and

    C70 ABS units can be read and cleared too.

    50WRHJ cars: logging files are now named by the car's program

    (50WRHJ-H9Z and so on), so the name no longer shows another car's code.
    The full list for every version is under Patch notes in nemo.
    A walk through nemo
    The welcome screen
    Every time you open nemo it greets you with this screen, and after an update
    it tells you so. It covers what nemo does, the three steps above, what has
    been proven on real cars and what is coming next.
    The amber What's New? button takes you straight to the patch notes. PressGet started when you are ready.

What's New?
The patch notes list what changed in each version, in plain words, newest first.
You can open them any time from Patch notes in the bottom-left corner.

The main screen
Everything is on one screen, with the tabs down the left: Read / Flash,Logging and Diagnostics for working with the car, then Boost
control, Fueling and Ignition for the tuning tools.
Detect car is the only button you need to press first. It finds your car,
reads the VIN and the software in the engine computer, and fills in the top bar
for you: software, flash size, logging file, car and VIN. The VIN stays hidden
until you press Show VIN. When the button turns green, the car is recognised
and everything else is set up. Until then it is red, and the buttons that need
the car say Detect car first.

    Read saves a full copy of your engine computer to a .bin file. Do this

    first; it is your backup. Nothing is written to the car.

    Flash writes a .bin to the engine computer. nemo checks the file

    before anything is written and tells you in plain words if something does not

    look right. It also shows your battery voltage and warns you when it is low.

    Before a flash read or a write, nemo checks that the engine is not running

    and asks you to switch it off and turn the key back to position II.

    When a read finishes, an amber Send this read button appears. One press

    sends that .bin straight to me. No hunting for files, no attaching anything

    to an email.

Send report
Send report sits in the bottom-left corner. If there is an error, or your
car is not detected, press it, fill in your name and car, and I will get it
sorted. A report always carries your newest flash read and RAM dump, so there
is nothing to attach by hand.

Logging
nemo has the logging files for the common ME7 and ME9 software built in, and
the filter box finds one by name. Here the list is narrowed to the 50WRHJ
files, which are now named by the car's program:

If your car was detected, you will never see that list. Detect car has
already picked the right file, and the screen opens ready to log. Here it is
with a logging file loaded and the Boost control log profile picked:

    Start logging is ready to go once the car is detected. Press it to start,

    and again to stop.

    Log profile picks the channels for one job: Boost, fueling & ignition,Boost control, Fueling, Ignition, or Full (everything). Fewer

    channels means each one is read more often, so the log is cleaner. You can

    still tick or untick single channels, in the Log column for the file and

    the Live column for the tiles.

    Live values show as big, easy-to-read tiles. Boost switches between mBar and

    PSI with the small slider on its tile.

    The units button next to 5120 sets vehicle speed to MPH or km/h, in the

    log file and on the tiles. nemo remembers your choice.

    When you stop a log, an amber Send this log button appears. One press

    sends that log straight to me.

    5120, Speed density and Flex fuel are for cars with those specific

    custom setups. Leave them alone unless you know your car needs them.
    Reads, logs and everything else nemo saves are kept in tidy folders next to
    the program, so nothing ends up scattered around your computer.
    Your log, opened in MegaLogViewer. This is a real nemo log from a 2013
    C30 T5 (ME9), taken with a DiCE cable: 56 channels at about six samples a
    second. Boost, wastegate duty, pedal, RPM, airflow, load, knock, lambda and
    fuel pressure are all there, named and scaled, straight from the built-in
    logging file.

Diagnostics
Read your engine computer's fault codes with one press. Engine codes are the
real fault descriptions for your Volvo, taken from Volvo's own dealer database,
not generic OBD codes. You can clear them from the same screen.
The other modules can be read and cleared too: pick the gearbox, brakes (ABS),
steering angle sensor, airbag (SRS), central module, dash and so on from theModule list, or press Scan all modules to ask them all at once. ABS
codes now have names as well. Codes from the other modules are shown by
number, the way VIDA writes them (SRS-00D5). On the later C30, S40, V50 and
C70, the ABS unit is in the list as its own entry and is included in Scan all.
Clearing an airbag or ABS code does not fix anything: if the light comes back,
have the system checked.

Boost control, Fueling and Ignition
These tabs are for advanced users. They are for people who edit their own
maps and know what those maps do. If you only read, flash and log, you can leave
them alone.
Each tab holds the tuning tools for one job. They used to be separate programs
of mine:

    Boost control: LDRPID boost, the wastegate pre-control maps.

    Fueling: FKKVS, the fuel correction map worked out from lambda and fuel

    trims, and KRKTE / TVUB, the injector constant and dead time (the first

    step after an injector change).

    Ignition: KFZW knock, the base ignition maps, pulled back where your

    logs show knock.
    Along the top of each tab:

    From logs is the tools themselves. They never talk to the car: each takes a.bin and your logs, works out a correction, and saves a new .bin.

    Live (coming soon) is where live tuning is coming: changing the car while

    it runs, with no flash in between.

    Reads folder and Logs folder open the folders nemo saves into, andLog for this takes you to Logging with the right log profile already

    picked.
    The tools all work the same way:

    Drag and drop. Drop the bin and the CSV logs anywhere on the window and

    the tool on screen takes them both, or use Open bin and Add logs.

    nemo recognises the software in the bin (ME7 and ME9) and finds the maps by

    itself.

    Your original file is never changed. A tool saves a new file intoCalibrations\Output next to nemo, and never over an earlier one.

    Flash this file hands the saved bin to Read / Flash. nemo corrects the

    checksums when it writes.

    Nothing is uploaded. Everything is worked out on your own PC.
    The examples below are here to show what the tools can do. They use a real
    read and four real logs from one car (72WRA software), sent in through
    nemo, but they were not picked as examples of good tuning data.
    KFZW knock (Ignition)
    Open a bin with Open bin and the knock tool reads the base ignition maps
    straight from it. Pull sets how much of the knock in the logs is taken out,Smooth how much the change spreads into the cells around it, and Snap
    rounds the result to the ECU's steps.

Here is the 72WRA read just after it was opened. nemo names the software and
finds all four KFZW maps:

Add the logs and the map updates at once. These are the default settings: half
of the knock the logs show is taken out of each cell, with light smoothing into
the cells around it. The red cells are the ones that changed: 41 of them, by at
most 3 degrees.

The Knock view shows how much knock the logs themselves hold, cell by cell
(here the average of all samples in each cell). The worst cell is about four
and a half degrees, in the high-load rows.

This is the same bin and logs with the settings turned up: all of the knock
taken out, and heavy smoothing. Now 71 cells change.

Smoothing matters more than it looks. I have seen more knock in logs caused by a
jumpy timing table than by real pre-detonation, so you want a good, smooth
timing map, especially in the high-load rows.
LDRPID boost (Boost control)
A modern update of a tried and true method that has been in use for years. The
original write-up is on the Nefmoto forums:Actual pre-control in LDRPID.
This tool is only for cars that need it: an upgraded turbo, a custom
wastegate actuator and the like.
It does two jobs. Generate from fixed-duty pulls builds the maps from logs
where each pull is held at one fixed wastegate duty, and Check and correct
from full-throttle logs measures a calibration against ordinary
full-throttle pulls in one gear.
When you open a bin, the tool reads everything it needs from it and shows it
before you add a single log: the software, the pressure scale, the rpm and duty
axes, and the boost-control settings that limit the result. Here it is with the
72WRA read open:

From the logs, the tool calibrates the wastegate maps (KFLDRL andKFLDIMX), so that when the tune asks for a given boost pressure the engine
computer knows which duty reaches it. If the logs are not good enough for that,
it tells you why in amber, for example when there is no full-throttle pull long
enough in one gear.
FKKVS (Fueling)
My bread and butter. FKKVS corrects the fuel trims for aftermarket or upgraded
injectors.

With the 72WRA read and the same four logs: nemo finds FKKVS in the bin
(16 × 16 here) and checks its location, then works out a correction from about
8,900 samples. Red cells get more fuel, blue cells less. Click a cell to lock it
at its original value. Change %, Hits, Measured error and Spread %
show where each number came from.

KRKTE / TVUB is the step before this one. It separates the injector constant
from the dead time, so that FKKVS only has to carry what those two leave behind.
Log a warm engine at idle, light cruise and steady part load, with a pull or
two.

Long-term fuel trims have to be switched off while you log for the fuel
tools. Otherwise the engine computer keeps learning and the logs are not
useful. That is done with NOLRA, and the Fueling tab reminds you of the values:
Engine computerTrims onTrims offME7, 2004 and older0407ME7, 2005 and newer8487ME92427These are raw hex values. Always switch your editor to hex when you edit NOLRA.
Updates
nemo checks for a newer version each time it starts. When there is one, the
bottom-left corner tells you, as in this copy of 0.9.31 announcing 1.1.0. PressGet the update to open the download page. Please stay up to date: each
version fixes things and supports more cars.

What has been tested
FeatureStatusME7 on P2 (S60/V70/S80/XC90, 2001-2005+): detect, read, flash, logTested on several carsME9 on P1 (C30/S40/V50/C70): detect, read, logTested on four cars. Two reads of one car, two days apart, were identicalME9 on P1: flashingWorked on one car (2011 C30 T5, DiCE cable), confirmed by reading the ECU back: identical to the file flashedP80 ME7 (10-series software): detect, read, flash, logTested on one car (1999 C70, 10J0MG, 512 KB)Diagnostics: reading engine fault codesTested on two ME9 carsDiagnostics: other modules, scan and clearNot yet confirmed on a carDiagnostics: ABS code names, later P1 ABS (new in 1.1.0)Not yet confirmed on a carTuning tools (Boost control, Fueling, Ignition)They work from files, not from the car. Each gives the same output as the stand-alone tool it replaces, checked on several hundred bin and log setsBattery voltage reading and Send this readNot yet confirmed on a carEngine-running check before a flash read or a writeNot yet confirmed on a car"Your car is not in nemo yet": the one-go read and reportNot yet confirmed on a carLog profiles and MPH / km/hNot yet confirmed on a carMongoose driver-fix pointer on Windows 11 (new in 1.1.0)Not yet confirmed on a PC with the problemRecovery after an interrupted write, "Wake up car"Not yet tested on a carRecover an ECU that won't start (ME7)Works in nemo's emulator with the real loaders of 17 ME7 softwares (2000-2007). Not yet tested on a carVW / Audi ME7 over the K-line: detect, log, flash read, EEPROM readWorked on one car (2001 Audi A4 1.8T, 4B0906018CH, KKL cable; 1 MB read in 6 minutes at 38400)VW / Audi: fault codes, Read RAM, speed Test, J2534 cablesChecked against a simulated engine computer. Not yet confirmed on a carCables
Cables used so far: Drew Technologies Mongoose (JLR) and Volvo DiCE (the ME9
flash above was done with a DiCE). Any J2534 cable with a 32-bit driver should
work.
Mongoose on Windows 11. A Windows 11 update breaks the Mongoose driver, so
the cable stops connecting. When nemo sees that happen on Windows 11, it
offers the fix:Broken Mongoose SuperJ2534 Windows driver fix.
It works; follow the steps on that page exactly. The update only changes the
Mongoose driver, not your Windows security settings.
Getting started

    Download the latest nemo-x.y.z.exe from theReleases page.

    Put it in a folder of its own (for example Documents\nemo) before

    running it. nemo saves your reads, logs and settings next to itself, so

    they would otherwise end up loose in your Downloads folder.

    Install the driver for your J2534 cable if you have not already.

    Connect the cable to the car, switch the ignition on, start nemo-x.y.z.exe.

    Press Detect car before anything else.
    Needs Windows 10 or 11. Nothing else has to be installed.
    Current releases are test builds. Each one stops opening 14 days after it
    was built, so that feedback always comes from a recent version (the bottom-left
    corner shows how many days are left). nemo tells you when a newer version is
    out; get it from the Releases page. Your reads, logs and settings are not
    touched when a build runs out.
    nemo keeps everything next to its exe: Reads, Logs, Flashed

    (backups and copies of what was written), Calibrations\Output\ (bins saved
    by the tuning tools), Reports, nemo.log and nemo.settings.
    Windows or antivirus warnings
    nemo is new and its releases are not code-signed yet, so Windows SmartScreen
    or an antivirus program may warn about it. Only download it from this
    repository's Releases page.
    Privacy
    nemo sends nothing about you or your car by itself.

    When it starts, nemo asks GitHub for the newest nemo version number, so

    it can tell you when an update is out. Nothing is downloaded or installed. A

    test build also asks a public web server (Microsoft, Google or Cloudflare)

    what the date is, to know when its 14 days are up.

    Send report uploads only when you press it. It sends the details you type

    in the form, the car's VIN, this session's ECU reads and logs, your newest

    flash read and RAM dump (even from an earlier session), nemo.log andnemo.settings. After a "Read my car" read the form opens by itself, but

    nothing is sent until you press Send. To work out why a cable is not found, a

    report also lists the Windows version, the cable drivers on the PC and any USB

    devices that look like a cable or have no driver (type and description only,

    no serial numbers).

    Send this log and Send this read also upload only when you press them.

    Each sends one file (the log as a CSV, or the read as a .bin, exactly as it

    was saved), the car's VIN and software, and the name and gearbox from the last

    report form if you filled one in.

    The tuning tools send nothing. They work on your PC from the files

    you give them.
    If something could not be sent because there was no internet, nemo sends it
    the next time it is opened. Everything that is sent goes to the project
    maintainers and is used to fix problems and add support for more software
    versions.
    License
    nemo is free to download and use. Its source code is not published.
