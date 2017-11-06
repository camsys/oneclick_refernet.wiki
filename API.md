# OneclickRefernet API Calls

## Categories

### Sample Request

GET ```http://localhost:3000/api/v2/oneclick_refernet/categories```

### Sample Response

```
[
    {
        "name": "Housing",
        "service_count": 760
    },
    {
        "name": "Financial Aid, Clothing and Material Goods",
        "service_count": 927
    },
    {
        "name": "Food and Transportation",
        "service_count": 479
    },
    {
        "name": "Disaster and Emergency Services",
        "service_count": 417
    },
    {
        "name": "Legal, Tax and Immigration Services",
        "service_count": 192
    },
    {
        "name": "Education and Employment",
        "service_count": 499
    },
    {
        "name": "Health and Medical Care",
        "service_count": 811
    },
    {
        "name": "Health Insurance, Medicaid and Medicare",
        "service_count": 59
    },
    {
        "name": "Mental Health and Substance Abuse",
        "service_count": 535
    },
    {
        "name": "Consumer and Public Safety",
        "service_count": 247
    },
    {
        "name": "Community, Children and Elder Services",
        "service_count": 1127
    },
    {
        "name": "Military Personnel",
        "service_count": 613
    }
]
```


## SubCategories

### Sample Request

GET ```http://localhost:3000/api/v2/oneclick_refernet/sub_categories?category=Military Personnel```


### Sample Response

```
[
    {
        "name": "Financial Assistance",
        "service_count": 48
    },
    {
        "name": "Benefits Assistance",
        "service_count": 94
    },
    {
        "name": "Reintegration Support and Mental Health Care",
        "service_count": 28
    },
    {
        "name": "Housing",
        "service_count": 248
    },
    {
        "name": "Medical Services",
        "service_count": 195
    }
]
```


## SubSubCategories

### Sample Request

GET ```http://localhost:3000/api/v2/oneclick_refernet/sub_sub_categories?sub_category=Financial Assistance```


### Sample Response

```
[
    {
        "name": "Water Service Payment Assistance * Veterans",
        "service_count": 5
    },
    {
        "name": "Undesignated Temporary Financial Assistance * Veterans",
        "service_count": 5
    },
    {
        "name": "Undesignated Temporary Financial Assistance * Active Military",
        "service_count": 4
    },
    {
        "name": "Rental Deposit Assistance * Veterans",
        "service_count": 6
    },
    {
        "name": "Rent Payment Assistance * Veterans",
        "service_count": 10
    },
    {
        "name": "Personal Financial Counseling * Veterans",
        "service_count": 2
    },
    {
        "name": "Mortgage Payment Assistance * Veterans",
        "service_count": 2
    },
    {
        "name": "Electric Service Payment Assistance * Veterans",
        "service_count": 10
    },
    {
        "name": "At Risk/Homeless Housing Related Assistance Programs * Veterans",
        "service_count": 4
    }
]
```


## Services

### Sample Request

GET ```http://localhost:3000/api/v2/oneclick_refernet/services?sub_sub_category=At Risk/Homeless Housing Related Assistance Programs * Veterans&lat=28.539750&lng=-81.371424```

_Note_: The lat,lng are optional parameters.  Including them will return driving times and transit times to each service.

### Sample Response

```
[
   {
      "service_id":null,
      "agency_name":"SOCIETY OF SAINT VINCENT DE PAUL SOUTH PINELLAS",
      "site_name":"SOCIETY OF SAINT VINCENT DE PAUL SOUTH PINELLAS",
      "lat":28.2504381307139,
      "lng":-82.7197859337115,
      "address":"6321 Grand Boulevard, New Port Richey, FL 34652",
      "drive_time":8411,
      "transit_time":null
   },
   {
      "service_id":null,
      "agency_name":"SOCIETY OF SAINT VINCENT DE PAUL SOUTH PINELLAS",
      "site_name":"SOCIETY OF SAINT VINCENT DE PAUL SOUTH PINELLAS - POLK",
      "lat":28.0104548,
      "lng":-81.9250347,
      "address":"1959 E Edgewood Drive, Suite 102, Lakeland, FL 33803",
      "drive_time":3996,
      "transit_time":8792
   },
   {
      "service_id":null,
      "agency_name":"MERIDIAN BEHAVIORAL HEALTHCARE",
      "site_name":"MERIDIAN BEHAVIORAL HEALTHCARE - VETERANS SERVICES",
      "lat":29.6652538,
      "lng":-82.3388186,
      "address":"1405 Northwest 13th Street, Suite E, Gainesville, FL 32608",
      "drive_time":7369,
      "transit_time":null
   },
   {
      "service_id":null,
      "agency_name":"FAMILY ENDEAVORS",
      "site_name":"FAMILY ENDEAVORS - GAINESVILLE",
      "lat":29.6897944,
      "lng":-82.4038331,
      "address":"5800 Northwest 39th Avenue, Suite 102, Gainesville, FL 32606",
      "drive_time":7028,
      "transit_time":12282
   }
]
```

## Keyword Search

### Request

GET ```http://localhost:3000/api/v2/oneclick_refernet/search?term=```

_term_ param is a string to search across categories and service text fields.

#### Sample Request

GET ```http://localhost:3000/api/v2/oneclick_refernet/search?term=health```

### Response

Responses come in a _results_ array of response hashes. Each response hash contains:
_id_ the result record's id;
_type_ which is the name of the model class of the result record;
_label_ display string for the result (typically the name of the record); and
_result_ a hash of the result record.

Maximum of 20 results will be returned.

#### Sample Response

```
{
    "results": [
        {
            "id": 19,
            "type": "OneclickRefernet::Category",
            "label": "Health and Medical Care",
            "result": {
                "name": "Health and Medical Care",
                "service_count": 809
            }
        },
        {
            "id": 101,
            "type": "OneclickRefernet::SubCategory",
            "label": "Mental Health Care Services",
            "result": {
                "name": "Mental Health Care Services",
                "service_count": 95
            }
        },
        {
            "id": 499,
            "type": "OneclickRefernet::SubSubCategory",
            "label": "Health Insurance Premium Assistance",
            "result": {
                "name": "Health Insurance Premium Assistance",
                "service_count": 1
            }
        },
        {
            "id": 3014,
            "type": "OneclickRefernet::Service",
            "label": "ASPIRE HEALTH PARTNERS - THE HACIENDA",
            "result": {
                "id": 3014,
                "refernet_id": 43249,
                "agency_name": "ASPIRE HEALTH PARTNERS",
                "site_name": "ASPIRE HEALTH PARTNERS - THE HACIENDA",
                "lat": 28.699077,
                "lng": -81.3332612,
                "address": "225 Wayman Street, Longwood, FL 32750",
                "url": "http://www.aspirehealthpartners.com",
                "display_url": "www.aspirehealthpartners.com",
                "phone": null,
                "description": "12 unit HUD apartment complex for those dealing with persistent mental health issues. Monitored by case managers and the housing coordinator.\r\n\r\n"
            }
        }
    ]
}
```