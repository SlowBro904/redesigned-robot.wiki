class myRTC():
    rtc = None
    def __init__(self, i2c):
        import urtc
        self.rtc = urtc.DS3231(i2c)