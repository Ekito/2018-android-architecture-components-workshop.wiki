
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
Let's go with the `SplashPresenter` class from package `view/splash`.

### Why do we need events?

We want to reload data during our splash screen, every time we start it. Thus, we can't use LiveData as it will **retain the last state of our view**. That's why we need a more **transient way** of pushing data with LiveData. **An event** is a represented by a particular LiveData type:  `SingleLiveEvent`. It's a type of stream that **doesn't retain the last state**.

### TL;DR 🚀

Convert the `SplashPresenter` into `SplashViewModel`. Update the `getLastWeather()` function to push events with `SingleLiveEvent` (`Proceed`, `Success` and `Fail` events).  Update the `SplashActivity` to use the ViewModel instead of Presenter.

<br>

### TODO 🎯 - Prepare Events

In package `view`, we prepare some generics events for later use. Write the following `Events.kt` file:


```kotlin
/**
 * Abstract Event from ViewModel
 */
open class ViewModelEvent

/**
 * Generic Pending Event
 */
object Pending : ViewModelEvent()

/**
 * Generic Success Event
 */
object Success : ViewModelEvent()

/**
 * Generic Failed Event
 */
data class Fail(val error: Throwable) : ViewModelEvent()
```

<br>

### TODO 🎯 - SplashViewModel

In package `splash`:

* create `SplashViewModel` class and make it inherits from `RxViewModel`
* Use the following **dependencies in constructor**, as we will use Koin to inject it for us.

```kotlin
class SplashViewModel(
    private val weatherRepository: WeatherRepository,
    private val schedulerProvider: SchedulerProvider
) : RxViewModel() {
```

* Write the `events` LiveData property backed by **SingleLiveEvent**: 

```kotlin
private val _events = SingleLiveEvent<ViewModelEvent>()
val events: LiveData<ViewModelEvent>
     get() = _events
```

* Copy the `getLastWeather()` function from `SplashPresenter`, and use the `events` SingleLiveEvent prooperty with `Pending`, `Success` and `Failed` events instead of View calls (it's the same LiveData API under the hood, reuse `value` or `postValue()`).

<br>

### TODO 🎯 - Update Koin configuration

In `app_module.kt`, replace the presenter configuration to the ViewModel one:

From

```kotlin
// Replace SplashPresenter declaration
factory<SplashContract.Presenter> { SplashPresenter(get(), get()) }
```

to

```kotlin
// declare SplashViewModel for Splash View
viewModel { SplashViewModel(get(), get()) }
```
<br>

### TODO 🎯 - SplashActivity

Let's setup our ViewModel in the `SplashActivity` to call `getLastWeather()` and listen for incoming events.

* Remove `onStart()`, `onStop()` functions and overrides from Contract

Replace the `presenter` property by our ViewModel. Let's do it with Koin:

* declare `SplashViewModel` with Koin:

```kotlin
// Declare SplashViewModel with Koin and allow constructor dependency injection
private val viewModel : SplashViewModel by viewModel()
```

* In `onCreate()` function, listen for incoming events on `viewModel.events`. Bind the 3 used events from the ViewModel as follow:

```kotlin
is Pending -> showIsLoading()
is Success -> showIsLoaded()
is Fail -> showError(...)
```    

* And don't forget to call the `viewModel.getLastWeather()` function to start loading weather data
* Fix any use of `presenter` to `viewModel`

**⚠️_Note_⚠️:** *`by viewModel()` is the equivalent to `ViewModelProviders.of(this).get(...)` but is lazy  and provide constructor dependency injection*

<br>

### Test & Run it 👍

Check that the app is OK on your device (you can start the app and load default weather). 

For unit test: 

* Comment `SplashPresenterMockTest` test 
* Uncomment the `SplashViewModelMockTest` OR [write your own SplashViewModelMockTest test](./PartTests#12---splashviewmodelmocktest)
* You can safely remove `SplashPresenter` file

<br/>



### Next step: [1.3 - Shared ViewModel between Activity/Fragments, with the Weather View](./Part1.3)