## Part 1: From MVP to MVVM with Architecture Components

Migrate our MVP architectured app to MVVM with Android Architecture Components

### Steps

* [1.0 - Preparing](./Part1.0)
* [1.1 - First ViewModel & LiveData with Weather Detail View](./Part1.1)
* [1.2 - ViewModel & Events with the Splash View](./Part1.2)
* [1.3 - Shared ViewModel between Activity/Fragments, with the Weather View](./Part1.3)

<br/>
<br/>

## 1.0 - Preparing

This first section describes existing content that can help you later in the next steps. Don"t hesitate to browse the source code 👍

### Our domain data

The `DailyForecastModel` is our main domain object, to describe the weather data that we will use:

```kotlin
data class DailyForecastModel(
    val day: String,
    val shortText: String,
    val fullText: String,
    val iconUrl: String,
    val icon: String,
    val temperature: Temperature,
    val wind: Wind,
    val humidity: Humidity
)
```

The `WeatherRepository` is dedicated to retrieve weather for given location (use RxJava results):  

```kotlin
interface WeatherRepository {
    // Get complete weather for location or default one
    fun getWeather(location: String): Single<List<DailyForecastModel>>
    // Get weather for given day
    fun getWeatherDetail(id: String): Single<DailyForecastModel>
}
```

### Also useful content 

In Package `util`

* MVP
	* `BasePresenter` & `BaseView` are the base contracts for MVP components
	* `RxPresenter` is an abstract Presenter to help you launch Rx disposable with `launch { }`  function, and handle it in disposables to be cleared on unsubscribe
* Rx
	* `SchedulerProvider` is an asbtraction of Rx schedulers. `ApplicationSchedulerProvider` is an Android implementation 
	* `With` is an extension to help you write a Rx request directly with `SchedulerProvider`
* MVVM
	* `RxViewModel` is an abstract `ViewModel` which help you handle Rx disposable, with `launch { }` function
	* SingleLiveEvent is a special LiveData component, that won't retain last published state
* Arguments.kt help you declare intent argument as lazy val property

### Koin for dependency injection

Package `di` contains all the Koin dependency injection configuration. This workshop gives all the necessary steps to configure your components ... and you will see, it's very easy to make dependency injection with Koin.

You can also check the [Koin cheat sheet](./koin_cheat_sheet) which gather essentials concepts and snippets.

<br/>

### TODO - Prepare View States

We will prepare some generics states that we will use later. Write the following `States.kt` in package `view`:

```kotlin
open class State

open class LoadingState : State() {
    override fun equals(other: Any?): Boolean = other is LoadingState
    override fun hashCode(): Int = javaClass.hashCode()
}

data class ErrorState(val error: Throwable) : State()
```


<br/>
<br/>

### Next step: [1.1 - First ViewModel & LiveData with Weather Detail View](./Part1.1)
