
[8:52 AM, 4/4/2022] Radhika: Find the power requirements to run the equipment's given in the question.

1.] Three Servo Motors (Tower Pro SG-90).

     550*3 = 1650 mili amps or 2.75A at 5 volt. We need at least a 5v 2 amp supply.
     2A depending on how much torque is needed. But if you want the full potential power, 
     then a 5 volt 2 amp supply does the job.

2.] Two DC geared motor of 300RPM, 12 volts.

     Two DC geared motor of 300RPM, 12 volts require 12 volts 2 amps of dc power supply,
     even 1 amp works but as we are using 2 motors and even there some torque on the shafts 
     of the motors 2 amps is required.

3.] Arduino Uno (AT mega 328P).

     The current consumption in Arduino Uno (AT mega 328P) is about 26uA at 5V and 21uA at 3.3V.

4.] 2 PIR Sensors.
 
      The PIR motion sensor can work with at least 5V. However, the voltage may not be enough for 
      the L78L05 voltage regulator to work reliably depending on your power supply. The datasheet 
      indicates that the dropout voltage is about ~1.7V to ~2.0V. Therefore, the PIR motion sensor's 
      minimum voltage of about ~6.7V to ~7.0V is needed.