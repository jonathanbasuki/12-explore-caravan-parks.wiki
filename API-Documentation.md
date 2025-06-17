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
### Endpoint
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

Request:
```
{
    "username": "fkupnvj",
    "email": "fk@upnvj.ac.id",
    "password": "fk"
}
```

Response:
```
{
    "status": 201,
    "message": "User registered successfully!",
    "data": {
        "user_id": "08bd02f2-c5f9-49d8-85da-e022145e0cb7",
        "username": "fkupnvj",
        "email": "fk@upnvj.ac.id",
        "password_hash": "$2b$10$6wSkxHz7lZWntVMLoaDHEOkrd10bMSyDHDlRWsLGqv0vyC2mmP8qu",
        "updated_at": "2025-06-17T02:27:03.869Z",
        "created_at": "2025-06-17T02:27:03.869Z"
    }
}
```

## Review API
### Endpoint
1. GET `https://localhost:3000/saved`

Request Header:
```Authorization: Bearer {jwt}```

Response:
```
{
    "status": 200,
    "message": "Saved campsites fetched successfully!",
    "data": [
        {
            "saved_id": "22b26f34-8067-41af-9e1c-d912237a5c45",
            "campground_id": "232945",
            "campground_name": "EAGLE GLACIER CABIN",
            "campground_image": "https://cdn.recreation.gov/public/2024/10/02/18/04/232945_1a697523-41eb-441b-8945-6884e0d04607_700.jpeg",
            "date": "2025-06-17T02:15:32.000Z"
        },
        ...
    ]
}
```

2. POST `https://localhost:3000/reviews`

Request:
```
{
    "review_id": "fbc8da59-1b0f-11f0-8983-e00af634ae1c",
    "user_id": "e5f39bcd-1b07-11f0-8983-e00af634ae1c",
    "campground_id": "783154",
    "rating": 4,
    "comment": "Great experienced."
}
```

3. PUT `https://localhost:3000/reviews/{review_id}`

Request:
```
{
    "user_id": "{user_id}",
    "rating": 4.5,
    "comment": "Clean spots."
}
```

Response:
```
{
    "status": 200,
    "message": "Campground review updated successfully!",
    "data": {
        "review_id": "c0a230b9-0786-4da4-a1df-f9b3ead1ed1b",
        "updated_at": "2025-06-17T05:02:07.000Z"
    }
}
```

4. DELETE `https://localhost:3000/reviews/fbc8da59-1b0f-11f0-8983-e00af644ae1c`

Response:
```
{
    "status": 200,
    "message": "Campground review deleted successfully!"
}
```

## Booking API
### Endpoint
1. GET `https://localhost:3000/bookings`

Request Header:
```Authorization: Bearer {jwt}```

Response:
```
{
    "status": 200,
    "message": "Booking data fetched successfully!",
    "data": [
        {
            "booking_id": "7eadbd46-fa8a-4bb4-ab3b-bdfb5f532f53",
            "campground_id": "300013",
            "campground_name": "Rocky Mountain National Park Timed Entry-2020",
            "campground_image": "https://cdn.recreation.gov/public/2020/05/27/16/59/300013_64aea592-6bd7-42f9-9f37-19baab894944_1440.jpeg",
            "campground_address": "",
            "check_in": "2025-06-16",
            "check_out": "2025-06-18",
            "status": "Pending",
            "created_at": "2025-06-16T13:54:07.000Z",
            "updated_at": "2025-06-16T13:54:07.000Z"
        },
        ...
    ]
}
```

2. POST `http://localhost:3000/bookings`

Request:
```
{
    "campground_id": "300007",
    "check_in": "2025-04-01",
    "check_out": "2025-04-03"
}
```

3. PUT `http://localhost:3000/bookings/{booking_id}`

Request:
```
{
    "user_id": "636dc1f5-9a7c-4607-80b2-cf930aba7c5f",
    "check_in": "2025-04-01",
    "check_out": "2025-04-03",
    "status": "Canceled"
}
```

Response:
```
{
    "status": 200,
    "message": "Booking detail updated successfully!",
    "data": {
        "booking_id": "c33512d3-80fe-4eb5-b6c4-10baae5937b2",
        "updated_at": "2025-06-17T05:20:29.000Z"
    }
}
```

4. DELETE `http://localhost:3000/bookings/{booking_id}`

Request:
```

```