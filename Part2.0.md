## Part 2: Add database persistence with ROOM

Making the weather app work with embedded database, using the Android Architecture Room API

### Steps

## 2.1 - The weather entity

Here, we will write our Room entity to store our weather data.

### TODO - Create the WeatherEntity

* Create the `WeatherEntity` **data class** in data/datasource/room package 
* Copy all fields from `DailyForecastModel` and fields from complex types as *simple* fields
* Add the `date` field (a `java.util.Date` field to timestamp the entity)
* Tag your class with `@Entity` and use "weather" as `tableName` value 
* Tag the `id` field the primary key.

### TODO - Map with WeatherEntity data

We will need to map data:

* Add a mapper function (**in companion object** from `WeatherEntity`) to map a `DailyForecastModel` instance and a date to a `WeatherEntity`

```kotlin
data class WeatherEntity(...){
    fun from(model: DailyForecastModel, date: Date) = WeatherEntity(
            model.id,
            model.location,
            model.day,
            model.shortText,
            model.fullText,
            model.iconUrl,
            model.icon,
            model.temperature.low,
            model.temperature.high,
            model.wind.kph,
            model.wind.dir,
            model.humidity.humidity,
            date
        )
}
```

* Add a mapper function in `DailyForecastModel` **companion object** section, to transform an `WeatherEntity` into `DailyForecastModel`

```kotlin
fun from(entity: WeatherEntity) = DailyForecastModel(
            entity.location,
            entity.day,
            entity.shortText,
            entity.fullText,
            entity.iconUrl,
            entity.icon,
            Temperature(entity.temp_low, entity.temp_high),
            Wind(entity.wind_kph, entity.wind_dir),
            Humidity(entity.humidity),
            entity.id
        )
```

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

Now, we need a DAO component to work on our `WeatherEntity` data.

### TODO - Create the WeatherDAO

Let's create the new `WeatherDAO` **interface** in our room package:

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

Create the `WeatherDatabase` **abstract class** to setup our Room database and expose our DAO: 


```kotlin
@Database(entities = [WeatherEntity::class], version = 1)
@TypeConverters(Converters::class)
abstract class WeatherDatabase : RoomDatabase() {

    abstract fun weatherDAO(): WeatherDAO
}
```

* Add `weatherDAO()` **abstract function** which returns a WeatherDAO
* Tag the `WeatherDatabase` class with `@TypeConverters` and class `Converters`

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

### TODO - Complete WeatherDAO

To complete our DAO, let's write the final functions:

* Uncomment `room_test_modules.kt` file 
* Uncomment `WeatherDAOTest.kt` file
* Test `testSave` should pass


Make test `testFindLatest` pass

* Fix the `WeatherDAO` for `findAllBy` function: `fun findAllBy(location: String, date: Date): Single<List<WeatherEntity>>` (@Query - get all weather entity for location and date)
* Fix the `WeatherDAO` for `findLatestWeather` function: `fun findLatestWeather(): Single<List<WeatherEntity>>`(@Query - get weather from weathers grouped by date and ordered by date)



## 2.3 - Update the weather repository

Now we can put all the Room components together to update our `WeatherRepository`

### TODO - update the `WeatherRepositoryImpl` class

Rewrite `WeatherRepositoryImpl` with following version:

```kotlin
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

### TODO - Update Koin configuration:

Just update the definition for the new `WeatherRepositoryImpl` constructor (add an additional `get()`):

```kotlin
    // Weather Data Repository
    bean { WeatherRepositoryImpl(get(), get()) as WeatherRepository }
```

### TODO - Run last tests

* Uncomment `WeatherRepositoryTest` from android test
* Comment Unit test `WeatherRepositoryTest` 

Make sure all tests are passing (Unit & Android)


