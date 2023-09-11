# Global variables
## dayData
`<pre>
Skriv hvad der ønskes gemt i variablen eks. data fra api... format kommer senere
Array med data for hver time.
Properties:
hour: number, time tal for data.
temperature: number. fra data.
feelsLike: number, feels like temp fra data.
sunHeight: numver, fra 0.0 til 1 - solhøjde.
windSpeed: number, vind hastighed fra data.
windDirection: nunmer, vind retning i grader. 
weatherCode: number, fra data baseret på int. weather codes.`
* `Følgende skal gemmes i denne variabel:`
* `Array med data for hver time`
* `Properties:`
* `hour: number, time tal for data`
* `temperature: number, fra data`
* `windSpeed: number, vind hastighed fra data`
* `windDirection: number,`


## weekData
* `Følgende skal gemmes i denne variabel:`
* `Array med data objekter for hver dag`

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
* `Sender `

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