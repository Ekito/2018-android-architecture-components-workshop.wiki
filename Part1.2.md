
### Steps

* [1.0 - Preparing](./Part1.0)
* [1.1 - First ViewModel & LiveData with Weather Detail View](./Part1.1)
* [1.2 - ViewModel & Events with the Splash View](./Part1.2)
* [1.3 - Shared ViewModel between Activity/Fragments, with the Weather View](./Part1.3)


<br/>

![](./img/splash_mvvm.png)

<br/>

## 1.2 - ViewModel & Events with the Splash View

The splash view is displayed only once at app start, to preload the weather to display. 

We want to reload data with our splash screen it every time we open this view. Thus, we can't use LiveData as it will retain the last state of our view. 

That's why we need a more *transient* way of pushing LiveData. An **event** is a particular LiveData type:  `SingleLiveEvent` represents a type of stream, that doesn't retain the last state.

Let's go with the `SplashPresenter` class from package `view/splash`.

<br>

### TODO - Prepare Events

In package `view`, we prepare some global events for later reuse. Write the following `Events.kt` file:


```kotlin
open class Event

object LoadingEvent : Event()

object SuccessEvent : Event()

data class FailedEvent(val error: Throwable) : Event()
```

<br>

### TODO - SplashViewModel

In package `splash`:

* Rename `SplashPresenter` class to `SplashViewModel`
* Remove `SplashContract` file and overrides
* Inherits from `RxViewModel()`
* Keep **dependencies in constructor**, as we will use Koin to inject it for us.

```kotlin
class SplashViewModel(
    private val weatherRepository: WeatherRepository,
    private val schedulerProvider: SchedulerProvider
) : RxViewModel() {
```

* Replace the `view` property with `events` **SingleLiveEvent** property: `val events = SingleLiveEvent<Event>()`

* Update the `getLastWeather()` function to use the `events` SingleLiveEvent prooperty with `LoadingEvent`, `SuccessEvent` and `FailedEvent` events (it's the same LiveData API under the hood, reuse `value` or `postValue()`).

<br>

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
<br>

### TODO - SplashActivity

Let's use our ViewModel in the `SplashActivity` to call `getLastWeather()` and listen for incoming events.

* Remove onStart, onStop functions and overrides from Contract
* Replace the `presenter` property by our ViewModel. Let's do it with Koin:

```kotlin
private val viewModel by viewModel<SplashViewModel>()
```

**_Note_**: *`by viewModel<>()` is the equivalent to `ViewModelProviders.of(this).get(...)` but is lazy  and provide constructor dependency injection*

* In `onCreate` function, listen for incoming events on `viewModel.events`. Bind the 3 used events from the ViewModel as follow:

```kotlin
is LoadingEvent -> showIsLoading()
is SuccessEvent -> showIsLoaded()
is FailedEvent -> showError(...)
```    

* And don't forget to call the `viewModel.getLastWeather()` function
* Fix any use of `presenter` to `viewModel`

<br>

### TODO - SplashViewModelMockTest

Update the corresponding tests in `SplashViewModelMockTest.kt`:

* Rename `SplashPresenterMockTest` class to `SplashViewModelMockTest`
* Uncomment `InstantTaskExecutorRule`
* Rename `presenter` property to `viewModel`
* Change type of `view` property to `Observer<Event>`
* Update `before()` function to observe your viewModel
* Update the tests using `ArgumentCaptor` to check the returned events 

<br>

**Checks that all your tests are passing**

<br/>

### Next step: [1.3 - Shared ViewModel between Activity/Fragments, with the Weather View](./Part1.3)