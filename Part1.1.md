

### Steps

* [1.0 - Preparing](./Part1.0)
* [1.1 - First ViewModel & LiveData with Weather Detail View](./Part1.1)
* [1.2 - ViewModel & Events with the Splash View](./Part1.2)
* [1.3 - Shared ViewModel between Activity/Fragments, with the Weather View](./Part1.3)

<br/>

## 1.1 - First ViewModel & LiveData with Weather Detail View

We will begin to work with the *detail* view. This view will simply display weather for given day, that have been choosed from weather view.

Lets update the `DetailPresenter` class, in package `view/detail` to a ViewModel version.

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

* We want to provide `DailyForecastModel` data to our view state. Let's use a **data class**: `data class WeatherDetailState(val weather: DailyForecastModel) : State()` and declare it in the `DetailViewModel` class.

* To expose our ViewModel states, let's write with the `states` property with **LiveData**: `val states = MutableLiveData<State>()`
  
* Now, update the `getDetail()` function to use the `states` property to write `WeatherDetailState`,`LoadingState` and `ErrorState` instead of calling MVP View.

```kotlin
states.value = LoadingState()
states.value = WeatherDetailState(...)
states.value = ErrorState()
```

**_note:_** LiveData property can be updated with `value` or `postValue`. This last is used when app is in background.

### TODO - Update Koin configuration

In `app_module.kt`, delete the presenter declaration:

```kotlin
// Delete this
factory {
    DetailPresenter(get(), get()) as DetailContract.Presenter
}
```

### TODO - DetailActivity

Now, we need to declare our ViewModel in `DetailActivity.kt` in order to use the `getDetail()` function.

* Remove overrides from `DetailContract` 
* Remove onStart and onStop
* In `onCreate()` function, declare the `DetailViewModel` ViewModel:

```kotlin
val viewModel = ViewModelProviders.of(this).get(DetailViewModel::class.java)
```

* Plug the `DetailViewModel` dependencies:

```kotlin
viewModel.apply {
	 // Use the Koin get() function to retrieve dependencies from an Activity 
    weatherRepository = get()
    schedulerProvider = get()
}
```    

* Listen for incoming states and use the Kotlin `When` pattern matching to bind `ErrorState` and `WeatherDetailState`:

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

**note:** *not all states are necessarely bound, it depends on our usage. The view decide to bind what it needs from the given ViewModel _contract_ (the inner State or Event of ViewModel)*



### TODO - DetailViewModelMockTest

Let's update the corresponding unit tests.

* Rename the `DetailPresenterMockTest` to `DetailViewModelMockTest` class
* Your mocked view is now an Android Observer (`android.arch.lifecycle.Observer`) of State:

```kotlin
@Mock
lateinit var view: Observer<State>
```

* Rename your `presenter` property to `viewModel`
* Init your test, update the `before()` function to setup your dependency
* Also make the `view` observe the ViewModel with `observeForever` function: `viewModel.states.observeForever(view)`  
* Uncomment the `InstantTaskExecutorRule` rule (this will help use the Architecture Components with unit tests)
* Test that we have been notified on our `view` with an `ArgumentCaptor`:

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

### Next step: [1.2 - ViewModel & Events with the Splash View](./Part1.2)
