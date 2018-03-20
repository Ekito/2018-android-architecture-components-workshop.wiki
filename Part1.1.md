
## Part 1: MVP to MVVM with Arch Components

Migrate app from MVP to MVVM with Android Architecture Components

### Steps

* [1.0 - Preparing](./Part1.0)
* [1.1 - First ViewModel & LiveData with Weather Detail View](./Part1.1)
* [1.2 - ViewModel & Events with the Splash View](./Part1.2)
* [1.3 - Shared ViewModel between Activity/Fragments, with the Weather View](./Part1.3)

<br/>
<br/>

## 1.1 - First ViewModel & LiveData with Weather Detail View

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
  
* Now, update the `getDetail()` function to use the `states` property to write `WeatherDetailState`,`LoadingState` and `ErrorState` instead of calling MVP View.

```kotlin
states.value = LoadingState()
states.value = WeatherDetailState(...)
states.value = ErrorState()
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

* Listen for incoming states, and use the `When` pattern matching from Kotlin to bind `ErrorState` and `WeatherDetailState`:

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

**note:** *not all states from view are necessarely bound. The view decide to bind what it needs from the given ViewModel _contract_ (the inner State or Event of ViewModel)*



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
**note:** *InstantTaskExecutorRule makes your LiveData run instantly*

<br/>
<br/>

### Next step: [1.2 - ViewModel & Events with the Splash View](./Part1.2)
