# Part 1: MVP to MVVM with Arch Components

Migrate app from MVP to MVVM with Android Architecture Components


# Steps

## 0. Preparing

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
	* SingleLiveEvent 
* Arguments.kt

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

## 1. First ViewModel & LiveData with Weather Detail View

Our First View Model to migrate. Lets update the `DetailPresenter` class, in package `view/detail` to a ViewModel version.

### TODO - DetailViewModel

* Rename `DetailPresenter` class to `DetailViewModel`
* Remove `DetailContract` file and overrides on `DetailViewModel`
* Remove `view` property
* `DetailViewModel` must now inherits from `RxViewModel()`
* With standard ViewModel Architecture API, we can't inject directly our constructor. Then our constructor is reduced as its minimum, and dependencies are expressed as `lateinit var` properties to be later filled:

```kotlin
class DetailViewModel : RxViewModel() {

    lateinit var weatherRepository: WeatherRepository
    lateinit var schedulerProvider: SchedulerProvider
```    

* We want to push the `DailyForecastModel` in our view state. We will use a **data class** to describe our main state: `data class WeatherDetailState(val weather: DailyForecastModel) : State()` -- (declared in the `DetailViewModel` class)

* We need to expose our ViewModel states. Let's write with the `states` **LiveData** property: `val states = MutableLiveData<State>()`
  
* Now, update the `getDetail()` function to use the `states` property to write `WeatherDetailState`,`LoadingState` and `ErrorState`: `states.value = WeatherDetailState(...)` instead of calling MVP View

```kotlin
fun getDetail(id: String) {
    states.value = LoadingState()
    launch {
        weatherRepository.getWeatherDetail(id).with(schedulerProvider).subscribe(
            { detail ->
                states.value = WeatherDetailState(detail)
            }, { error -> states.value = ErrorState(error) })
    }
}
```

### TODO - Update Koin configuration

In `app_module.kt`, delete the presenter declaration:

```kotlin
factory {
    DetailPresenter(get(), get()) as DetailContract.Presenter
}
```

### TODO - DetailActivity

We need to declare our ViewModel in `DetailActivity.kt`, to call later `getDetail()`.

* Remove overrides from `DetailContract` 
* Remove onStart and onStop, used for MVP
* In `onCreate()` function, declare the `DetailViewModel` ViewModel:

```kotlin
val viewModel = ViewModelProviders.of(this).get(DetailViewModel::class.java)
```

* Fill `DetailViewModel` dependencies with Koin:

```kotlin
viewModel.apply {
	 // Use the Koin get() function, to retrieve a dependency from an Activity 
    weatherRepository = get()
    schedulerProvider = get()
}
```    

* Listen for incoming states, and use the `When` pattern matching from Kotlin like follow:

```kotlin
viewModel.states.observe(this, Observer { state ->
	    state?.let {
	        when (state) {
	            is ErrorState -> showError(state.error)
	            is DetailViewModel.WeatherDetailState -> showDetail(state.weather)
	        }
	    }
	})
``` 

* Now we can call the `getWeather()` function, with `detailId` property


### TODO - DetailViewModelMockTest

* Rename the `DetailPresenterMockTest` to `DetailViewModelMockTest` class
* Your mocked view is now an Observer of State:

```kotlin
@Mock
lateinit var view: Observer<State>
```

* Rename your `presenter` property to `viewModel`
* Init your test, update the `before()` function to setup your dependency
* Also make the `view` observe the ViewModel with `observeForever` function: `viewModel.states.observeForever(view)`  
* Uncomment the `InstantTaskExecutorRule` rule
* To test that we have been notified on our `view`, we can use an `ArgumentCaptor` like:

```kotlin
// setup ArgumentCaptor
val arg = ArgumentCaptor.forClass(State::class.java)
// Here we expect 2 calls on view.onChanged
verify(view, times(2)).onChanged(arg.capture())
	
val values = arg.allValues
// Test obtained values in order
Assert.assertEquals(2, values.size)
Assert.assertEquals(LoadingState(), values[0])
Assert.assertEquals(DetailViewModel.WeatherDetailState(weather), values[1])
```

<br/>
<br/>

## 2. ViewModel & Events with the Splash View

