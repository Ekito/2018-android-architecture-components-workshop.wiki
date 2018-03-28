
### Steps

* [2.1 - The weather entity](./Part2.1)
* [2.2 - Writing the Weather DAO and setup Room database](./Part2.2)
* [2.3 - Update the weather repository and run](./Part2.3)

<br>
<br>

## 2.2 - Writing your Weather DAO and setup Room database

Let's write a DAO component to retrieve our `WeatherEntity` data.

### TODO - Create the WeatherDAO

Let's create the new `WeatherDAO` **interface** in our room package, with the following code:

```kotlin
@Dao
interface WeatherDAO {

    @Insert
    fun saveAll(entities: List<WeatherEntity>)

    @Query("SELECT * FROM weather WHERE id = :id")
    fun findWeatherById(id: String): Single<WeatherEntity>
}
```

_**note:**_ we are directly using RxJava as output types of our DAO

### TODO - Create the WeatherDatabase

To setup our Room database and expose our DAO, let's create the following `WeatherDatabase` **abstract class**:  

```kotlin
@Database(entities = [WeatherEntity::class], version = 1)
abstract class WeatherDatabase : RoomDatabase() {
}
```

* Add `weatherDAO()` **abstract function** which just returns a WeatherDAO. This will expose our DAO
* Tag the `WeatherDatabase` class with `@TypeConverters` and class `Converters`? This will add our Data converter

_**note:**_ The `WeatherDatabase` is an asbtract class and expose DAO with abstract functions. Room will compile things for you, on compile time.


### TODO - Update Koin dependency injection

Add following instances to `weatherAppModule` configuration:

```kotlin
    // Room Database
    bean {
        Room.databaseBuilder(androidApplication(), WeatherDatabase::class.java, "weather-db")
            .build()
    }

    // Expose WeatherDAO
    bean { get<WeatherDatabase>().weatherDAO() }
```

_**note:**_ This configuration update will bring a singleton instance for `WeatherDatabase` and another singleton for `WeatherDAO`

### TODO - Complete WeatherDAO functions

We need to complete our DAO with final functions:

* Uncomment `room_test_modules.kt` file 
* Uncomment `WeatherDAOTest.kt` file
* Test `testSave` should pass (comment `testFindLatest` to run it without compilation problem)


Make test `testFindLatest` pass:

* Fix the `WeatherDAO` for `findAllBy` function: `fun findAllBy(location: String, date: Date): Single<List<WeatherEntity>>` (@Query - get all weather entity for location and date)
* Fix the `WeatherDAO` for `findLatestWeather` function: `fun findLatestWeather(): Single<List<WeatherEntity>>`(@Query - get weather from weathers grouped by date and ordered by date)
* All tests from `WeatherDAOTest.kt` should pass

_**note:**_ `WeatherDAO` is now complete to be used with our *WeatherRepository*. 


<br>

### Next [2.3 - Update the weather repository and run](./Part2.3)
