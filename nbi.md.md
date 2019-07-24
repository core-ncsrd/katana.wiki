# North Bound Interface REST APIs
You can reach Katana Slice Manager at **[http://<katana_ip>:8000](http://<katana_ip>:8000)** using the REST APIs listed below:
> Each data file is a link to a demo file

## Network Slice
### Available APIs

| Method | URI | Data | Description |
| ------ | ------ | ------ | ------ |
| GET | /api/slice | - | Returns a list of slices and their details | 
| GET | /api/slice/<slice_id> | - | Returns the details of specific slice |
| POST| /api/slice | [slice example file](https://github.com/medianetlab/katana/blob/master/NBI-Templates/slice_example.json) | Adds a new network slice |
| GET | /api/slice/<slice_id>/time | - | Returns Deployment time report |

### Examples
```
echo $(curl -X POST -H "Content-Type: application/json" -d @slice_example.json http://10.100.129.104:8000/api/slice)

b8a8465d-3499-458c-bfda-5610e5dab8f1
```
```
curl -XGET  http://10.100.129.104:8000/api/slice | python -m json.tool

[
    {
        "_id": "b8a8465d-3499-458c-bfda-5610e5dab8f1",
        "created_at": 1559819045.742592,
        "nsi": {
            "description": "test-slice",
            "id": "test-slice",
            "name": "test-slice",
            "nsd-ref": [
                {
                    "id": "a9ac7f6e-9b44-4f99-860b-db4c94794b4d",
                    "name": "vepc",
                    "short-name": "vepc"
                }
            ],
            "radio-ref": {
                "location": "minilab"
            },
            "short-name": "test-slice",
            "type": "embb",
            "wim-ref": {
                "bidirectional": true,
                "endpoint-segment": [
                    {
                        "ip": "10.201.0.101",
                        "service_id": "enodeb",
                        "service_name": "enodeb"
                    },
                    {
                        "service_id": "internet",
                        "service_name": "enodeb"
                    }
                ],
                "link_params": {
                    "bw": "N",
                    "latency": "N"
                },
                "topology": "ELAN"
            }
        },
        "status": "Activation"
    }
]
```
```
http://10.100.129.104:8000/api/slice/b8a8465d-3499-458c-bfda-5610e5dab8f1

[
    {
        "_id": "b8a8465d-3499-458c-bfda-5610e5dab8f1",
        "created_at": 1559819045.742592,
        "nsi": {
            "description": "test-slice",
            "id": "test-slice",
            "name": "test-slice",
            "nsd-ref": [
                {
                    "id": "a9ac7f6e-9b44-4f99-860b-db4c94794b4d",
                    "name": "vepc",
                    "short-name": "vepc"
                }
            ],
            "radio-ref": {
                "location": "minilab"
            },
            "short-name": "test-slice",
            "type": "embb",
            "wim-ref": {
                "bidirectional": true,
                "endpoint-segment": [
                    {
                        "ip": "10.201.0.101",
                        "service_id": "enodeb",
                        "service_name": "enodeb"
                    },
                    {
                        "service_id": "internet",
                        "service_name": "enodeb"
                    }
                ],
                "link_params": {
                    "bw": "N",
                    "latency": "N"
                },
                "topology": "ELAN"
            }
        },
        "status": "Activation"
    }
]
```

## Registered End-to-End Services
### Available APIs

| Method | URI | Data | Description |
| ------ | ------ | ------ | ------ |
| GET | /api/service | - | Returns a list of registered services and their details | 
| GET | /api/service/<service_id> | - | Returns the details of specific service |
| POST| /api/service | [service Config file](https://github.com/medianetlab/katana/blob/master/Config-files/service.json) | Add a new registered service |
| DELETE | /api/service/<service_id> | - | Removes a registered service |
| PUT | /api/service/<service_id> | [service Config file](https://github.com/medianetlab/katana/blob/master/Config-files/service.json) | Updates a registered service |

### Examples
```
echo $(curl -X POST -H "Content-Type: application/json" -d @service.json http://10.100.129.104:8000/api/service)

['a05ee3e5-e19a-4b43-8d3c-b0e70bfd4380', 'c772c4c9-99e4-4a17-bf62-1e5ee44cfff8']
```
```
curl -XGET  http://10.100.129.104:8000/api/service | python -m json.tool

[
    {
        "_id": "a05ee3e5-e19a-4b43-8d3c-b0e70bfd4380",
        "created_at": 1559817804.16811,
        "name": "NCSRD_embb",
        "ns": [
            {
                "location": "core",
                "name": "vepc",
                "naps": [
                    "ens1",
                    "ens2"
                ]
            },
            {
                "location": "core",
                "name": "firewall",
                "naps": [
                    "ens1"
                ],
                "ns_graph": [
                    [
                        {
                            "nap": 1,
                            "ns": "end_point"
                        },
                        {
                            "nap": "ens1",
                            "ns": "firewall"
                        },
                        {
                            "nap": "ens1",
                            "ns": "vepc"
                        },
                        {
                            "nap": "ens2",
                            "ns": "vepc"
                        },
                        {
                            "nap": 2,
                            "ns": "end_point"
                        }
                    ]
                ]
            }
        ],
        "type": "embb"
    },
    {
        "_id": "c772c4c9-99e4-4a17-bf62-1e5ee44cfff8",
        "created_at": 1559817804.1681461,
        "name": "NCSRD_urllc",
        "ns": [
            {
                "location": "minilab",
                "name": "vepc",
                "naps": [
                    "ens1",
                    "ens2"
                ]
            }
        ],
        "ns_graph": [
            [
                {
                    "nap": 1,
                    "ns": "end_point"
                },
                {
                    "nap": "ens1",
                    "ns": "vepc"
                },
                {
                    "nap": "ens2",
                    "ns": "vepc"
                },
                {
                    "nap": 2,
                    "ns": "end_point"
                }
            ]
        ],
        "type": "urllc"
    }
]

```
```
curl -XGET  http://10.100.129.104:8000/api/service/"c772c4c9-99e4-4a17-bf62-1e5ee44cfff8" | python -m json.tool

{
    "_id": "c772c4c9-99e4-4a17-bf62-1e5ee44cfff8",
    "created_at": 1559817804.1681461,
    "name": "NCSRD_urllc",
    "ns": [
        {
            "location": "minilab",
            "name": "vepc",
            "naps": [
                "ens1",
                "ens2"
            ]
        }
    ],
    "ns_graph": [
        [
            {
                "nap": 1,
                "ns": "end_point"
            },
            {
                "nap": "ens1",
                "ns": "vepc"
            },
            {
                "nap": "ens2",
                "ns": "vepc"
            },
            {
                "nap": 2,
                "ns": "end_point"
            }
        ]
    ],
    "type": "urllc"
}
```

## NFVO
### Available APIs

| Method | URI | Data | Description |
| ------ | ------ | ------ | ------ |
| GET | /api/nfvo | - | Returns a list of NFVO and their details | 
| GET | /api/nfvo/<nfvo_id> | - | Returns the details of specific NFVO |
| POST| /api/nfvo | [NFVO Config file](https://github.com/medianetlab/katana/blob/master/Config-files/nfvo.json) | Add a new NFVO instance |
| DELETE | /api/nfvo/<nfvo_id> | - | Removes an NFVO instance |
| PUT | /api/nfvo/<nfvo_id> | [NFVO Config file](https://github.com/medianetlab/katana/blob/master/Config-files/nfvo.json) | Updates a registered NFVO info |

### Examples
```
echo $(curl -X POST -H "Content-Type: application/json" -d @nfvo.json http://10.100.129.104:8000/api/nfvo)

98e1b60e-7d2f-491e-9341-3b464243c408
```
```
curl -XGET  http://10.100.129.104:8000/api/nfvo | python -m json.tool

{
    "_id": "98e1b60e-7d2f-491e-9341-3b464243c408",
    "config": {
        "network": "flat",
        "network-mode": "provider",
        "wim-sap": "wim-name-1"
    },
    "created_at": 1559818152.5329616,
    "description": "This is a real NFVO to be added",
    "location": "rack-5, NCSRD",
    "name": "nfvo-real-osm",
    "nfvoip": "10.200.64.55",
    "nfvopassword": "********",
    "nfvousername": "********",
    "tenantname": "admin",
    "token_id": "Qe3mVpzv1ARbZ4Yvp3vFKmyfyvalGSs2",
    "type": "OSM",
    "version": "5"
}
```
```
curl -XGET  http://10.100.129.104:8000/api/nfvo/98e1b60e-7d2f-491e-9341-3b464243c408 | python -m json.tool

{
    "_id": "98e1b60e-7d2f-491e-9341-3b464243c408",
    "config": {
        "network": "flat",
        "network-mode": "provider",
        "wim-sap": "wim-name-1"
    },
    "created_at": 1559818152.5329616,
    "description": "This is a real NFVO to be added",
    "location": "rack-5, NCSRD",
    "name": "nfvo-real-osm",
    "nfvoip": "10.200.64.55",
    "nfvopassword": "********",
    "nfvousername": "********",
    "tenantname": "admin",
    "token_id": "Qe3mVpzv1ARbZ4Yvp3vFKmyfyvalGSs2",
    "type": "OSM",
    "version": "5"
}

```

## WIM
### Available APIs

| Method | URI | Data | Description |
| ------ | ------ | ------ | ------ |
| GET | /api/wim | - | Returns a list of WIM and their details | 
| GET | /api/wim/<wim_id> | - | Returns the details of specific WIM |
| POST| /api/wim | [WIM Config file](https://github.com/medianetlab/katana/blob/master/Config-files/wim.json) | Add a new WIM instance |
| DELETE | /api/wim/<wim_id> | - | Removes a WIM instance |
| PUT | /api/wim/<wim_id> | [WIM Config file](https://github.com/medianetlab/katana/blob/master/Config-files/wim.json) | Updates a registered WIM info |

### Examples
```
echo $(curl -X POST -H "Content-Type: application/json" -d @wim.json http://10.100.129.104:8000/api/wim)

b655bb43-bafc-4271-b3f4-9265f3d89711
```
```
curl -XGET  http://10.100.129.104:8000/api/wim | python -m json.tool

[
    {
        "_id": "b655bb43-bafc-4271-b3f4-9265f3d89711",
        "created_at": 1559818349.5475748,
        "description": "Athens Platform WIM",
        "name": "tnm-wim",
        "url": "http://10.30.0.190:8000"
    }
]
```
```
curl -XGET  http://10.100.129.104:8000/api/wim/b655bb43-bafc-4271-b3f4-9265f3d89711 | python -m json.tool

{
    "_id": "b655bb43-bafc-4271-b3f4-9265f3d89711",
    "created_at": 1559818349.5475748,
    "description": "Athens Platform WIM",
    "name": "tnm-wim",
    "url": "http://10.30.0.190:8000"
}
```

## VIM
### Available APIs

| Method | URI | Data | Description |
| ------ | ------ | ------ | ------ |
| GET | /api/vim | - | Returns a list of VIM and their details | 
| GET | /api/vim/<vim_id> | - | Returns the details of specific VIM |
| POST| /api/vim | [VIM Config file](https://github.com/medianetlab/katana/blob/master/Config-files/vim.json) | Add a new VIM instance |
| DELETE | /api/vim/<vim_id> | - | Removes a VIM instance |
| PUT | /api/vim/<vim_id> | [VIM Config file](https://github.com/medianetlab/katana/blob/master/Config-files/vim.json) | Updates a registered VIM info |

### Examples
```
echo $(curl -X POST -H "Content-Type: application/json" -d @vim.json http://10.100.129.104:8000/api/vim)

c74dbbb7-c092-487c-9fbc-87b3cc96d86e
```
```
curl -XGET  http://10.100.129.104:8000/api/vim | python -m json.tool

[
    {
        "_id": "c74dbbb7-c092-487c-9fbc-87b3cc96d86e",
        "admin_project_name": "admin",
        "auth_url": "http://10.200.64.2:5000/v3/",
        "created_at": 1559818553.571605,
        "description": "This is a real VIM to be added",
        "location": "core",
        "name": "core_vim_1",
        "nap": [
            {
                "dpid": "NonSDN",
                "id": "eno2"
            },
            {
                "dpid": "NonSDN",
                "id": "eno3"
            },
            {
                "dpid": "Celtics",
                "id": "eno4",
                "ports": [
                    "11",
                    "12"
                ]
            }
        ],
        "password": "*******",
        "type": "openstack",
        "username": "*******",
        "version": "Queens"
    }
]
```
```
curl -XGET  http://10.100.129.104:8000/api/vim/c74dbbb7-c092-487c-9fbc-87b3cc96d86e | python -m json.tool

{
    "_id": "c74dbbb7-c092-487c-9fbc-87b3cc96d86e",
    "admin_project_name": "admin",
    "auth_url": "http://10.200.64.2:5000/v3/",
    "created_at": 1559818553.571605,
    "description": "This is a real VIM to be added",
    "location": "core",
    "name": "core_vim_1",
    "nap": [
        {
            "dpid": "NonSDN",
            "id": "eno2"
        },
        {
            "dpid": "NonSDN",
            "id": "eno3"
        },
        {
            "dpid": "Celtics",
            "id": "eno4",
            "ports": [
                "11",
                "12"
            ]
        }
    ],
    "password": "*******",
    "type": "openstack",
    "username": "*******",
    "version": "Queens"
}

```

## EMS
### Available APIs

| Method | URI | Data | Description |
| ------ | ------ | ------ | ------ |
| GET | /api/ems | - | Returns a list of EMS and their details | 
| GET | /api/ems/<ems_id> | - | Returns the details of specific EMS |
| POST| /api/ems | [EMS Config file](https://github.com/medianetlab/katana/blob/master/Config-files/ems.json) | Add a new EMS instance |
| DELETE | /api/ems/<ems_id> | - | Removes a EMS instance |
| PUT | /api/ems/<ems_id> | [EMS Config file](https://github.com/medianetlab/katana/blob/master/Config-files/ems.json) | Updates a registered EMS info |

### Examples
```
echo $(curl -X POST -H "Content-Type: application/json" -d @ems.json http://10.100.129.104:8000/api/ems)

e14c9416-e3f1-45e9-9fdc-d397d4aecb8f
```
```
curl -XGET  http://10.100.129.104:8000/api/ems | python -m json.tool

[
    {
        "_id": "e14c9416-e3f1-45e9-9fdc-d397d4aecb8f",
        "created_at": 1559818753.2394924,
        "description": "Athens Platform EMS",
        "name": "athens_ems",
        "url": "http://10.30.0.171:5000"
    }
]

```
```
curl -XGET  http://10.100.129.104:8000/api/ems/e14c9416-e3f1-45e9-9fdc-d397d4aecb8f | python -m json.tool

[
    {
        "_id": "e14c9416-e3f1-45e9-9fdc-d397d4aecb8f",
        "created_at": 1559818753.2394924,
        "description": "Athens Platform EMS",
        "name": "athens_ems",
        "url": "http://10.30.0.171:5000"
    }
]
```
