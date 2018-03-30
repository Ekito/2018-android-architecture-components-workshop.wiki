
### Steps

* [2.1 - The weather entity](./Part2.1)
* [2.2 - Writing the Weather DAO and setup Room database](./Part2.2)
* [2.3 - Update the weather repository and run](./Part2.3)

<br>

![](./img/database_repository.png)

<br>

## 2.2 - Writing your Weather DAO and setup Room database

Let's write a DAO component to retrieve our `WeatherEntity` data.

<br>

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

_**note:**_ we are directly using RxJava types

<br>

### TODO - Create the WeatherDatabase

To setup our Room database and expose our DAO, let's create the following `WeatherDatabase` **abstract class**:  

```kotlin
@Database(entities = [WeatherEntity::class], version = 1)
abstract class WeatherDatabase : RoomDatabase() {
}
```

* Add `weatherDAO()` **abstract function** which just returns a `WeatherDAO`. This will expose our DAO
* Tag the `WeatherDatabase` class with `@TypeConverters` and class `Converters`, to add our data converter

_**note:**_ The `WeatherDatabase` is an abstract class and expose DAO as abstract functions. Room will compile things for you, at compile time.

<br>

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

<br>

### TODO - Complete WeatherDAO functions

We need to complete our DAO with final functions. In `androidTest`folder:

* Uncomment `room_test_modules.kt` file (contains in memory Room database configuration)
* Uncomment `WeatherDAOTest.kt` file
* Keep `testFindAllBy()` and `testFindLatest()` tests commented 
* `testSave()` test should pass

Fix the `testFindAllBy()` test:

* Uncomment `testFindAllBy()`
* Write the `WeatherDAO.findAllBy` function: `fun findAllBy(location: String, date: Date): Single<List<WeatherEntity>>` (@Query - get all weather entity for given location and date)

Fix the `testFindLatest()` test:

* Uncomment `testFindLatest()`
* Write the `WeatherDAO.findLatestWeather` function: `fun findLatestWeather(): Single<List<WeatherEntity>>`(@Query - get weather from weathers grouped by date and ordered by latest date)


**All Android tests and unit tests should pass**

_**note:**_ SQL variable affectation is `<column> = :<variable>`


<br>

### Next [2.3 - Update the weather repository and run](./Part2.3)
