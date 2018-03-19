# Android Architecture & Architecture Components 

## Weather App

This repository contains the following projects:

* `weatherapp` - WeatherApp in MVP style architecture

### Package structure

For each projects, we have the following package:

* `di` - Koin dependency injection definitions
* `model`-  The weather model
* `repository` - weather data repository components (retrofit/okhttp and local)
* `util` - util classes & extensions
* `view` - the views of the app

### Views

The application is devided in 3 view:

* `splash` - activity - search default location)
* `weather` - activity & fragments - Weather of the day + next days (click on a weather to open it in detail view)
* `detail` - activity - Weather detail

### Tests

The `fr.ekito.myweatherapp.mock.view` in `test` folder, contains Presenter/ViewModel mock tests

## Part 1: MVP to MVVM with Arch Components

Migrate app from MVP to MVVM with Android Architecture Components

## Steps

### 0. Prepare...

Package `util`

* MVP - RxPresenter()
* Rx
* Intent Arguments
* MVVM - RxViewModel()

Package `di`

All Koin stuff

Package `view`/ Prepare first state:

```kotlin
open class State

open class LoadingState : State() {
    override fun equals(other: Any?): Boolean = other is LoadingState
    override fun hashCode(): Int = javaClass.hashCode()
}

data class ErrorState(val error: Throwable) : State()
```

### 1. Weather Detail View

First View Model - Migrating it from `DetailPresenter`


```kotlin
class DetailViewModel : RxViewModel() {

    lateinit var weatherRepository: WeatherRepository
    lateinit var schedulerProvider: SchedulerProvider
```    

* expose states: 

```kotlin
val states = MutableLiveData<State>()
```

* Return First state of weather displayed : `data class WeatherDetailState(val weather: DailyForecastModel) : State()`
* Update `getDetail()`
* Create ViewModel in `DetailActivity.kt` & call `getDetail`

```kotlin
val viewModel = ViewModelProviders.of(this).get(DetailViewModel::class.java)
```

* External filled dependencies, from `DetailViewModel`:

```kotlin
lateinit var weatherRepository: WeatherRepository
lateinit var schedulerProvider: SchedulerProvider
```

* Filled dependencies from `DetailActivity.kt` 


```kotlin
viewModel.apply {
    weatherRepository = get()
    schedulerProvider = get()
}
```    

* Listen for states

```kotlin
viewModel.apply .states.observe(this, Observer { state ->
                state?.let {
                    when (state) {
                        is ErrorState -> showError(state.error)
                        is DetailViewModel.WeatherDetailState -> showDetail(state.weather)
                    }
                }
            })
``` 

* **UPDATE TESTS**

### 2. Splash View

Second View Model - Migrating it from `SplashPresenter`. But we want to be able to replay Splash screen as we reload it - we can't use LiveData. We must use events

* Return First event for loading weather. Write `Events.kt` : 

```kotlin
open class Event
```

```kotlin
class SplashViewModel(
    private val weatherRepository: WeatherRepository,
    private val schedulerProvider: SchedulerProvider,
    private val locationRepository: LocationRepository
) : RxViewModel() {
```

* In `SplashViewModel` exposes events:


```kotlin
val events = SingleLiveEvent<Event>()
```

and following events:

```kotlin
class SplashIsLoadingEvent : Event(){
    override fun equals(other: Any?) = other is SplashIsLoadingEvent
    override fun hashCode() = javaClass.hashCode()
}
class SplashLoadSuccessfulEvent : Event(){
    override fun equals(other: Any?) = other is SplashLoadSuccessfulEvent
    override fun hashCode() = javaClass.hashCode()
}
data class SplashLoadFailedEvent(val error: Throwable) : Event()
```

* Update `getLastWeather()`

* Declare `SplashViewModel` in `SplashActivity`

```kotlin
val viewModel by viewModel<SplashViewModel>()
```

* listen for events:

```kotlin
viewModel.events.observe(this, Observer { event ->
            event?.let {
                when (event) {
                    is SplashViewModel.SplashIsLoadingEvent -> showIsLoading()
                    is SplashViewModel.SplashLoadSuccessfulEvent -> showIsLoaded()
                    is SplashViewModel.SplashLoadFailedEvent -> showError(event.error)
                }
            }
        })
```

