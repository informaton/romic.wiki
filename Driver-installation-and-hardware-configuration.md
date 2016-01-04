# National Instruments GPIB-USB-HS
Drivers and software manuals for National Instruments GPIB-USB-HS adapter can be downloaded from their website at
[http://sine.ni.com/psp/app/doc/p/id/psp-354](http://sine.ni.com/psp/app/doc/p/id/psp-354)

# HP3577A Setup

The HP3577A device should be configured as follows for GPIB communication:

* Primary Address  = 11
* Secondary Address = 0  	(N/A)
* Time out = 10 s 		(note: ‘T10s’ for c code)

Press the **[SPCL FCTN]** key on the HP3577A to display remote operation options on the LCD.
* Press **[HP-IB ADDRESS]** to display Primary Address for remote operation (GPIB)
* Press **[TALK ONLY]** to set talk only mode to {ON, **OFF**} 

Remote operation data format should be set to _FM1_ (default)
