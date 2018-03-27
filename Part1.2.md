
### Steps

* [1.0 - Preparing](./Part1.0)
* [1.1 - First ViewModel & LiveData with Weather Detail View](./Part1.1)
* [1.2 - ViewModel & Events with the Splash View](./Part1.2)
* [1.3 - Shared ViewModel between Activity/Fragments, with the Weather View](./Part1.3)

<br/>

## 1.2 - ViewModel & Events with the Splash View

The splash view is displayed only once at app start, to preload the weather to display. 

Here we target the `SplashPresenter` class from package `view/splash`. We want to reload it every time we open this view. The, we can't use LiveData as it will retain the last state of our view. 

That's why we need a more *transient* way of pushing LiveData. An **event** is a particular LiveData type:  `SingleLiveEvent` represents a type of stream, that don't retain last state.

### TODO - Prepare Events

In package `view`, we will prepare the generics events to reuse later. Write the following `Events.kt` file:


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


### TODO - SplashViewModel

From package `splash`:

* Rename `SplashPresenter` class to `SplashViewModel`
* Remove `SplashContract` file and overrides and remove `view` property
* Inherits from `RxViewModel()`
* We keep our **dependencies in constructor**, as we will use Koin to inject it for us.

```kotlin
class SplashViewModel(
    private val weatherRepository: WeatherRepository,
    private val schedulerProvider: SchedulerProvider,
    private val locationRepository: LocationRepository
) : RxViewModel() {
```

* We need to expose our ViewModel events. Let's write with the `events` **SingleLiveEvent** property: `val events = SingleLiveEvent<Event>()`

* Update the `getLastWeather()` function, to use the `events` SingleLiveEvent prooperty with `LoadingEvent`, `SuccessEvent` and `FailedEvent` events (it's the same LiveData API under the hood, reuse `value` or `postValue()`).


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

We need to use our ViewModel in `SplashActivity.kt` to call `getLastWeather()` and listen for incoming events.

* Remove onStart and onStop functions, remove overrides from Contract
* Let's use a ViewModel that is injected by constructor. Let's do it with Koin and declare our viewModel property:

```kotlin
private val viewModel by viewModel<SplashViewModel>()
```

**_Note_**: *the Koin `by viewModel<>()` declaration is the equivalent to `ViewModelProviders.of(this).get(...)` in lazy version, with constructor dependency injection*

* In `onCreate` function, listen for incoming events on `viewModel.events`. Bind the 3 used events from the ViewModel as follow:

```kotlin
is LoadingEvent -> showIsLoading()
is SuccessEvent -> showIsLoaded()
is FailedEvent -> showError(...)
```    

* And don't forget to call the `viewModel.getLastWeather()` function
* Fix any use of `presenter` to `viewModel`


### TODO - SplashViewModelMockTest

Update the corresponding tests in `SplashViewModelMockTest.kt`:

* Rename `SplashPresenterMockTest` class to `SplashViewModelMockTest`
* Uncomment `InstantTaskExecutorRule`
* Rename `presenter` property to `viewModel`
* Change type of `view` property to `Observer<Event>`
* Update `before()` function to observe your viewModel
* Update the tests using `ArgumentCaptor` to check the returned events 

<br/>

### Next step: [1.3 - Shared ViewModel between Activity/Fragments, with the Weather View](./Part1.3)