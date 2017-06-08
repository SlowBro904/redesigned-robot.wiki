from machine import Pin, deepsleep
from time import sleep
from boot import wdt

error_LED = Pin('PXX', mode = Pin.OUT)
warning_LED = Pin('PXX', mode = Pin.OUT)
good_LED = Pin('PXX', mode = Pin.OUT)
warnings = set()

def hard_error():
  error_LED(True)
  sleep(1)
  # TODO Can I combine?
  wdt.feeder().stop()
  wdt.stop()
  deepsleep()

def warning_LED_on():
  if warning_LED: return True
  good_LED(False)
  warning_LED(True)
  return True
  
good_LED(True)