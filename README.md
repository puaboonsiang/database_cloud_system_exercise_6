[
    {
        "id": "cb27b14e722bbe57",
        "type": "tab",
        "label": "Flow 1",
        "disabled": false,
        "info": "",
        "env": []
    },
    {
        "id": "96e2556d10ccbbed",
        "type": "mqtt-broker",
        "name": "",
        "broker": "host.docker.internal",
        "port": 1883,
        "clientid": "",
        "autoConnect": true,
        "usetls": false,
        "protocolVersion": "5",
        "keepalive": 60,
        "cleansession": true,
        "autoUnsubscribe": true,
        "birthTopic": "",
        "birthQos": "0",
        "birthRetain": "false",
        "birthPayload": "",
        "birthMsg": {},
        "closeTopic": "",
        "closeQos": "0",
        "closeRetain": "false",
        "closePayload": "",
        "closeMsg": {},
        "willTopic": "",
        "willQos": "0",
        "willRetain": "false",
        "willPayload": "",
        "willMsg": {},
        "userProps": "",
        "sessionExpiry": ""
    },
    {
        "id": "3c253b821ec295b2",
        "type": "mqtt-broker",
        "name": "",
        "broker": "localhost:1883",
        "port": 1883,
        "clientid": "",
        "autoConnect": true,
        "usetls": false,
        "protocolVersion": 4,
        "keepalive": 60,
        "cleansession": true,
        "autoUnsubscribe": true,
        "birthTopic": "",
        "birthQos": "0",
        "birthRetain": "false",
        "birthPayload": "",
        "birthMsg": {},
        "closeTopic": "",
        "closeQos": "0",
        "closeRetain": "false",
        "closePayload": "",
        "closeMsg": {},
        "willTopic": "",
        "willQos": "0",
        "willRetain": "false",
        "willPayload": "",
        "willMsg": {},
        "userProps": "",
        "sessionExpiry": ""
    },
    {
        "id": "f66ab105da560998",
        "type": "mqtt-broker",
        "name": "",
        "broker": "localhost",
        "port": 1883,
        "clientid": "",
        "autoConnect": true,
        "usetls": false,
        "protocolVersion": "5",
        "keepalive": 60,
        "cleansession": true,
        "autoUnsubscribe": true,
        "birthTopic": "",
        "birthQos": "0",
        "birthRetain": "false",
        "birthPayload": "",
        "birthMsg": {},
        "closeTopic": "",
        "closeQos": "0",
        "closeRetain": "false",
        "closePayload": "",
        "closeMsg": {},
        "willTopic": "",
        "willQos": "0",
        "willRetain": "false",
        "willPayload": "",
        "willMsg": {},
        "userProps": "",
        "sessionExpiry": ""
    },
    {
        "id": "d9e46b7c1ae5329a",
        "type": "mongodb4-client",
        "name": "MongoDB Docker",
        "protocol": "mongodb",
        "hostname": "",
        "port": "",
        "dbName": "smart_campus",
        "appName": "",
        "authSource": "",
        "authMechanism": "DEFAULT",
        "tls": false,
        "tlsCAFile": "",
        "tlsCertificateKeyFile": "",
        "tlsInsecure": false,
        "connectTimeoutMS": "30000",
        "socketTimeoutMS": "0",
        "minPoolSize": "0",
        "maxPoolSize": "100",
        "maxIdleTimeMS": "0",
        "uri": "mongodb://host.docker.internal:27017/smart_campus?directConnection=true",
        "advanced": "{}",
        "uriTabActive": "tab-uri-advanced"
    },
    {
        "id": "e4c6e1ecd60469c5",
        "type": "mongodb4",
        "z": "cb27b14e722bbe57",
        "clientNode": "d9e46b7c1ae5329a",
        "mode": "collection",
        "collection": "sensor_data",
        "operation": "insertOne",
        "output": "toArray",
        "maxTimeMS": "0",
        "handleDocId": false,
        "name": "",
        "x": 400,
        "y": 60,
        "wires": [
            [
                "a736dbd4d964fe65",
                "9e45207a35272c97"
            ]
        ]
    },
    {
        "id": "69436147427601aa",
        "type": "http in",
        "z": "cb27b14e722bbe57",
        "name": "Exercise 6 POST (by Exercise 3)",
        "url": "/api/sensor",
        "method": "post",
        "upload": false,
        "skipBodyParsing": false,
        "swaggerDoc": "",
        "x": 170,
        "y": 60,
        "wires": [
            [
                "e4c6e1ecd60469c5",
                "9e45207a35272c97"
            ]
        ]
    },
    {
        "id": "a736dbd4d964fe65",
        "type": "http response",
        "z": "cb27b14e722bbe57",
        "name": "Response",
        "statusCode": "200",
        "headers": {},
        "x": 560,
        "y": 60,
        "wires": []
    },
    {
        "id": "9e45207a35272c97",
        "type": "debug",
        "z": "cb27b14e722bbe57",
        "name": "Debug 1",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "true",
        "targetType": "full",
        "statusVal": "",
        "statusType": "auto",
        "x": 400,
        "y": 140,
        "wires": []
    },
    {
        "id": "81db5bb1f787387f",
        "type": "http in",
        "z": "cb27b14e722bbe57",
        "name": "Exercrse 6 GET (by Exerise 3)",
        "url": "/api/telemetry",
        "method": "get",
        "upload": false,
        "skipBodyParsing": false,
        "swaggerDoc": "",
        "x": 160,
        "y": 200,
        "wires": [
            [
                "22c489e0b1125d4d",
                "8b48e4e1f260982a"
            ]
        ]
    },
    {
        "id": "da7f0b446f4d827a",
        "type": "http response",
        "z": "cb27b14e722bbe57",
        "name": "Response",
        "statusCode": "200",
        "headers": {},
        "x": 820,
        "y": 200,
        "wires": []
    },
    {
        "id": "8b48e4e1f260982a",
        "type": "debug",
        "z": "cb27b14e722bbe57",
        "name": "Debug 2",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "true",
        "targetType": "full",
        "statusVal": "",
        "statusType": "auto",
        "x": 380,
        "y": 280,
        "wires": []
    },
    {
        "id": "22c489e0b1125d4d",
        "type": "function",
        "z": "cb27b14e722bbe57",
        "name": " Find everything, with no filters.",
        "func": "msg.payload = [{}];\n\nreturn msg",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 450,
        "y": 200,
        "wires": [
            [
                "3eee3b7fe1e482ba",
                "8b48e4e1f260982a"
            ]
        ]
    },
    {
        "id": "3eee3b7fe1e482ba",
        "type": "mongodb4",
        "z": "cb27b14e722bbe57",
        "clientNode": "d9e46b7c1ae5329a",
        "mode": "collection",
        "collection": "sensor_data",
        "operation": "find",
        "output": "toArray",
        "maxTimeMS": "0",
        "handleDocId": false,
        "name": "",
        "x": 670,
        "y": 200,
        "wires": [
            [
                "da7f0b446f4d827a",
                "8b48e4e1f260982a"
            ]
        ]
    },
    {
        "id": "ee6cefb5f2e28fb3",
        "type": "mongodb4",
        "z": "cb27b14e722bbe57",
        "clientNode": "d9e46b7c1ae5329a",
        "mode": "collection",
        "collection": "sensor_data",
        "operation": "updateOne",
        "output": "toArray",
        "maxTimeMS": "0",
        "handleDocId": false,
        "name": "",
        "x": 610,
        "y": 340,
        "wires": [
            [
                "0b2e3593513ee2e4",
                "3a931ad9e97855f2"
            ]
        ]
    },
    {
        "id": "b2bcb966eb7799e5",
        "type": "http in",
        "z": "cb27b14e722bbe57",
        "name": "Exercise 6 UPDATE (by Exercise 3)",
        "url": "/api/sensor",
        "method": "put",
        "upload": false,
        "skipBodyParsing": false,
        "swaggerDoc": "",
        "x": 180,
        "y": 340,
        "wires": [
            [
                "16db9e0ad8b38c37",
                "3a931ad9e97855f2"
            ]
        ]
    },
    {
        "id": "0b2e3593513ee2e4",
        "type": "http response",
        "z": "cb27b14e722bbe57",
        "name": "Response",
        "statusCode": "200",
        "headers": {},
        "x": 780,
        "y": 340,
        "wires": []
    },
    {
        "id": "3a931ad9e97855f2",
        "type": "debug",
        "z": "cb27b14e722bbe57",
        "name": "Debug 3",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "true",
        "targetType": "full",
        "statusVal": "",
        "statusType": "auto",
        "x": 420,
        "y": 420,
        "wires": []
    },
    {
        "id": "16db9e0ad8b38c37",
        "type": "function",
        "z": "cb27b14e722bbe57",
        "name": "Filter, Update",
        "func": "let filter = {\"sensor_id\": \"ESP32_01\"};\nlet update = {\"$set\": {\"humidity\": 0}};\n\nmsg.payload = [filter, update];\n\nreturn msg",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 430,
        "y": 340,
        "wires": [
            [
                "ee6cefb5f2e28fb3",
                "3a931ad9e97855f2"
            ]
        ]
    },
    {
        "id": "10754c70c85c35ec",
        "type": "mongodb4",
        "z": "cb27b14e722bbe57",
        "clientNode": "d9e46b7c1ae5329a",
        "mode": "collection",
        "collection": "sensor_data",
        "operation": "deleteMany",
        "output": "toArray",
        "maxTimeMS": "0",
        "handleDocId": false,
        "name": "",
        "x": 570,
        "y": 520,
        "wires": [
            [
                "08d8f8eafb58750e",
                "919292d5428741fb"
            ]
        ]
    },
    {
        "id": "fbedd4219e7a76db",
        "type": "http in",
        "z": "cb27b14e722bbe57",
        "name": "Exercise 6 DELETE (by Exercise 3)",
        "url": "/api/sensor",
        "method": "delete",
        "upload": false,
        "skipBodyParsing": false,
        "swaggerDoc": "",
        "x": 180,
        "y": 520,
        "wires": [
            [
                "2ba28a3e4708fe48",
                "919292d5428741fb"
            ]
        ]
    },
    {
        "id": "08d8f8eafb58750e",
        "type": "http response",
        "z": "cb27b14e722bbe57",
        "name": "Response",
        "statusCode": "200",
        "headers": {},
        "x": 740,
        "y": 520,
        "wires": []
    },
    {
        "id": "919292d5428741fb",
        "type": "debug",
        "z": "cb27b14e722bbe57",
        "name": "Debug 4",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "true",
        "targetType": "full",
        "statusVal": "",
        "statusType": "auto",
        "x": 420,
        "y": 600,
        "wires": []
    },
    {
        "id": "2ba28a3e4708fe48",
        "type": "function",
        "z": "cb27b14e722bbe57",
        "name": "Delete",
        "func": "msg.payload = {\"temperature\": 25.5};\n\nreturn msg",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 410,
        "y": 520,
        "wires": [
            [
                "10754c70c85c35ec",
                "919292d5428741fb"
            ]
        ]
    },
    {
        "id": "d990b99f85bb1287",
        "type": "comment",
        "z": "cb27b14e722bbe57",
        "name": "s: Succesfully, err: Error, rt: Reponse Time",
        "info": "",
        "x": 780,
        "y": 160,
        "wires": []
    },
    {
        "id": "e20653707a3cac2f",
        "type": "comment",
        "z": "cb27b14e722bbe57",
        "name": "s: Succesfully, err: Error, rt: Reponse Time",
        "info": "",
        "x": 700,
        "y": 300,
        "wires": []
    },
    {
        "id": "c953b0cb4c65a110",
        "type": "comment",
        "z": "cb27b14e722bbe57",
        "name": "s: Succesfully, err: Error, rt: Reponse Time",
        "info": "",
        "x": 680,
        "y": 480,
        "wires": []
    },
    {
        "id": "4a1920760fb20ac1",
        "type": "global-config",
        "env": [],
        "modules": {
            "node-red-contrib-mongodb4": "3.4.0"
        }
    }
]
