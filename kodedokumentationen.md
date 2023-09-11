# Global variables
## dayData
* `Følgende skal gemmes i denne variabel:`
* `Array med data for hver time`
* `Properties:`
* `hour: number, time tal for data`
* `windSpeed: number, vind hastighed fra data`
* `windDirection: number, vind retning i grader`
* `weatherCode: number, fra data baseret på api vejr dokumentation`
* `sunRise: number, tidsslet fra data`
* `sunSet: number, tidsslet fra data`
* `rain: number, i procent fra data`
* `cloudCover: number, i procent fra data`
* `visibility: number, i meter fra data`




## weekData
* `Følgende skal gemmes i denne variabel:`
* `Array med data objekter for hver dag`
* `day: number, dato`
* `temperature: number, fra data`
* `weatherCode: number, fra data baseret på api vejr dokumentation`



##currentViewTime

# Functions
## initApp()
`www `
## locationData()
`www`

## fetchData()
* `Henter al brugbar data til vejrAPI fra https://open-meteo.com/.`
* `Kalder dataConversion med rå data, hvis ingen data kald error via catch`

## dataConversion()
* `Modater rawData`
* `Sender rawData til makeDayData() og opdatere dayData med resultatet`
* `Sender rawData til `

## makeDayData()
`www`

## makeWeekData()
`www`

## makeTempData()
`www`

## makeWeatherTypeData()
`www`

## makeWindSpeedData()
`www`

## makeSunsetData()
`www`