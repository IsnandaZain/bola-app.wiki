# Get player

## endpoint
    /player/<int: player_id>

## method
    GET

## success response
```
{
    status: 200,
    id: 1,
    shortname: "Messi",
    fullname: "Lionel Messi",
    backnumber: 10,
    height: 160,
    weight: 55,
    team_id: 1,
    nation: "Argentina",
    avatar: {
        small: ...,
        medium: ...,
        large: ...,
    }
}
```