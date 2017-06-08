from wdt import wdt
from rtc import rtc, update_local_clock, update_RTC_from_NTP
from battery import check_battery
from cpu_temp import check_cpu_temp
from attached_devices import attached_devices
from scheduled_events import scheduled_events
from error_handling import process_warnings
from cloud_communication import ping_cloud, send, get_data_updates, update_system

check_battery()
check_cpu_temp()
ping_cloud()
update_local_clock()
# FIXME Set both the RTC and local clock with NTP
update_RTC_from_NTP()
update_system()
send('battery_status', check_battery())
send('cpu_temp', check_cpu_temp())
send('attached_devices', attached_devices())
get_data_updates()
# FIXME if not my_scheduled_events: hard_error()
for scheduled_event in scheduled_events():

process_warnings()
# FIXME Also wdt.feeder().stop()
wdt.stop()