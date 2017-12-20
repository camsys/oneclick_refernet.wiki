# OneclickRefernet API Calls

## Categories

### Sample Request

GET ```http://localhost:3000/api/v2/oneclick_refernet/categories```

### Sample Response

```
[
    {
        "code": "housing",
        "name": "Housing",
        "service_count": 781
    },
    {
        "code": "financial_aid_clothing_and_material_goods",
        "name": "Financial Aid, Clothing and Material Goods",
        "service_count": 1004
    },
    {
        "code": "food_and_transportation",
        "name": "Food and Transportation",
        "service_count": 505
    }
]
```


## SubCategories

### Sample Request

GET ```http://localhost:3000/api/v2/oneclick_refernet/sub_categories?category=education_and_employment```


### Sample Response

```
[
    {
        "code": "child_care_and_early_education_services",
        "name": "Child Care and Early Education Services",
        "service_count": 158
    },
    {
        "code": "educational_institutions_schools_and_programs",
        "name": "Educational Institutions, Schools and Programs",
        "service_count": 72
    },
    {
        "code": "adult_education",
        "name": "Adult Education",
        "service_count": 75
    }
]
```


## SubSubCategories

### Sample Request

GET ```http://localhost:3000/api/v2/oneclick_refernet/sub_sub_categories?sub_category=child_care_and_early_education_services```


### Sample Response

```
[
    {
        "code": "preschools",
        "name": "Preschools",
        "service_count": 36
    },
    {
        "code": "head_start",
        "name": "Head Start",
        "service_count": 6
    },
    {
        "code": "early_intervention_for_children_with_disabilities_delays",
        "name": "Early Intervention for Children With Disabilities/Delays",
        "service_count": 19
    }
]
```


## Show Category/SubCategory/SubSubCategory

Get details for a single category, subcategory, or subsubcategory by passing its code at the end of the URL.

### Sample Request

GET ```http://localhost:3000/api/v2/oneclick_refernet/categories/housing```
GET ```http://localhost:3000/api/v2/oneclick_refernet/sub_categories/child_care_and_early_education_services```
GET ```http://localhost:3000/api/v2/oneclick_refernet/sub_sub_categories/veterans_affairs_medical_centers ```

### Sample Response

```
{
    "code": "veterans_affairs_medical_centers",
    "name": "Veterans Affairs Medical Centers",
    "service_count": 5
}
```


## Services

### Sample Request

GET ```http://localhost:3000/api/v2/oneclick_refernet/services?sub_sub_category=preschools&lat=28.539750&lng=-81.371424```

_Note_: The lat,lng are optional parameters.  Including them will return driving times and transit times to each service.

### Sample Response

```
[
   {
        "id": 12058,
        "refernet_id": 33190,
        "agency_name": "EARLY LEARNING COALITION OF THE NATURE COAST",
        "site_name": "EARLY LEARNING COALITION OF THE NATURE COAST - CHIEFLAND",
        "lat": 29.4800139988229,
        "lng": -82.858621135249,
        "address": "117 NE 1st Street, Chiefland, FL 32626",
        "url": "http://www.elc-naturecoast.org",
        "display_url": "http://www.elc-naturecoast.org",
        "phone": null,
        "description": "Prepares four-year-olds for kindergarten and continued educational success.",
        "drive_time": null,
        "transit_time": null
    },
    {
        "id": 12059,
        "refernet_id": 33190,
        "agency_name": "EARLY LEARNING COALITION OF THE NATURE COAST",
        "site_name": "EARLY LEARNING COALITION OF THE NATURE COAST - CRYSTAL RIVER",
        "lat": 28.8677071,
        "lng": -82.581399,
        "address": "382 N Suncoast Boulevard, Crystal River, FL 34429",
        "url": "http://www.elc-naturecoast.org",
        "display_url": "www.elc-naturecoast.org",
        "phone": null,
        "description": "Prepares four-year-olds for kindergarten and continued educational success.",
        "drive_time": null,
        "transit_time": null
    }
]
```

## Service Details
Returns details of a particular service based on its ReferNET location_id and service_id

### Sample Request
GET ```http://localhost:3000/api/v2/services/details?location_id=31857&service_id=14087&locale=es```

### Sample Response
Returns service JSON in same format as services call.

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