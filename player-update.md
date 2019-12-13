# Update player

## endpoint
    /player/update/<int:player_id>

## method
    PUT

## form input 
- shortname: nama punggung dari pemain
- fullname: nama lengkap dari pemain
- backnumber: nomor punggung dari pemain
- height: tinggi badan pemain
- weight: berat badan pemain
- team_id: id team dari pemain
- nation: kebangsaan dari pemain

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
}
```