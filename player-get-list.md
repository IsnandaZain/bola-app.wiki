# Get player list

## endpoint
    /player

## method
    GET

## query parameter
- page : page result dipilih
- count : jumlah result per page
- team_id : id team yang akan diliat list pemainnya


## success response
```
{
    status: 200,
    has_next: true,
    has_false: false,
    total: 2,
    result: [
        {
            id: 1,
            shortname: "Messi",
            fullname: "Lionel Messi",
            backnumber: 10,
            height: 160,
            weight: 55,
            nation: "Argentina",
            team_id: 1,
            avatar: {
                small: ...,
                medium: ...,
                large: ...,
            }
        },
        {
            id: 1,
            shortname: "C Ronaldo",
            fullname: "Cristiano Ronaldo",
            backnumber: 7,
            height: 178,
            weight: 70,
            nation: "Portugal",
            team_id: 2,
            avatar: {
                small: ...,
                medium: ...,
                large: ...,
            }
        }
    ]
}
```