Operation of SRK binary/executable operates entirely through ASCII macro files.  Examples of macro files can be found in the examples directory.  To execute a macro file simply run on the command line:

    SRK <macro filepath>

In the macro file, lines which begin with "#" are ignored and treated as comment lines.  All other lines are expected to be commands which are executed in order.  For example,

    #A simple example
    setRunID example
    setB0FieldStrength 1e-6
    trackSpins 100

sets the `runID` string to "test" and then sets `b0FieldStrength` (the constant magnetic field strength) to 1e-6 (1 micro-tesla) and then tracks 100 different particles.  All the remaining variables in the simulation use default values.  

It is possible to have several simulations run through one macro file.  For example:
    
    #An EDM measurement in both configurations
    #Parallel
    setRunID parallel
    setB0FieldStrength 1e-6
    setE0FieldStrength 1e6
    setB0FieldDirection 0 0 1
    setE0FieldDirection 0 0 1
    trackSpins 100
    #Anti-parallel
    setRunID antiparallel
    setE0FieldStrength 1e6
    setE0FieldDirection 0 0 -1
    trackSpins 100

would simulate both parallel electric and magnetic fields as well as anti-parallel.  Note that this macro file could be more easily accomplished through using the command `trackSpinsDeltaOmega`.

If SRK is called without an argument an interactive, command by command mode is entered.

