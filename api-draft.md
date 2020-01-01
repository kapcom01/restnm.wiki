# API Draft

Λήψη πληροφοριών για όλα τα switch:
```
GET /api/v1/snmp/switches
```

Λήψη πληροφοριών για συγκεκριμένο switch:
```
GET /api/v1/snmp/switches/{id}
```

Δημιουργία νέου switch:
```
POST /api/v1/snmp/switches

Δεδομένα:
*ip_address: xxx.xxx.xxx.xxx
name: xxxxxx
```

Επεξεργασία switch:
```
PUT /api/v1/snmp/switches

Δεδομένα:
*ip_address: xxx.xxx.xxx.xxx
name: xxxxxx
```

Διαγραφή switch:
```
DELETE /api/v1/snmp/switches/{id}
```

# Πρόχειρο

```
/api/v1/snmp
/api/v1/snmp/switches
/api/v1/snmp/switches/changes
/api/v1/snmp/switches/changes/accept/{id}

/api/v1/snmp/switches/{id}
/api/v1/snmp/switches/refresh
/api/v1/snmp/switches/refresh/{id}

/api/v1/arp
/api/v1/arp/refresh
/api/v1/arp/changes/accept
/api/v1/arp/changes/accept/{id}
```