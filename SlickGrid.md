```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta http-equiv="X-UA-Compatible" content="IE=edge"/>
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
  <link rel="shortcut icon" type="image/ico" href="favicon.ico" />
  <title>GNA Network Manager</title>
  <link rel="stylesheet" href="../slick.grid.css" type="text/css"/>
  <link rel="stylesheet" href="examples.css" type="text/css"/>
  <style>
    html, body {
      margin: 0;
      padding: 0;
      background-color: White;
      overflow: auto;
    }

    body {
      font: 11px Helvetica, Arial, sans-serif;
    }

    #container {
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      bottom: 0;
    }
  </style>
</head>
<body>
<div id="container"></div>

<script src="../lib/jquery-1.11.2.min.js"></script>
<script src="../lib/jquery.event.drag-2.3.0.js"></script>

<script src="../slick.core.js"></script>
<script src="../slick.grid.js"></script>
<script>
  $.getJSON('http://gnanm/', function(data) {
	var grid,
	columns = [
		{ id: "switch_ip", name: "Switch IP", field: "switch_ip"},
		{ id: "switch_ktirio", name: "Switch Κτίριο", field: "switch_ktirio"},
		{ id: "switch_orofos", name: "Switch Όροφος", field: "switch_orofos"},
		{ id: "switch_ifname", name: "Switch ifname", field: "switch_ifname"},
		{ id: "device_macaddress", name: "Device MAC", field: "device_macaddress"},
		{ id: "device_ipaddress", name: "Device IP", field: "device_ipaddress"},
		{ id: "device_typos", name: "Device Τύπος", field: "device_typos"},
		{ id: "device_ktirio", name: "Device Κτίριο", field: "device_ktirio"},
		{ id: "device_orofos", name: "Device Όροφος", field: "device_orofos"},
		{ id: "device_vendor", name: "Device Vendor", field: "device_vendor"}
	],
	options = {
		enableCellNavigation: false,
		enableColumnReorder: false,
		forceFitColumns: true
	};
	grid = new Slick.Grid("#container", data, columns, options);
});
</script>
</body>
</html>
```