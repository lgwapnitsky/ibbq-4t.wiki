Here are the Inkbird IBBQ-4T values I figured out while implementing via config flow if it helps anyone:

`Value 1     TRUE/False      Unknown`
`Value 19    c/f             Farenhight/Celcius`
`Value 101   0-100           Battery %`
`Value 102   0,30,3601       Screen Timeout in seconds, (or 0 or 3601)`
`Value 104   True/FALSE      Mute`
`Value 105   0               Unknown`
`Value 107   7541            Probe 1 Temp`
`Value 108   7631            Probe 2 Temp`
`Value 109   7631            Probe 3 Temp`
`Value 110   7771            Probe 4 Temp`
`Value 111   0               Unknown`


***



[@DDomnick](https://community.home-assistant.io/u/ddomnick) This is great information. I purchased the IBBQ-4BW during Prime Days and I’m now utilizing your information as the basis for my configuration.
The IBBQ-4BW has the following DPS values:

`Friendly Name	  Platform	           DPS	Unit of Measure	Device Class	Scaling Factor`
`ibbq_power	      binary_sensor	       1		            power	`
`ibbq_		                           13			`
`ibbq_wifi_on_off  switch	           19			`
`ibbq_battery	  sensor	           101	%	            battery      	1`
`ibbq_timout		                       102			                        1`
`ibbq_sound	      switch	           104			`
`ibbq_probe_1	  sensor	           107	ºF	            temperature	    0.01`
`ibbq_probe_2	  sensor	           108	ºF	            temperature	    0.01`
`ibbq_probe_3	  sensor	           109	ºF	            temperature	    0.01`
`ibbq_probe_4	  sensor	           110	ºF	            temperature	    0.01`
`ibbq_light	      light	               111			`
`ibbq_wifi_signal  sensor	           112	dBm	            signal_strength	`
`ibbq_		                           116			`
`ibbq_		                           117			`
`ibbq_		                           118			`
`ibbq_		                           119			`

I believe that DPS 13 is bluetooth signal but the current value is 303300608. Not sure how to setup DPS 102 in localtuya as it is the value for the light to turn off. DPS 116-119 have no current values and I haven’t been able get them to change.

***

Value 111 on the iBBQ-4T is a bitmask showing which probes are connected. This is the function I use in node.js to work it out with an example:

`// Determine which probes are connected`
`function whichProbes(decVal) {`
  `// 15 = no probes`
  `// P1/2/3/4 = 1/2/4/8`
  `var binVal = (15 - decVal).toString(2)`
  `var reverseVal = binVal.split("");`
  `reverseVal = reverseVal.reverse();`
  `return reverseVal;`
`}`
Eg.
`111 returns 3`
`15 - 3 = 12`
`12 decimal = 1100 binary`
`Reverse it = 0011`
`0011 = Probe1 off, probe2 off, probe3 on, probe4 on`

Hope that helps