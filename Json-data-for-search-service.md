```
Movie:{
"movieName":"String",
"synopsis":"String",
"cast":"String",
"director":"String",
"language":"String",
"genre":"String",
"releaseDate":"Date",
"duration":"String",
"reviews":"String",
"ratings":"long",
"poster":"String",
"theatres":"List<Object>"
}

City:{
"cityName":"String",
"movie":<("
{
"movieName":"String",
"synopsis":"String",
"cast":"String",
"director":"String",
"language":"String",
"genre":"String",
"releaseDate":"Date",
"duration":"String",
"reviews":"String",
"ratings":"long",
"poster":"String",
"theatres":"Object"
})>
",
"theatre":"
<({
 "theaterId":"String",
 "theaterName":"String",
 "theaterCity":"String",
 "theaterAddress":"String",
 "theaterCategory":"String[]",
 "noOfSeats":"String[]"
})>
"
}

Theatre:
{
 "theaterId":"String",
 "theaterName":"String",
 "theaterCity":"String",
 "theaterAddress":"String",
 "theaterCategory":"String[]",
 "noOfSeats":"String[]"
}


Shows:
{
"showTime":"String[]",
"ticketPrice":"String"
}

```

