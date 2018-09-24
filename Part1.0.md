## Part 1: From MVP to MVVM with Architecture Components

Migrate our MVP architectured app to MVVM with Android Architecture Components

### Steps

* [1.0 - Preparing](./Part1.0)
* [1.1 - First ViewModel & LiveData with Weather Detail View](./Part1.1)
* [1.2 - ViewModel & Events with the Splash View](./Part1.2)
* [1.3 - Shared ViewModel between Activity/Fragments, with the Weather View](./Part1.3)


![](./img/part1.png)

<br/>

## 1.0 - Preparing

This first section describes existing content that can help you later in the next steps. Don't hesitate to browse the source code 👍

### Our domain data

The `DailyForecast` entity is our main domain object. It describes our weather data to display:

```kotlin
// package fr.ekito.myweatherapp.domain.entity 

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

The `DailyForecastRepository` is dedicated to request DailyForecast data for given location:  

```kotlin
// package fr.ekito.myweatherapp.domain.repository

interface DailyForecastRepository {
    /**
     * Get weather from given location
     * if location is null, get last weather or default
     */
    fun getWeather(location: String? = null): Single<List<DailyForecast>>

    /**
     * Get weather for given id
     */
    fun getWeatherDetail(id: String): Single<DailyForecast>
}
```

### Also useful content - Utils 

In Package `util`

* MVP
	* `BasePresenter` & `BaseView` are the base MVP contracts
	* `RxPresenter` is an abstract Presenter. Help launch Rx disposable request with `launch { }` function. Clear all disposables on `unsubscribe()`
* Rx
	* `SchedulerProvider` is an abstraction of Rx schedulers. `ApplicationSchedulerProvider` is the Android implementation 
	* `With` is an extension to help you write an Rx request with a `SchedulerProvider`
* MVVM
	* `RxViewModel` is an abstract `ViewModel`, similar to RxPresenter. Help you handle Rx disposables with `launch { }` function
	* SingleLiveEvent is a special LiveData component for events (don't retain state)
* Arguments.kt help you declare intent arguments via lazy val property

### Koin for dependency injection

Package `di` contains all the Koin dependency injection configuration (Koin modules). This workshop gives all the necessary steps to configure your components ... and you will see, it's very easy to make dependency injection with Koin.

You can also check the [Koin cheat sheet](./koin_cheat_sheet) which gather essentials concepts and snippets.

<br/>

### TODO 🎯- Prepare View States

Write the following `States.kt` file in package `view`:

```kotlin
/**
 * Abstract State pushed by ViewModel
 */
open class ViewModelState

/**
 * Generic Loading State
 */
object LoadingState : ViewModelState()

/**
 * Generic Error state
 * @param error - caught error
 */
data class ErrorState(val error: Throwable) : ViewModelState()
```
<br/>

<b>For next steps, if you have a problem using State class, check that you use the `fr.ekito.myweatherapp.view` import</b>

<br/>

### Next step: [1.1 - First ViewModel & LiveData with Weather Detail View](./Part1.1)
