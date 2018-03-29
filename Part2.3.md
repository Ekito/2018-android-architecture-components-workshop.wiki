### Steps

* [2.1 - The weather entity](./Part2.1)
* [2.2 - Writing the Weather DAO and setup Room database](./Part2.2)
* [2.3 - Update the weather repository and run](./Part2.3)

<br>

## 2.3 - Update the weather repository and run

We are no ready! We can put all the Room components together to update our `WeatherRepository`

<br>

### TODO - update the `WeatherRepositoryImpl` class

Let's rewrite the `WeatherRepositoryImpl` class with following version. Just replace the class with the code below, which uses `WeatherDAO` instead of local memory cache:

```kotlin
class WeatherRepositoryImpl(
    private val weatherDatasource: WeatherWebDatasource,
    private val weatherDAO: WeatherDAO
) : WeatherRepository {
	 
	 // Get weather from its id
    override fun getWeatherDetail(id: String): Single<DailyForecastModel> {
        return weatherDAO.findWeatherById(id).map { DailyForecastModel.from(it) }
    }
	
	 // Find latest wather
    private fun getWeatherFromLatest(latest: WeatherEntity): Single<List<DailyForecastModel>> {
        return weatherDAO.findAllBy(latest.location, latest.date)
            .map {
                it.map { DailyForecastModel.from(it) }
            }
    }
	 
	 // Get weather from latest or default one if location is null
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

    companion object {
        const val DEFAULT_LOCATION = "Paris"
        const val DEFAULT_LANG = "EN"
    }
}
```

<br>

### TODO - Update Koin configuration:

Update the definition for the new `WeatherRepositoryImpl` constructor (add an additional `get()` to fill dependency for constructor):

```kotlin
    // Weather Data Repository
    bean { WeatherRepositoryImpl(get(), get()) as WeatherRepository }
```

<br>

### TODO - Run last tests

* Uncomment `WeatherRepositoryTest` from Android test
* Comment Unit test `WeatherRepositoryTest` 
* Run all tests from Android test `WeatherRepositoryTest`

Make sure all tests are passing (Unit & Android)


