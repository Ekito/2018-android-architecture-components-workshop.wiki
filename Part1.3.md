
### Steps

* [1.0 - Preparing](./Part1.0)
* [1.1 - First ViewModel & LiveData with Weather Detail View](./Part1.1)
* [1.2 - ViewModel & Events with the Splash View](./Part1.2)
* [1.3 - Shared ViewModel between Activity/Fragments, with the Weather View](./Part1.3)


<br/>

![](./img/weather_mvvm.jpeg)

<br/>

## 1.3 - Shared ViewModel between Activity/Fragments, with the Weather View

The weather view displays all the weather data for the current day and for next days. 

We will write a **shared ViewModel** for all the views (WeatherActivity, WeatherHeaderFragment and WeatherListFragment). For this, we will use states to display the weather data and events to notify about location (re)loading.

### TL;DR 🚀

* From `WeatherHeaderPresenter` class, create the `WeatherViewModel` class. 
* Update the `getWeatherOfTheDay()`, **rename it `getWeather()`** and push view states (`Loading`,`Failed` and `WeatherListLoaded`)
* Update the `loadNewLocation(...)` function to use events and states (`ProceedLocation`,`ProceedLocationError` and `WeatherListLoaded` state)
* Update `WeatherActivity`,`WeatherListFragment` and `WeatherHeaderFragment` to use a **shared ViewModel**.

<br>

## WeatherViewModel and weather data states

### TODO 🎯 - WeatherViewModel with States

Let's create our `WeatherViewModel` class:

* Remove `WeatherListPresenter`,`WeatherListContract` & `WeatherHeaderContract` 
* Rename `WeatherHeaderPresenter` to `WeatherViewModel`
* Remove overrides from old contract interface
* Rename `getWeatherOfTheDay()` to `getWeather()`
* Add the following `WeatherListLoaded` data class at the end of the ViewModel class:

```kotlin
data class WeatherListLoaded (
        val location: String,
        val first: DailyForecast,
        val lasts: List<DailyForecast>
    ) : ViewModelState() {
        companion object {
            fun from(list: List<DailyForecast>): WeatherListLoaded {
                return if (list.isEmpty()) error("weather list should not be empty")
                else {
                    val first = list.first()
                    val location = first.location
                    WeatherListLoaded(location, first, list.takeLast(list.size - 1))
                }
            }
        }
    }
```  