Our second View Model to migrate. The `SplashPresenter` class from package `view/splash`. But for this screen, we don"t want to keep the last state of the view. We want to reload it every time we open this view. We can't use LiveData as it will retain the last state of our view. Then we must use events, and more particularly the `SingleLiveEvent` type that make events over `LiveData`.

### TODO - Prepare Events

In package `view`, we will prepare the global events file. Write the following `Events.kt`:


```kotlin
open class Event

class LoadingEvent : Event() {
    override fun equals(other: Any?) = other is LoadingEvent
    override fun hashCode() = javaClass.hashCode()
}

class SuccessEvent : Event() {
    override fun equals(other: Any?) = other is SuccessEvent
    override fun hashCode() = javaClass.hashCode()
}

data class FailedEvent(val error: Throwable) : Event()
```

This file contains generic events that can be used by ViewModel.


### TODO - SplashViewModel

* Rename `SplashPresenter` class to `SplashViewModel`
* Remove `SplashContract` file and overrides
* Remove `view` property
* `SplashViewModel` must now inherits from `RxViewModel()`
* We keep our dependencies in constructor, as we will use Koin to inject it for us.

```kotlin
class SplashViewModel(
    private val weatherRepository: WeatherRepository,
    private val schedulerProvider: SchedulerProvider,
    private val locationRepository: LocationRepository
) : RxViewModel() {
```

* We need to expose our ViewModel evnts. Let's write with the `events` **SingleLiveEvent** property: `val events = SingleLiveEvent<Event>()`

* Update the `getLastWeather()` function, to use the `events` SingleLiveEvent prooperty with `LoadingEvent`, `SuccessEvent` and `FailedEvent` events.


### TODO - Update Koin configuration

In `app_module.kt`, replace the presenter configuration to the viewModel one:

From

```kotlin
factory {
    SplashPresenter(get(), get(), get()) as SplashContract.Presenter
}
```

to

```kotlin
viewModel { SplashViewModel(get(), get(), get()) }
```

### TODO - SplashActivity

We need to declare our ViewModel in `SplashActivity.kt` to call `getLastWeather()` and listen to events.

* Remove onStart and onStop functions, overrides from Contract
* Let's use a ViewModel that is injected by constructor. Let's do it with Koin, and declare our viewModel property:

```kotlin
private val viewModel by viewModel<SplashViewModel>()
```

**_Note_**: the Koin `by viewModel<>` declaration is the equivalent to `ViewModelProviders.of(this).get(...)` in lazy version, with constructor injection

* In `onCreate` function, listen for incoming events on `viewModel.events`. Bind the 3 used events from the ViewModel: `viewModel.events.observe(this, Observer { event ->`

```kotlin
is LoadingEvent -> showIsLoading()
is SuccessEvent -> showIsLoaded()
is FailedEvent -> showError(event.error)
```    

* And don't forget to call the `viewModel.getLastWeather()` function
* Fix showError function, to use `viewModel` instead of `presenter`


### TODO - SplashViewModelMockTest

Update the corresponding tests:

* Rename `SplashPresenterMockTest` class to `SplashViewModelMockTest`
* Uncomment `InstantTaskExecutorRule`
* Rename `presenter` property to `viewModel`
* Change type of `view` property to `Observer<Event>`
* Update `before()` function to observe your viewModel (`viewModel.events.observeForever(view)`)
* Update the tests using `ArgumentCaptor` to check the returned events 

<br/>
<br/>

## 3. Shared ViewModel between Activity/Fragments, with the Weather View

Our last ViewModel will be shared by all components from Weather View. We will make states that can be bound by WeatherActivity, WeatherHeaderFragment and WeatherListFragment.

### TODO - Clean up

* Remove `WeatherListPresenter`
* Remove `WeatherListContract` & `WeatherHeaderContract` and overrides in `WeatherHeaderPresenter`

### TODO - WeatherViewModel with States

* Rename `WeatherHeaderPresenter` to `WeatherViewModel`
* Rename `getWeatherOfTheDay()` to `getWeather()`
* Remove `view` property
* Add the `WeatherListState` class at the end of the ViewModel:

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

* Expose a flux of `State` with MutableLiveData property `states` 
* Update `getWeather()` function to use `states` with `LoadingState`, `WeatherListState` & `ErrorState`

