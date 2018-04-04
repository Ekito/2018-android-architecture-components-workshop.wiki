### Steps

* [2.1 - Create the weather entity](./Part2.1)
* [2.2 - Write the Weather DAO and set up the Room database](./Part2.2)
* [2.3 - Update the weather repository and run](./Part2.3)

<br>

![](./img/database.png)

<br>

## 2.3 - Update the weather repository and run

We are now ready! We can put all the Room components together to update our `WeatherRepository`

<br>

### TODO 🎯 - update the `WeatherRepositoryImpl` class

Let's rewrite the `WeatherRepositoryImpl` class. Just replace the class with the code below, which uses `WeatherDAO` instead of local memory cache.

* `WeatherRepositoryImpl` constructor is now:

```kotlin
class WeatherRepositoryImpl(
    private val weatherDatasource: WeatherWebDatasource,
    private val weatherDAO: WeatherDAO
) : WeatherRepository {
```
* Remove `lastLocationFromCache()` and `weatherCache` property 
* `getWeatherDetail` use directly the DAO:

```kotlin
	 // Get weather from its id
    override fun getWeatherDetail(id: String): Single<DailyForecastModel> =
        weatherDAO.findWeatherById(id).map { DailyForecastModel.from(it) }
```

* `getWeather()` is now based on 2 functions (`getNewWeather()` and `getWeatherFromLatest()`) and requests last weather or a new one:

```kotlin
    // Get weather from latest or default one if the location is null
    // else get new weather
    override fun getWeather(
        location: String?
    ): Single<List<DailyForecastModel>> {
        return if (location == null) {
            weatherDAO.findLatestWeather().flatMap { latest: List<WeatherEntity> ->
                if (latest.isEmpty()) getNewWeather(DEFAULT_LOCATION) else getWeatherFromLatest(latest.first())
            }
        } else {
            getNewWeather(location)
        }
    }
```

* the `getNewWeather()` which requests a new weather for location:

```kotlin
    // Get new weather and save it
    private fun getNewWeather(location: String): Single<List<DailyForecastModel>> {
        val now = Date()
        return weatherDatasource.geocode(location)
            .map { it.getLocation() ?: throw IllegalStateException("No Location date") }
            .flatMap { weatherDatasource.weather(it.lat, it.lng, DEFAULT_LANG) }
            .map { it.getDailyForecasts(location) }
            .doOnSuccess { list ->
                weatherDAO.saveAll(list.map { item -> WeatherEntity.from(item, now) })
            }
    }
```

* `getWeatherFromLatest()` which requests latest weather data:

```kotlin
    // Find latest weather
    private fun getWeatherFromLatest(latest: WeatherEntity): Single<List<DailyForecastModel>> {
        return weatherDAO.findAllBy(latest.location, latest.date)
            .map {
                it.map { DailyForecastModel.from(it) }
            }
    }
```

<br>

### TODO 🎯 - Update Koin configuration:

In `app_module.kt`, update the definition for the new `WeatherRepositoryImpl` constructor (add an additional `get()` to fill dependency for constructor, else you'll get a compilation error):

```kotlin
    // Weather Data Repository
    bean { WeatherRepositoryImpl(get(), get()) as WeatherRepository }
```

<br>

### TODO 🎯 - Run last tests

* Uncomment `WeatherRepositoryTest` from Android test
* Comment `datasource/WeatherRepositoryTest` from unit tests 
* Run all tests from Android test `WeatherRepositoryTest`
* Run the weather app on your device!

Make sure all tests are passing (Unit & Android)

<br>

## Congrats, You're done 👍 🍾

The weather app now stores your last location. Kill the app and restart it. You should have your last location instead of the default "Paris" location.
