## Part 2: Add database persistence with Room

Make the weather app fully persistent using the Android Architecture Room API

### Steps

* [2.1 - Create the weather entity](./Part2.1)
* [2.2 - Write the Weather DAO and set up the Room database](./Part2.2)
* [2.3 - Update the weather repository and run](./Part2.3)


![](./img/part2.png)

<br>

## 2.1 - Create the weather entity

We will write a Room entity to store our weather data.

### TODO 🎯 - Create the WeatherEntity

Let's write the entity:

* Create the `WeatherEntity` **data class** in `data/datasource/room` package 

```kotlin
data class WeatherEntity(    
    val id: String,
    val location: String,
    val day: String,
    val shortText: String,
    val fullText: String,
    val iconUrl: String,
    val icon: String,
    val temp_low: String,
    val temp_high: String,
    val wind_kph: Int,
    val wind_dir: String,
    val humidity: Int,
    val date: Date
)
```

* Tag your class with `@Entity` and use **"weather"** as `tableName` value 
* Tag the `id` field as the **primary key**.
* Use the `java.util.Date` for the `date` property

<br>

### TODO 🎯 - Map with WeatherEntity data

We will need to map data:

* Add a mapper function (**in companion object** from `WeatherEntity` class) to map a `DailyForecastModel` instance and a date to a `WeatherEntity`

```kotlin
data class WeatherEntity(...){
	companion object {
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

**Note ⚠️:** *The `WeatherEntity ` is now complete allow mapping from and to `DailyForecatModel`. Our `Converters` will be used later in our database setup to convert data.*

<br>

### Next [2.2 - Write the Weather DAO and set up the Room database](./Part2.2)