# Global variables
## dayData
* `Følgende skal gemmes i denne variabel:`
* `Array med data for hver time`
* `Properties:`
* `hour: number, time tal for data`
* `temperature: number, fra data`
* `weatherCode: number, fra data baseret på api vejr dokumentation`
* `rain: number, i procent fra data`
* `cloudCover: number, i procent fra data`
* `visibility: number, i meter fra data`




## weekData
* `Følgende skal gemmes i denne variabel:`
* `Array med data objekter for hver dag`
* `Properties:`
* `day: number, dato`
* `temperature: number, fra data`
* `weatherCode: number, fra data baseret på api vejr dokumentation`

## tempData
* `Følgende skal gemmes i denne variabel:`
* `Array med data for hver time`
* `Properties:`
* `temperature: number, fra data`
* `humitity: number, i procent fra data`


## weatherTypeData
* `Følgende skal gemmes i denne variabel:`
* `Array med data for hver time`
* `Properties:`
* `weatherCode: number, fra data baseret på api vejr dokumentation`

## windSpeedData
* `Følgende skal gemmes i denne variabel:`
* `Array med data for hver time`
* `Properties:`
* `windSpeed: number, vind hastighed fra data`
* `windDirection: number, vind retning i grader`

## sunData
* `Følgende skal gemmes i denne variabel:`
* `Array med data for hver time`
* `Properties:`
* `sunRise: number, tidsslet fra data`
* `sunSet: number, tidsslet fra data`

## currentViewTime

# Functions
## initApp()
`www `

## locationData()
* `www`

## fetchData()
* `Henter al brugbar data til vejrAPI fra https://open-meteo.com/.`
* `Kalder dataConversion med rå data, hvis ingen data kald error via catch`

## dataConversion()
* `Modater rawData`
* `Sender rawData til makeDayData() og opdatere dayData med resultatet`
* `Sender rawData til makeWeekData() og opdatere weekData med resultatet`
* `Sender rawData til makeTempData() og opdatere tempData med resultatet`
* `Sender rawData til makeWeatherTypeData() og opdatere weatherTypeData med resultatet`
* `Sender rawData til makeWindSpeedData() og opdatere windSpeedData med resultatet`
* `Sender rawData til makeSunData() og opdatere sunData med resultatet`
* `Sender rawData til makeTempData() og opdatere tempData med resultatet`
* `Opdaterer currentViewTime til 0`

## makeDayData()
* `Kræver modtaget data`
* `Omsætter modtaget data til formatet beskrevet i dayData`
* `Returnerer formateret data`

## makeWeekData()
* `Kræver modtaget data`
* `Omsætter modtaget data til formatet beskrevet i weekData`
* `Returnerer formateret data`


## makeTempData()
* `Kræver modtaget data`
* `Omsætter modtaget data til formatet beskrevet i tempData`
* `Returnerer formateret data`

## makeWeatherTypeData()
* `Kræver modtaget data`
* `Omsætter modtaget data til formatet beskrevet i weatherTypeData`
* `Returnerer formateret data`

## makeWindSpeedData()
* `Kræver modtaget data`
* `Omsætter modtaget data til formatet beskrevet i windSpeedData`
* `Returnerer formateret data`

## makeSunsetData()
* `Kræver modtaget data`
* `Omsætter modtaget data til formatet beskrevet i sunData`
* `Returnerer formateret data`