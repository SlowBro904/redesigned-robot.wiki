def settime():
    import ntptime
    from machine import RTC

    # Set the time from NTP to the machine RTC
    ntptime.settime()
    machinertc = RTC()

    # Set the time from the machine RTC to the DS3231 hardware RTC
    from myI2C import myI2C
    from myRTC import myRTC
    i2c = myI2C()
    rtc = myRTC(i2c.i2c)
    rtc.rtc.datetime(machinertc.datetime())
    return rtc.rtc