# Create Player

## endpoint
    /player/create

## method
    POST

## form data
- shortname : nama pendek (punggung) dari pemain
- fullname : nama lengkap dari pemain
- backnumber : nomor punggung dari pemain
- team_id : id team dari pemain
- height : tinggi dari pemain
- weight : berat dari pemain
- nation : kebangsaan pemain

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
    nation: "Argentina",
    team_id: 1,
    avatar: {
        small: ...,
        medium: ...,
        large: ...,
    }
}
```