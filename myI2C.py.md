class myI2C():
    i2c = None
    def __init__(self):
        from machine import I2C, Pin
        self.i2c = I2C(scl=Pin(5), sda=Pin(4))