## Part 1: MVP to MVVM with Arch Components

Migrate app from MVP to MVVM with Android Architecture Components

### Steps

* [1.0 - Preparing](./Part1.0)
* [1.1 - First ViewModel & LiveData with Weather Detail View](./Part1.1)
* [1.2 - ViewModel & Events with the Splash View](./Part1.2)
* [1.3 - Shared ViewModel between Activity/Fragments, with the Weather View](./Part1.3)

<br/>
<br/>

## 1.0 - Preparing

This section describes existing content that can help you later in the steps below. Don"t hesitate to browse the source code 👍

### Our domain data

The application is using a `WeatherRepository` to retrieve weather for given location, in Rx mannner:  

```kotlin
interface WeatherRepository {
    fun getWeather(location: String): Single<List<DailyForecastModel>>
    fun getWeatherDetail(id: String): Single<DailyForecastModel>
}
```

The `DailyForecastModel` is our main domain object, to present weather data:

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

### Some useful utils 

In Package `util`

* MVP
	* `BasePresenter` & `BaseView` are the base contracts for MVP comoponents
	* `RxPresenter` is an abstract Presenter to help you launch Rx disposable with `launch { }`  function, and handle it in disposables to be cleared on unsubscribe
* Rx
	* `SchedulerProvider` is an asbtraction of Rx schedulers. `ApplicationSchedulerProvider` is an Android implementation 
	* `With` is an extension to help you write a Rx request directly with `SchedulerProvider`
* MVVM
	* `RxViewModel` is an abstract `ViewModel` which help you handle Rx disposable, with `launch { }` function
	* SingleLiveEvent is a special LiveData component, that won't retain last published state
* Arguments.kt help you declare intent argument as lazy val property

### Koin for dependency injection

Package `di` contains all the Koin dependency injection configuration

You can check the Koin [cheat sheet](./koin_cheat_sheet) which gather essentials

<br/>

### TODO - Prepare View States

In package `view`, we will prepare the global states file. Write the following `States.kt`:

```kotlin
open class State

open class LoadingState : State() {
    override fun equals(other: Any?): Boolean = other is LoadingState
    override fun hashCode(): Int = javaClass.hashCode()
}

data class ErrorState(val error: Throwable) : State()
```

This file describe generics states, that can be reused in ViewModel.


<br/>
<br/>

### Next step: [1.1 - First ViewModel & LiveData with Weather Detail View](./Part1.1)
