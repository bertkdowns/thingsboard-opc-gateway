
# Get started

To initialise everything run 


```
docker compose run --rm -e INSTALL_TB=true -e LOAD_DEMO=true thingsboard-ce
```

To run:
```
docker compose up -d && docker compose logs -f thingsboard-ce
```

See https://thingsboard.io/docs/user-guide/install/docker/?ubuntuThingsboardQueue=inmemory


# Default credentials

System Administrator: sysadmin@thingsboard.org / sysadmin
Tenant Administrator: tenant@thingsboard.org / tenant
Customer User: customer@thingsboard.org / customer

# Run a test opc-ua server:

Source: https://thingsboard.io/docs/iot-gateway/getting-started/?connectorsCreation=opcua

```
docker run -it -p 4840:4840 thingsboard/tb-gw-opcua-server:latest
```

This OPC-UA connector configuration establishes a connection to a server named “OPC-UA Demo Server” at “opc.tcp://host.docker.internal:4840/freeopcua/server/”. The configuration specifies various settings, including timeouts, scan periods, and security mechanisms such as “Basic128Rsa15” with anonymous identity.

The mapping section defines how OPC-UA nodes are mapped to devices and their attributes and time series. In this case, a device with the name “Demo Device” and type “default” is mapped to nodes under “Root\.Objects\.MyObject“. Attributes such as frequency and power, as well as time series like temperature and humidity, are mapped to specific paths in the OPC-UA server. Additionally, the configuration supports RPC methods and attribute updates.