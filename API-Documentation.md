## Campground API
### Endpoint
1. **GET** ```https://localhost:3000/api/campgrounds?state={keyword}&page=1&limit=10```
Response:
```
{
    "status": 200,
    "message": "Campground lists fetched successfully!",
    "metadata": {
        "total_data": 1954,
        "limit": 10,
        "offset": 0,
        "page": 1,
        "total_page": 196
    },
    "data": [
        {
            "id": "203819",
            "name": "Coleman National Fish Hatchery",
            "description": "Coleman National Fish Hatchery, located in Anderson, California, is the largest salmon hatchery in the contiguous 48 US states.  Each year the hatchery raises over 13 million Chinook salmon and approximately 600,000 steelhead.  Imagine feeding 842 metric tons of fish food per year! The Coleman NFH was established in 1942 to mitigate the loss of natural salmon spawning grounds as a result of the construction of Shasta and Keswick Dams",
            "coordinates": [
                -122.14294,
                40.39984
            ],
            "directions": "The hatchery is located beside Battle Creek, about 11 miles SE of Anderson, California. Turn E off Interstate 5 at Deschutes Road, then drive 2 miles, turn right onto Balls Ferry Road, drive 3 miles, turn left on A-17, drive 1 mile to Balls Ferry Bridge on Sacramento River, turn right, drive 1- 1/2 miles then turn left at the next road and drive to the station entrance sign.",
            "email": " brett_galyean@fws.gov",
            "phone": "(530) 365-8622",
            "media_urls": [
                "https://cdn.recreation.gov/public/2020/06/17/20/24/c8cc21e8-0eeb-45a6-8682-b60647cd806c.jpeg"
            ]
        },
        ...
    ]
}
```

2. **GET** ```https://localhost:3000/api/campgrounds/{campground_id}```
Response:
```
{
    "status": 200,
    "message": "Campground details retrieved successfully!",
    "data": {
        "id": "203819",
        "name": "Coleman National Fish Hatchery",
        "description": "Coleman National Fish Hatchery, located in Anderson, California, is the largest salmon hatchery in the contiguous 48 US states.  Each year the hatchery raises over 13 million Chinook salmon and approximately 600,000 steelhead.  Imagine feeding 842 metric tons of fish food per year! The Coleman NFH was established in 1942 to mitigate the loss of natural salmon spawning grounds as a result of the construction of Shasta and Keswick Dams",
        "address": "",
        "latitute": 40.39984,
        "longitude": -122.14294,
        "directions": "The hatchery is located beside Battle Creek, about 11 miles SE of Anderson, California. Turn E off Interstate 5 at Deschutes Road, then drive 2 miles, turn right onto Balls Ferry Road, drive 3 miles, turn left on A-17, drive 1 mile to Balls Ferry Bridge on Sacramento River, turn right, drive 1- 1/2 miles then turn left at the next road and drive to the station entrance sign.",
        "email": " brett_galyean@fws.gov",
        "phone": "(530) 365-8622",
        "media_urls": [
            "https://cdn.recreation.gov/public/2020/06/17/20/24/c8cc21e8-0eeb-45a6-8682-b60647cd806c.jpeg"
        ]
    }
}
```

## User API
1. GET ```https://localhost:3000/users```
Response:
``` 
{
    "status": 200,
    "message": "User data fetched successfully!",
    "data": [
        {
            "user_id": "53609e4f-3bbc-488e-84d1-542264271c8b",
            "username": "test",
            "email": "test@gmail.com",
            "created_at": "2025-04-20T17:36:20.000Z"
        },
        {
            "user_id": "636dc1f5-9a7c-4607-80b2-cf930aba7c5f",
            "username": "fikupnvj",
            "email": "fik@upnvj.ac.id",
            "created_at": "2025-04-18T20:49:43.000Z"
        },
        {
            "user_id": "87a21165-284b-4776-a454-e5caebaae999",
            "username": "febupnvj",
            "email": "feb@upnvj.ac.id",
            "created_at": "2025-04-18T18:59:41.000Z"
        },
        {
            "user_id": "d4834b61-c54b-469f-a89d-a4729d7257e9",
            "username": "fikesupnvj",
            "email": "fikes@upnvj.ac.id",
            "created_at": "2025-04-20T12:35:50.000Z"
        }
    ]
}
```
2. GET ```https://localhost:3000/users/{user_uuid}```
Response:
```
{
    "status": 200,
    "message": "User details fetched successfully!",
    "data": {
        "user_id": "636dc1f5-9a7c-4607-80b2-cf930aba7c5f",
        "username": "fikupnvj",
        "email": "fik@upnvj.ac.id",
        "created_at": "2025-04-18T20:49:43.000Z"
    }
}
```
3. POST ```https://localhost:3000/users```

Response:
```
```
2. PUT ```https://localhost:3000/users/{user_uuid}```
Response:
```
```
2. DELETE ```https://localhost:3000/users/{user_uuid}```'