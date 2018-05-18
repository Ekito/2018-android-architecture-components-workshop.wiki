
### Steps

* [1.0 - Preparing](./Part1.0)
* [1.1 - First ViewModel & LiveData with Weather Detail View](./Part1.1)
* [1.2 - ViewModel & Events with the Splash View](./Part1.2)
* [1.3 - Shared ViewModel between Activity/Fragments, with the Weather View](./Part1.3)


<br/>

![](./img/weather_mvvm.png)

<br/>

## 1.3 - Shared ViewModel between Activity/Fragments, with the Weather View

The weather view displays all the weather data for the current day and for next days. 

We will write a **shared ViewModel** for all the Weather View components (WeatherActivity, WeatherHeaderFragment and WeatherListFragment). For this, we will use states (to display the weather data) and events (to notify about location loading).

### TL;DR 🚀

- Convert the `WeatherHeaderPresenter` into `WeatherViewModel`. 
- Update the `getWeatherOfTheDay()`, rename it `getWeather()` and push view states (`LoadingState`,`ErrorState` and `WeatherListState`)
- Update the `loadNewLocation(...)` function to use events and states (`LoadingLocationEvent`,`LoadLocationFailedEvent` and `WeatherListState`)
- Update `WeatherActivity`,`WeatherListFragment` and `WeatherHeaderFragment` to use a **shared ViewModel**.

<br>

## WeatherViewModel and weather data states

### TODO 🎯 - WeatherViewModel with States

Let's start our WeatherViewModel from `WeatherHeaderPresenter` class:

* Remove `WeatherListPresenter`,`WeatherListContract` & `WeatherHeaderContract` 
* Rename `WeatherHeaderPresenter` to `WeatherViewModel`
* Remove overrides from old contract interface
* Rename `getWeatherOfTheDay()` to `getWeather()`
* Add the following `WeatherListState` data class at the end of the ViewModel:

```kotlin
data class WeatherListState(
        val location: String,
        val first: DailyForecastModel,
        val lasts: List<DailyForecastModel>
    ) : ViewModelState() {
        companion object {
            fun from(list: List<DailyForecastModel>): WeatherListState {
                return if (list.isEmpty()) error("weather list should not be empty")
                else {
                    val first = list.first()
                    val location = first.location
                    WeatherListState(location, first, list.takeLast(list.size - 1))
                }
            }
        }
    }
```  

* Replace `view` property with `states` **LiveData**  property 
* Empty the `loadNewLocation()` function (we don't need it for now)
* Update `getWeather()` function to use `states` with `LoadingState`, `WeatherListState` & `ErrorState`


<br/>

### TODO 🎯 - Update Koin configuration

In `app_module.kt`, just replace the presenters' configuration to viewModel declaration:

Replace from

```kotlin
// Presenter for ResultHeader View
factory {
    WeatherHeaderPresenter(get(), get()) as WeatherHeaderContract.Presenter
}
// Presenter for ResultList View
factory {
    WeatherListPresenter(get(), get()) as WeatherListContract.Presenter
}
```

to

```kotlin
// WeatherViewModel declaration for Weather View components
viewModel { WeatherViewModel(get(), get()) }
```

<br/>

### TODO 🎯 - WeatherActivity

The `WeatherActivity` is now responsible to launch the first call of `getWeather()` and handle global errors. The `WeatherViewModel` will retain weather data for all other parts of the view. 

* Declare the `viewModel` property with: 

```kotlin
private val viewModel by viewModel<WeatherViewModel>()
``` 

* Listen for states with from the `viewModel`, and bind the `ErrorState` **only** to `showError()` function
* the `showError()` function can be now private
* Call the `getWeather()` function from ViewModel

<br/>

### TODO 🎯 - WeatherListFragment

The `WeatherListFragment` just need to bind incoming weather data:

* Remove `onResume()`, `onPause()`, `showError()` and overrides
* Replace `presenter` property with the **SHARED** ViewModel of `WeatherViewModel` with: 

```kotlin
private val viewModel by sharedViewModel<WeatherViewModel>()
``` 

* In `onViewCreated` function, Listen from `viewModel` states and bind the `WeatherViewModel.WeatherListState` **only** to `showWeatherItemList` function. 

**Note ⚠️:** *You will need to map incoming list content and just use `lasts` property from `WeatherListState` to `WeatherItem`: `showWeatherItemList(state.lasts.map { ... })`*

**Note ⚠️:** *by sharedViewModel() is the equivalent to ViewModelProviders.of(this.activity).get(...), is also lazy and provide constructor dependency injection*

<br/>

### TODO 🎯 - WeatherHeaderFragment

The header part is also bound to the ViewModel as follow:

* Remove `onResume()`, `onPause()`, `showError()` functions and overrides from `WeatherHeaderContract`
* Replace `presenter` property with a **SHARED** `WeatherViewModel` ViewModel with: 

```kotlin
private val viewModel by sharedViewModel<WeatherViewModel>()
``` 

* Create the `onViewCreated` function and listen to `viewModel` states. Bind the `WeatherViewModel.WeatherListState` **only** to `showWeather()`, with `location` and `first`
* Replace any `presenter` use to `viewModel`

<br>

## WeatherViewModel and loading events

We want to notify our UI with events that we are trying to load new weather data.

<br>

### TODO 🎯 - WeatherViewModel with loading events

Let's declare our events as follow:

* Update the `WeatherViewModel` to expose a `SingleLiveEvent<Event>` with a `events` property
* Add the following events at the end of the `WeatherViewModel` class:

```kotlin
data class LoadingLocationEvent(val location: String) : ViewModelEvent()
data class LoadLocationFailedEvent(val location: String, val error: Throwable) : ViewModelEvent()
```

* Rewrite the `loadNewLocation()` to do the same as `getWeather`, but with events indicators. Load weather data for given location (push result as `WeatherListState`) and notify events:
	* `LoadingLocationEvent` at beginning of request
	* `LoadLocationFailedEvent` if request failed

**Note ⚠️:** *You can copy or reuse the `getWeather()` function with <b>the location parameter</b>* 👍

<br/>

### TODO 🎯 - WeatherHeaderFragment with loading events

Let's finalize our `WeatherHeaderFragment` with events:

* Remove `showLocationSearchSucceed()` (we won't restart the view anymore)
* Move Snackbar usage from `promptLocationDialog()` into `showLoadingLocation()` function:

```kotlin
fun showLoadingLocation(location: String) {
    Snackbar.make(
        weatherHeader,
        getString(R.string.loading_location) + " $location ...",
        Snackbar.LENGTH_LONG
    )
        .show()
}
```
* Listen to events with the `viewModel` (`WeatherViewModel.LoadingLocationEvent` and `WeatherViewModel.LoadLocationFailedEvent` events).
* Bind events to `showLocationSearchFailed()` and `showLoadingLocation()`

**Note ⚠️:** *the `WeatherListState` is already caught by WeatherActivity*

<br/>

### Test & Run it 👍

Check that the app is OK on your device (everything should work and location reload is done without reloading the activity with an intent). 

For unit test:

* Comment `WeatherHeaderPresenterMockTest` and `WeatherListPresenterMockTest` tests 
* Uncomment the `WeatherViewModelMockTest` OR [write your own WeatherViewModelMockTest test](./PartTests#13---weatherviewmodelmocktest)

<br/>

### Next [Part 2: Add database persistence with Room](./Part2.1)