```kotlin
 fun getWeather() {
    states.value = LoadingState()
    launch {
        val lastLocation = locationRepository.lastLocation
        weatherRepository.getWeather(lastLocation)
            .with(schedulerProvider)
            .subscribe(
                { weather -> states.value = WeatherListState.from(lastLocation, weather) },
                { error -> states.value = ErrorState(error) })
    }
}
```

* Remove the `loadNewLocation()` function

### TODO - Update Koin configuration

In `app_module.kt`, replace the presenters configuration to one viewModel:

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

### TODO - WeatherActivity

* Declare the `WeatherViewModel` with Koin: `private val viewModel by viewModel<WeatherViewModel>()` 
* Listen to states with the `viewModel`, and bind the `ErrorState` **only**

```kotlin
is ErrorState -> showError(state.error)
``` 

* Call the `getWeather()` fucntion from ViewModel


### TODO - WeatherListFragment

* Remove overrides from `WeatherListContract` and `presenter` property
* Remove onResume, onPause, showError
* Declare the **SHARED** `WeatherViewModel` with Koin: `private val viewModel by sharedViewModel<WeatherViewModel>()` 
* Listen to states with the `viewModel` in `onViewCreated` function, and bind the `WeatherViewModel.WeatherListState` **only**. Map list content `state.lasts` to `WeatherItem`:

```kotlin
is WeatherViewModel.WeatherListState -> showWeatherItemList(state.lasts.map { WeatherItem.from(it) })
```

### TODO - WeatherHeaderFragment

* Remove overrides from `WeatherHeaderContract` and `presenter` property
* Remove onResume, onPause, showError
* Declare the **SHARED** `WeatherViewModel` with Koin: `private val viewModel by sharedViewModel<WeatherViewModel>()` 
* Listen to states with the `viewModel`, and bind the `WeatherViewModel.WeatherListState` **only**

```kotlin
is WeatherViewModel.WeatherListState -> showWeather(state.location,state.first)
```

* Create empty function `loadNewLocation(location : String)` in `WeatherViewModel`


### TODO - WeatherViewModel with Load Events

Now we need to handle events, to inform our view that we try to reload a new weather from given location. We use events, to not push states and break actual views, but side events that let the UI decide what to do on given events.

* Update the `WeatherViewModel`, to expose a `SingleLiveEvent<Event>` with a `events` property
* Add the following events, at the end of the `WeatherViewModel` class:

```kotlin
data class LoadingLocationEvent(val location: String) : Event()
data class LoadLocationFailedEvent(val location: String, val error: Throwable) : Event()
```

* Update a `loadNewLocation()` function to get weather for given location (`weatherRepository.getWeather(lastLocation)`), push `WeatherListState` if Ok but with sending `LoadingLocationEvent` and `LoadLocationFailedEvent`. You can will reuse/refactor the `getWeather()` function.

```kotlin
fun loadNewLocation(newLocation: String) {
    events.value = LoadingLocationEvent(newLocation)
    locationRepository.lastLocation = newLocation
    launch {
        weatherRepository.getWeather(newLocation)
            .with(schedulerProvider)
            .subscribe(
                { weather -> states.value = WeatherListState.from(newLocation, weather) },
                { error -> events.value = FailedEvent(error) })
    }
}
```

### TODO - WeatherHeaderFragment with Load Events

* Listen to events with the `viewModel`, and bind the `WeatherViewModel.LoadingLocationEvent` and `WeatherViewModel.LoadLocationFailedEvent` events:

```kotlin
is WeatherViewModel.LoadingLocationEvent -> showLoadingLocation(event.location)
is WeatherViewModel.LoadLocationFailedEvent -> showLocationSearchFailed(event.location, event.error)
```

* Remove `showLocationSearchSucceed()`
* Extract Snackbar show on loading, from `promptLocationDialog()` into:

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


### TODO - WeatherViewModelMockTest

From the `WeatherHeaderPresenterMockTest` class:

* Rename `WeatherHeaderPresenterMockTest` class to `WeatherViewModelMockTest`
* Delete `WeatherListPresenterMockTest `
* Rename `presenter` property to `viewModel`
* Change type of `view` property to `Observer<State>`, and rename it `statesView`
* Add a new view, `eventsView` of type `Observer<Event>` 
* Uncomment `InstantTaskExecutorRule`
* Update `before()` function to observe with `statesView` and `eventsView`
* Update the tests using `ArgumentCaptor` to check the returned events 

