from boot import wdt
from RTC import RTC
from battery import BATTERY
from cputemp import CPUTEMP
from WIFI import WIFI
from attached_devices import attached_devices
from scheduled_events import scheduled_events
from error_handling import hard_error, warning_LED_on, warnings, process_warnings
# FIXME If not wifi these are inoperable
from cloud_communication import ping_cloud, send, data_updates, update_system

rtc = RTC()
battery = BATTERY()
cputemp = CPUTEMP()
wifi = WIFI()

if battery.low(): hard_error()
if cpu_temp.high(): hard_error()

ping_cloud()
rtc.update_local_clock()
# FIXME Set both the RTC and local clock with NTP
rtc.update_RTC_from_NTP()
# FIXME Each module (including wifi) can update warnings by itself
update_system()
send('battery_status', battery.status())
send('cpu_temp', cpu_temp.temp())
send('attached_devices', attached_devices())
data_updates()
# FIXME if not my_scheduled_events: hard_error()
my_scheduled_events = scheduled_events()

process_warnings()
# FIXME Also wdt.feeder().stop()
wdt.stop()