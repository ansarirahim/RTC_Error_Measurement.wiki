Welcome to the RTC_Error_Measurement wiki!

This will measure error of RTC pulse  in terms of Reference OCXO 10MHz Oscillator counts.

For example if a RTC pulse having freq of 512 Hz then it will be compared with 10MHz OCXO reference oscillator having 0.1ppm error . After comparing it with reference OCXO, it will give  1000165 then it means the input 512 Hz frequency exceeded 165 counts(10000165-10000000) ..and will give us +16 ppm error.
Similarly, if for 512 Hz system counted OCXO pulses 9999980 will guve us -20 ppm error.

