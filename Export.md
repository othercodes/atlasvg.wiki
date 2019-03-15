To export data just type:

```bash
php artisan atlasvg:export /path/to/export.json
```

The output will be something like this:

```json
[
    {
        "id": 1,
        "name": "Sample Mall",
        "description": "Some fake mall.",
        "map": "/application/resources/maps/b1.surroundings.svg",
        "levels": [
            {
                "id": 1,
                "name": "L1",
                "level": 1,
                "description": "Floor 1",
                "map": "/application/resources/maps/b1.l1.svg",
                "pointers": [
                    {
                        "id": 1,
                        "name": "Lorem ipsum dolor",
                        "meta": "Aliquam euismod leo justo, sit amet cursus justo aliquam et.",
                        "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam rhoncus vestibulum mauris, et elementum mi commodo ut.",
                        "top": 4,
                        "left": 15,
                        "room": 1.06,
                        "category": {
                            "id": 2,
                            "name": "Food",
                            "color": "#d63031"
                        }
                    }
                ]
            },
            {
                "id": 2,
                "name": "L2",
                "level": 2,
                "description": "Floor 2",
                "map": "/application/resources/maps/b1.l2.svg",
                "pointers": [
                    {
                        "id": 2,
                        "name": "Lorem ipsum dolor",
                        "meta": "Aliquam euismod leo justo, sit amet cursus justo aliquam et.",
                        "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam rhoncus vestibulum mauris, et elementum mi commodo ut.",
                        "top": 39,
                        "left": 4,
                        "room": 2.02,
                        "category": {
                            "id": 3,
                            "name": "Tech",
                            "color": "#6c5ce7"
                        }
                    }
                ]
            },
            {
                "id": 3,
                "name": "L3",
                "level": 3,
                "description": "Floor 3",
                "map": "/application/resources/maps/b1.l3.svg",
                "pointers": [
                    {
                        "id": 3,
                        "name": "Lorem ipsum dolor",
                        "meta": "Aliquam euismod leo justo, sit amet cursus justo aliquam et.",
                        "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam rhoncus vestibulum mauris, et elementum mi commodo ut.",
                        "top": 15,
                        "left": 14,
                        "room": 3.01,
                        "category": {
                            "id": 4,
                            "name": "Books",
                            "color": "#00cec9"
                        }
                    }
                ]
            }
        ]
    }
]
```