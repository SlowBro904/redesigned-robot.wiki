from network import WLAN
from machine import idle

wlan = WLAN(mode=WLAN.STA)

def get_wifi_config(wifi_config_file = '/flash/wifi.cfg'):
    try: wifi_config_fileH = open(wifi_config_file)
    except:
        wifi_config_fileH = open(wifi_config_file)
        write_bytes = wifi_config_fileH.write("SSID = ")
        write_bytes = wifi_config_fileH.write("password = ")
        write_bytes = wifi_config_fileH.write("WIFI_SECURITY_TYPE = ")
        wifi_config_fileH.close()
        wifi_config_fileH = open('/flash/wifi.cfg')

    for row in wifi_config_fileH:
        if row.startswith("SSID = "):               SSID = ' '.join(row.split()[2:])
        if row.startswith("PASSWORD = "):           password = ' '.join(row.split()[2:])
        if row.startswith("WIFI_SECURITY_TYPE = "): security_type = row.split()[2:]
    wifi_config_fileH.close()
    
    return (SSID, password, security_type)
    
def get_security_type_str(WIFI_SECURITY_TYPE):
    # Convert integer constant to string
    if      WIFI_SECURITY_TYPE == WLAN.WPA2:    security_type == 'WPA2'
    elif    WIFI_SECURITY_TYPE == WLAN.WPA:     security_type == 'WPA'
    elif    WIFI_SECURITY_TYPE == WLAN.WEP:     security_type == 'WEP'
    else:   security_type = 'None'
    
    return security_type

def get_security_type_int(security_type):
    # Convert to integer constants
    if      security_type == 'WPA2':            WIFI_SECURITY_TYPE = WLAN.WPA2
    elif    security_type == 'WPA':             WIFI_SECURITY_TYPE = WLAN.WPA
    elif    security_type == 'WEP':             WIFI_SECURITY_TYPE = WLAN.WEP
    else:   WIFI_SECURITY_TYPE = 0 # I don't know the constant name for None; it's not in the docs    
    
    return WIFI_SECURITY_TYPE
    
def connect(SSID = None, password = None, security_type = None):
    if not SSID: SSID, password, security_type = get_wifi_config()
    try: wlan.disconnect()
    except: pass
    
    if SSID:
        wlan.connect(SSID, auth=(get_security_type_int(security_type), password), timeout=30000)
        while not wlan.isconnected(): idle() # Save power while waiting
        wlan.init(power_save=True)
    
    return wlan.isconnected()

def ifconfig(): return wlan.ifconfig()