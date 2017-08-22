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