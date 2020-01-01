sqlite> .schema

CREATE TABLE device (id INTEGER PRIMARY KEY, mac TEXT PRIMARY KEY, serial_number TEXT, manual_serial_number TEXT);

CREATE TABLE device_conf (mac TEXT PRIMARY KEY, name TEXT, snmp_port TEXT, snmp_community TEXT, snmp_version TEXT, snmp_username TEXT, snmp_password TEXT, type TEXT, monitor TEXT);

CREATE TABLE arp_device_history (
id  INTEGER PRIMARY KEY, mac TEXT, ip TEXT, device_id TEXT, date TEXT);

CREATE TABLE snmp_switch_history (id INTEGER PRIMARY KEY, mac TEXT, port TEXT, link TEXT, device_mac TEXT, date TEXT);

CREATE TABLE snmp_printer_history (id INTEGER PRIMARY KEY, mac TEXT, pgTotal TEXT, toner_level TEXT, drum_level TEXT, status TEXT, date TEXT);

CREATE TABLE snmp_pc_history (id INTEGER PRIMARY KEY, mac TEXT, hdd_health TEXT, cpu TEXT, ram TEXT, date TEXT);