* Call `getLastWeather` with `viewModel.getLastWeather()`

* **UPDATE TESTS**

### 3. Weather View

All the view can filled with the same stream of data:

```kotlin
data class WeatherListState(
        val location: String,
        val first: DailyForecastModel,
        val lasts: List<DailyForecastModel>
    ) : State() {
        companion object {
            fun from(location: String, list: List<DailyForecastModel>) =
                WeatherListState(location, list.first(), list.takeLast(list.size - 1))
        }
    }
```  

Let's write the `WeatherViewModel` and expose states:

```kotlin
class WeatherViewModel(
    private val weatherRepository: WeatherRepository,
    private val locationRepository: LocationRepository,
    private val schedulerProvider: SchedulerProvider
) : RxViewModel() {

    val states = MutableLiveData<State>()
```

* TODO write the `getWeather()`

* Update `WeatherActivity.kt`:

```kotlin
val viewModel by viewModel<WeatherViewModel>()
```

```kotlin
viewModel.states.observe(this, Observer { state ->
    state?.let {
        when (state) {
            is ErrorState -> showError(state.error)
        }
    }
})
viewModel.getWeather()
```

* Update `WeatherListFragment.kt`:

```kotlin
val viewModel by sharedViewModel<WeatherViewModel>()
```

```kotlin
viewModel.states.observe(this, Observer { state ->
            state?.let {
                when (state) {
                    is WeatherViewModel.WeatherListState -> showWeatherItemList(state.lasts.map {
                        WeatherItem.from(it)
                    })
                }
            }
        })
viewModel.getWeather()
```

* Update `WeatherHeaderFragment.kt`

```kotlin
val viewModel by sharedViewModel<WeatherViewModel>()
```

```kotlin
viewModel.apply {
            states.observe(this@WeatherHeaderFragment, Observer { state ->
                state?.let {
                    when (state) {
                        is WeatherViewModel.WeatherListState -> showWeather(
                            state.location,
                            state.first
                        )
                    }
                }
            })
            
        }
viewModel.getWeather()
```
 
* Add events to `WeatherViewModel `:

```kotlin
val events = SingleLiveEvent<Event>()
```

```kotlin
data class LoadingLocationEvent(val location: String) : Event()
data class LoadLocationFailedEvent(val location: String, val error: Throwable) : Event()
```

* refactor getWearther() to add `loadNewLocation`:

```kotlin
 fun loadNewLocation(location: String) {
        locationRepository.lastLocation = location
        events.value = LoadingLocationEvent(location)
        getWeather(location) { error -> events.value = LoadLocationFailedEvent(location, error) }
    }

private fun getWeather(location: String, onFailed: (Throwable) -> Unit) {
    launch {
        weatherRepository.getWeather(locationRepository.lastLocation)
            .with(schedulerProvider)
            .subscribe(
                { list -> states.value = WeatherListState.from(location, list) },
                { error -> onFailed(error) })
    }
}

fun getWeather() {
    getWeather(locationRepository.lastLocation) { error -> states.value = ErrorState(error) }
}
```

* Update `WeatherHeaderFragment` to listen events:

```kotlin
events.observe(this@WeatherHeaderFragment, Observer { event ->
                event?.let {
                    when (event) {
                        is WeatherViewModel.LoadingLocationEvent -> showLoadingLocation(event.location)
                        is WeatherViewModel.LoadLocationFailedEvent -> showLocationSearchFailed(
                            event.location,
                            event.error
                        )
                    }
                }
            })
```

```kotlin
fun showLoadingLocation(location: String) {
        Snackbar.make(
            weatherHeader,
            getString(R.string.loading_location) + " $location ...",
            Snackbar.LENGTH_LONG
        )
            .show()
    }

fun showLocationSearchFailed(location: String, error: Throwable) {
    Snackbar.make(
        weatherHeader,
        getString(R.string.loading_error) + " $error",
        Snackbar.LENGTH_LONG
    )
        .setAction(R.string.retry, {
            viewModel.loadNewLocation(location)
        })
        .show()
}
```

* **UPDATE TESTS**

## Part 2: Add database persistence with ROOM


## Steps

### 1. Entities

### 2. DAO

### 3. Pluging it!