## Part 2: Add database persistence with ROOM

Making the weather app work with embedded database, using the Android Architecture Room API

### Steps

## 2.1 - The weather entity

Here, we will write our Room entity to store our weather data.

### TODO - Create the WeatherEntity

* Create the `WeatherEntity` **data class**, in data/datasource/room package 
* Copy all fields from `DailyForecastModel` and copy complex fields as simple fields
* Add the `date` field, a `java.util.Date` field to timestamp the entity
* Tag your class with `@Entity`, `tableName` as "weather"
* Make the `id` field as the primary key.

### TODO - Map with WeatherEntity data

We will need to map data:

* Add a mapper function (in companion object method from `WeatherEntity`) to map a `DailyForecastModel` instance and a date to a `WeatherEntity`

```kotlin
data class WeatherEntity(...){
    companion object {
        fun from(model: DailyForecastModel, date: Date) = //Your mapping here
    }
}
```

* Add a mapper function in `DailyForecastModel` companion object section, add a mapper function to transform an `WeatherEntity` into `DailyForecastModel`
* Add a mapper function, to map a `WeatherEntity` entity to `DailyForecastModel` instance
* Create the `Converters` class to help convert Date to Long types:

```kotlin
class Converters {
    @TypeConverter
    fun fromTimestamp(value: Long?): Date? = value?.let { Date(value) }

    @TypeConverter
    fun dateToTimestamp(date: Date?): Long? = date?.time
}
```

## 2.2 - Writing your Weather DAO and setup Room database

Now, we need a DAO to work on our data.

### TODO - Create the WeatherDAO

Let's begin with the following `WeatherDAO` **interface** in our room package:

```kotlin
@Dao
interface WeatherDAO {

    @Insert
    fun saveAll(entities: List<WeatherEntity>)

    @Query("SELECT * FROM weather WHERE id = :id")
    fun findWeatherById(id: String): Single<WeatherEntity>
}
```

### TODO - Create the WeatherDatabase

Write the `WeatherDatabase` abstract class to declare setup our Room database, and expose our DAO: 


```kotlin
@Database(entities = [WeatherEntity::class], version = 1)
@TypeConverters(Converters::class)
abstract class WeatherDatabase : RoomDatabase() {

    abstract fun weatherDAO(): WeatherDAO
}
```

### TODO - Update dependency injection

Add following instances to Koin configuration:

```kotlin
    // Room Database
    bean {
        Room.databaseBuilder(androidApplication(), WeatherDatabase::class.java, "weather-db")
            .build()
    }

    // Expose WeatherDAO
    bean { get<WeatherDatabase>().weatherDAO() }
```

### TODO - Write WeatherDAO requests

To finish writing our DAO:

* Uncomment `room_test_modules.kt` file 
* Uncomment `WeatherDAOTest.kt` file and write the following test:

```kotlin
 @Test
    fun testSave() {
        val location = "Paris"

        val now = Date()
        val entities = getWeatherAsEntities(location, now)

        weatherDAO.saveAll(entities)
        val ids = entities.map { it.id }

        val requestedEntities = ids.map { weatherDAO.findWeatherById(it).blockingGet() }

        Assert.assertEquals(entities, requestedEntities)
    }
```

* Fix DAO for requests


## 2.3 - Update the weather repository

Rewrite repo with WeatherDAO:

```kotlin
package fr.ekito.myweatherapp.data.repository

import fr.ekito.myweatherapp.data.datasource.room.WeatherDAO
import fr.ekito.myweatherapp.data.datasource.room.WeatherEntity
import fr.ekito.myweatherapp.data.datasource.webservice.WeatherWebDatasource
import fr.ekito.myweatherapp.domain.DailyForecastModel
import fr.ekito.myweatherapp.domain.getDailyForecasts
import fr.ekito.myweatherapp.domain.getLocation
import io.reactivex.Single
import java.util.*

/**
 * Weather repository
 */
interface WeatherRepository {
    /**
     * Get weather from given location
     * if location is null, get last weather or default
     */
    fun getWeather(location: String? = null): Single<List<DailyForecastModel>>

    /**
     * Get weather for given id
     */
    fun getWeatherDetail(id: String): Single<DailyForecastModel>
}

/**
 * Weather repository
 * Make use of WeatherWebDatasource & add some cache
 */
class WeatherRepositoryImpl(
    private val weatherDatasource: WeatherWebDatasource,
    private val weatherDAO: WeatherDAO
) : WeatherRepository {

    override fun getWeatherDetail(id: String): Single<DailyForecastModel> {
        return weatherDAO.findWeatherById(id).map { DailyForecastModel.from(it) }
    }

    private fun getWeatherFromLatest(latest: WeatherEntity): Single<List<DailyForecastModel>> {
        return weatherDAO.findAllBy(latest.location, latest.date)
            .map {
                it.map { DailyForecastModel.from(it) }
            }
    }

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

Fix Koin configuration:

```kotlin
// Weather Data Repository
    bean { WeatherRepositoryImpl(get(), get()) as WeatherRepository }
```

Coment Unit test `WeatherRepositoryTest` and uncomment `WeatherRepositoryTest` android test.

Make it pass