* Replace `view` property with **LiveData** `states` property
* Comment the `loadNewLocation()` body code (we don't need it for now)
* Update `getWeather()` function to use `states` with `Loading`, `WeatherListLoaded` & `Failed` (beware to remove the map opreator to have the entire list of weather to give to `WeatherListLoaded.from`)

<br/>

### TODO 🎯 - Update Koin configuration

In `app_module.kt`, just replace the presenters' configuration to viewModel declaration:

Replace from

```kotlin
// Presenter for ResultHeader View
factory<WeatherHeaderContract.Presenter> { WeatherViewModel(get(), get()) }

// Presenter for ResultList View
factory<WeatherListContract.Presenter> { WeatherListPresenter(get(), get()) }
```

to

```kotlin
viewModel { WeatherViewModel(get(), get()) }
```

<br/>

### TODO 🎯 - WeatherActivity

The `WeatherActivity` is now responsible to launch the first call of `getWeather()` and handle global errors. The `WeatherViewModel` will retain weather data for all other parts of the view. 

* Declare the `viewModel` property with: 

```kotlin
private val viewModel : WeatherViewModel by viewModel()
``` 

* Listen for states with from the `viewModel`, and bind the `Failed` state **only** to `showError()` function
* the `showError()` function can be now private
* Call the `getWeather()` function from ViewModel

<br/>

### TODO 🎯 - WeatherListFragment

The `WeatherListFragment` just need to bind incoming weather data:

* Remove functions `onResume()`, `onPause()`, `showError()` and overrides from `WeatherListContract` (if still any)
* Replace `presenter` property with the **SHARED** ViewModel of `WeatherViewModel` with: 

```kotlin
private val viewModel : WeatherViewModel by sharedViewModel()
``` 

In `onViewCreated` function:

* Listen from `viewModel` states and bind the `WeatherViewModel.WeatherListLoaded` **only** to `showWeatherItemList` function. 

**_Note_ 📖:** *You will need to map incoming list content and just use `lasts` property from `WeatherListLoaded` to `WeatherItem`: `showWeatherItemList(state.lasts.map { ... })`* and `WeatherItem.from`

**_Note_ 📖:** *by sharedViewModel() is the equivalent to ViewModelProviders.of(this.activity).get(...), is also lazy and provide constructor dependency injection. We reuse the parent activity ViewModel instance.*

<br/>

### TODO 🎯 - WeatherHeaderFragment

The header part is also bound to the ViewModel as follow:

* Remove `onResume()`, `onPause()`, `showError()` functions and overrides from `WeatherHeaderContract`
* Replace `presenter` property with a **SHARED** `WeatherViewModel` ViewModel with: 

```kotlin
private val viewModel : WeatherViewModel by sharedViewModel()
``` 

* Create the `onViewCreated` function and listen to `viewModel` states. Bind the `WeatherViewModel. WeatherListLoaded` **only** to `showWeather()`, with `location` and `first`
* Fix any `presenter` use with the new `viewModel` property

<br>

## WeatherViewModel and loading events

We want to notify our UI with events that we are trying to load new weather data.

<br>

### TODO 🎯 - WeatherViewModel with loading events

Let's declare our events as follow:

* Update the `WeatherViewModel` to expose a `SingleLiveEvent<ViewModelEvent>` as `events` property
* Add the following events at the end of the `WeatherViewModel` class:

```kotlin
data class ProceedLocation(val location: String) : ViewModelEvent()
data class ProceedLocationError(val location: String, val error: Throwable) : ViewModelEvent()
```

* Rewrite the `loadNewLocation()` to do the same as `getWeather` (⚠️ if you didn't forget to rename it), but with events and one state. Load weather data for given location (push result as `WeatherListLoaded`) and notify events:
	* `ProceedLocation` at beginning of request
	* `ProceedLocationError` if request has error
	* `WeatherListLoaded` if request succeed

**_Warning_ ⚠️:** *You can copy the `getWeather()` function body and don't forget to use <b>the location parameter</b> with the repository to reload a new location: `dailyForecastRepository.getWeather(location)`* 👍

<br/>

### TODO 🎯 - WeatherHeaderFragment with loading events

Let's finalize our `WeatherHeaderFragment` with events:

* Remove `showLocationSearchSucceed()` (we won't nned to restart the view anymore)
* Move Snackbar usage from `promptLocationDialog()` into the new `showLoadingLocation()` function as below:

```kotlin
private fun showLoadingLocation(location: String) {
    Snackbar.make(
        weatherHeader,
        getString(R.string.loading_location) + " $location ...",
        Snackbar.LENGTH_LONG
    )
        .show()
}
```

Now let's use our events:

* Listen to events with the `viewModel` (`WeatherViewModel.ProceedLocation` and `WeatherViewModel. ProceedLocationError` events).
* Bind events to `showLocationSearchFailed()` and `showLoadingLocation()`

The `WeatherListLoaded` is already bound below.

<br/>

### Test & Run it 👍

Check that the app is OK on your device (everything should work and location reload is done without reloading the activity with an intent). 

For unit test:

* Comment `WeatherHeaderPresenterMockTest` and `WeatherListPresenterMockTest` tests 
* Uncomment the `WeatherViewModelMockTest` OR [write your own WeatherViewModelMockTest test](./PartTests#13---weatherviewmodelmocktest)

<br/>

### Next [Part 2: Add database persistence with Room](./Part2.1)