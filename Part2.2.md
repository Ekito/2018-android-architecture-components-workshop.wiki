
### Steps

* [2.1 - The weather entity](./Part2.1)
* [2.2 - Writing the Weather DAO and setup Room database](./Part2.2)
* [2.3 - Update the weather repository and run](./Part2.3)

<br>

![](./img/database_repository.png)

<br>

## 2.2 - Writing the Weather DAO and setting up the Room database

Let's write a DAO component to retrieve our `WeatherEntity` data.

<br>

### TODO 🎯 - Create the WeatherDAO

Let's create the new `WeatherDAO` **interface** in our `data/room` package, with the following code:

```kotlin
@Dao
interface WeatherDAO {

    @Insert
    fun saveAll(entities: List<WeatherEntity>)

    @Query("SELECT * FROM weather WHERE id = :id")
    fun findWeatherById(id: String): Single<WeatherEntity>
}
```

**_Note_ 📖:** *We are using RxJava types for our DAO to be directly compatible with existing `WeatherRepository` RxJava streams.*

<br>

### TODO 🎯 - Create the WeatherDatabase

To setup our Room database and expose our DAO, let's create the following `WeatherDatabase` **abstract class** in `data/room` package:  

```kotlin
@Database(entities = [WeatherEntity::class], version = 1)
abstract class WeatherDatabase : RoomDatabase() {
}
```

* Add `weatherDAO()` **abstract function** which just returns a `WeatherDAO`. This will expose our DAO
* Tag the `WeatherDatabase` class with `@TypeConverters` and class `Converters`, to add our data converter

**_Note_ 📖:** *The `WeatherDatabase` is an abstract class and expose DAO as abstract functions. Room will create the implementation of these classes for you, at compile time.*

<br>

### TODO 🎯 - Create a new Koin module for Room

Create the `room_datasource_module.kt` file in `di` package.

* Write the new module definitions as follow:

```kotlin
val roomDataSourceModule = module {
    // Room Database
    single {
        Room.databaseBuilder(androidApplication(), WeatherDatabase::class.java, "weather-db")
            .build()
    }

    // Expose WeatherDAO
    single { get<WeatherDatabase>().weatherDAO() }
}
```

* Update the `app_module.kt` file to add a new property, to declare a new modules configuration:

```kotlin
val roomWeatherApp = listOf(weatherAppModule, localAndroidDataSourceModule, roomDataSourceModule)
```

* Updathe the `MainApplication` class to use the `roomWeatherApp` configuration with Koin

**_Note_ 📖:** *This configuration update will bring singleton instances for `WeatherDatabase` and `WeatherDAO`*

<br>

### TODO 🎯 - Complete WeatherDAO functions

We need to complete our DAO with final functions. In `androidTest` folder:

* Uncomment `room_test_modules.kt` file (contains in-memory Room database configuration)
* Uncomment `WeatherDAOTest.kt` file
* Keep `testFindAllBy()` and `testFindLatest()` tests commented 
* `testSave()` test should pass

**_Warning_ ⚠️:** *for the functions below, we want to request all list result at once and not data one by one. We will use `Single<List<WeatherEntity>>` and not `Flowable<WeatherEntity>`.*

Fix the `testFindAllBy()` test:

* Uncomment `testFindAllBy()`
* Write the `WeatherDAO.findAllBy` function: `fun findAllBy(location: String, date: Date): Single<List<WeatherEntity>>` (@Query - get all weather entity for given location and date)

Fix the `testFindLatest()` test:

* Uncomment `testFindLatest()`
* Write the `WeatherDAO.findLatestWeather` function: `fun findLatestWeather(): Single<List<WeatherEntity>>`(@Query - get weather from weathers grouped by date and ordered by latest date)

**_Warning_ ⚠️:** *SQL variable affectation is `<column> = :<variable>`*

<br>

**_Note_ 📖:** *The `KoinTest` interface allows you to use `by inject()` lazy injectors in any Test file. This helps us retrieve easily `WeatherDatabase` and `WeatherDAO` instances from current runtime. We can also override current Koin definitions. i.e: give an in-memory `WeatherDatabase` version for the current test*

<br>

### All Android tests and unit tests should pass ✅


<br>

### Next [2.3 - Update the weather repository and run](./Part2.3)
