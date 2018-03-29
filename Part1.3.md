
### Steps

* [1.0 - Preparing](./Part1.0)
* [1.1 - First ViewModel & LiveData with Weather Detail View](./Part1.1)
* [1.2 - ViewModel & Events with the Splash View](./Part1.2)
* [1.3 - Shared ViewModel between Activity/Fragments, with the Weather View](./Part1.3)

<br/>

## 1.3 - Shared ViewModel between Activity/Fragments, with the Weather View

The weather view displays all the weather data for current day and for next days. 

We will write a **shared ViewModel** for all components of the Weather View (WeatherActivity, WeatherHeaderFragment and WeatherListFragment). For this, we will use states and events.

<br/>

## WeatherViewModel and weather data states

### TODO - Clean up

Make some clean up:

* Remove `WeatherListPresenter`
* Remove `WeatherListContract` & `WeatherHeaderContract` and overrides in `WeatherHeaderPresenter` and `WeatherListPresenter`

<br/>

### TODO - WeatherViewModel with States

Let's start our WeatherViewModel:

* Rename `WeatherHeaderPresenter` to `WeatherViewModel`
* Rename `getWeatherOfTheDay()` to `getWeather()`
* Remove `view` property
* Add the following `WeatherListState` data class at the end of the ViewModel:

```kotlin
data class WeatherListState(
        val location: String,
        val first: DailyForecastModel,
        val lasts: List<DailyForecastModel>
    ) : State() {
        companion object {
            fun from(location: String, list: List<DailyForecastModel>): WeatherListState {
                return if (list.isEmpty()) error("weather list should not be empty")
                else WeatherListState(location, list.first(), list.takeLast(list.size - 1))
            }
        }
    }
```  

* Expose states with LiveData as a `states` property 
* Update `getWeather()` function to use `states` with `LoadingState`, `WeatherListState` & `ErrorState`
* Empty the `loadNewLocation()` function (we don't need it for now)

<br/>

### TODO - Update Koin configuration

In `app_module.kt`, jst replace the presenters configuration to viewModel declaration:

From

```kotlin
// Presenter for ResultHeader View
factory {
    WeatherHeaderPresenter(get(), get(), get()) as WeatherHeaderContract.Presenter
}
// Presenter for ResultList View
factory {
    WeatherListPresenter(get(), get(), get()) as WeatherListContract.Presenter
}
```

to

```kotlin
viewModel { WeatherViewModel(get(), get(), get()) }
```

<br/>

### TODO - WeatherActivity

The `WeatherActivity` is now responsible to launch the call on `getWeather()`, and handle global error. The `WeatherViewModel` will retain weather data for all other parts of the view. 

* Declare the `WeatherViewModel` with: `private val viewModel by viewModel<WeatherViewModel>()` 
* Listen for states with from the `viewModel`, and bind the `ErrorState` **only** to `showError` function
* Call the `getWeather()` fucntion from ViewModel

<br/>

### TODO - WeatherListFragment

The `WeatherListFragment` just need to bind incoming weather data:

* Remove onResume, onPause, showError
* Declare the **SHARED** ViewModel `WeatherViewModel` with: 

```kotlin
private val viewModel by sharedViewModel<WeatherViewModel>()
``` 

* Listen from `viewModel` states in `onViewCreated` function, and bind the `WeatherViewModel.WeatherListState` **only** to `showWeatherItemList` function. 

You will need to map incoming list content (just use `lasts` property from `WeatherListState`) to `WeatherItem`:

```kotlin
is WeatherViewModel.WeatherListState -> showWeatherItemList(state.lasts.map { ... })
```

<br/>

### TODO - WeatherHeaderFragment

The header part is also bound to the ViewModel as follow:

* Remove overrides from `WeatherHeaderContract` and `presenter` property
* Remove onResume, onPause, showError
* Declare the **SHARED** `WeatherViewModel` with: 

```kotlin
private val viewModel by sharedViewModel<WeatherViewModel>()
``` 

* Listen from `viewModel` states, and bind the `WeatherViewModel.WeatherListState` **only** to `showWeather` function
* Be sure to have the empty function `loadNewLocation(location : String)` in `WeatherViewModel`

<br>

## WeatherViewModel and loading events

We want to notify our UI with events that we are trying to load a new location.

<br>

### TODO - WeatherViewModel with loading events

Let's declare our events:

* Update the `WeatherViewModel` to expose a `SingleLiveEvent<Event>` with a `events` property
* Add the following events at the end of the `WeatherViewModel` class:

```kotlin
data class LoadingLocationEvent(val location: String) : Event()
data class LoadLocationFailedEvent(val location: String, val error: Throwable) : Event()
```

* Write the `loadNewLocation()` function to load weather data for given location and push `WeatherListState`. Events will be used: 
        * `WeatherListState` at end of request to push new state
	* `LoadingLocationEvent` at beginning of request
	* `LoadLocationFailedEvent` if request failed

**_Note_**:*You can will reuse the `getWeather()` function*

<br/>

### TODO - WeatherHeaderFragment with loding events

Let's update our `WeatherHeaderFragment` with events:

* Listen to events with the `viewModel`, and bind the `WeatherViewModel.LoadingLocationEvent` and `WeatherViewModel.LoadLocationFailedEvent` events:

```kotlin
is WeatherViewModel.LoadingLocationEvent -> showLoadingLocation(...)
is WeatherViewModel.LoadLocationFailedEvent -> showLocationSearchFailed(...)
```

* Remove `showLocationSearchSucceed()`
* Extract Snackbar usage from `promptLocationDialog()` to:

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

* Fix `showLocationSearchFailed()` to use viewModel

**_Note_**: *the `WeatherListState` is already catched to be displayed*

<br/>

### TODO - WeatherViewModelMockTest

Let's update our tests. From the `WeatherHeaderPresenterMockTest` class:

* Rename `WeatherHeaderPresenterMockTest` class to `WeatherViewModelMockTest`
* Delete `WeatherListPresenterMockTest `
* Rename `presenter` property to `viewModel`
* Change type of `view` property to `Observer<State>`, and rename it `statesView`
* Add a new view, `eventsView` of type `Observer<Event>` 
* Uncomment `InstantTaskExecutorRule`
* Update `before()` function to observe with `statesView` and `eventsView`
* Update the tests using `ArgumentCaptor` to check the returned events 

<br>

**Checks that all your tests are passing**

<br/>

### Next [Part 2: Add database persistence with Room](./Part2.1)