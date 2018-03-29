

### Steps

* [1.0 - Preparing](./Part1.0)
* [1.1 - First ViewModel & LiveData with Weather Detail View](./Part1.1)
* [1.2 - ViewModel & Events with the Splash View](./Part1.2)
* [1.3 - Shared ViewModel between Activity/Fragments, with the Weather View](./Part1.3)

<br/>

## 1.1 - First ViewModel & LiveData with Weather Detail View

We will begin to work with the *detail* view. This view simply displays weather hat has been chosen from weather view.

Let's update the `DetailPresenter` class, in package `view/detail` to a ViewModel version.

### TODO - DetailViewModel

Let's rework our Presenter as a ViewModel:

* Rename `DetailPresenter` class to `DetailViewModel`
* Remove `DetailContract` and its overrides
* `DetailViewModel` must now inherits from `RxViewModel()`
* Make constructor arguments as `lateinit var` properties:

```kotlin
class DetailViewModel : RxViewModel() {

    lateinit var weatherRepository: WeatherRepository
    lateinit var schedulerProvider: SchedulerProvider
```    

* Write a **data class** to represent our view state: `data class WeatherDetailState(val weather: DailyForecastModel) : State()` and declare it in the `DetailViewModel` class.
* Replace `view` property with a **LiveData** property called **states**: `val states = MutableLiveData<State>()`
* Update the `getDetail()` function to use the `states` property to write `WeatherDetailState`,`LoadingState` and `ErrorState` instead of calling MVP View.

```kotlin
states.value = LoadingState
states.value = WeatherDetailState(...)
states.value = ErrorState(...)
```

**_note:_** LiveData property can be updated with `value` or `postValue`. This last is used when app is in background.

<br>

### TODO - Update Koin configuration

Android Architecture ViewModel API is used here without any dependency injection support for this exercise. 
In `app_module.kt`, delete the presenter declaration:

```kotlin
// Delete this
factory {
    DetailPresenter(get(), get()) as DetailContract.Presenter
}
```

<br>

### TODO - DetailActivity

We need to declare our ViewModel in `DetailActivity.kt` in order to use the `getDetail()` function and listen to ViewModel states.

* Remove overrides from `DetailContract` 
* Remove onStart, onStop functions and `presenter` property
* In `onCreate()` function, declare the `DetailViewModel` ViewModel with `ViewModelProviders`:

```kotlin
val viewModel = ViewModelProviders.of(this).get(DetailViewModel::class.java)
```

* Then get dependencies for `DetailViewModel` with Koin:

```kotlin
viewModel.apply {
    // Use the Koin org.koin.android.ext.android.get() function to retrieve dependencies from an Activity 
    weatherRepository = get()
    schedulerProvider = get()
}
```    

* And now let's observe our `viewModel` for incoming states. We use the Kotlin `When` pattern matching to bind `ErrorState` and `WeatherDetailState`:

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

* Finally, call the `getWeather()` function from `viewModel`, with `detailId` property

**note:** *not all states are necessarily bound, it depends on our usage. The view decide to bind what it needs from the given ViewModel _contract_ (the inner State or Event of ViewModel)*

<br>

### TODO - DetailViewModelMockTest

Let's update the corresponding unit tests.

* Rename the `DetailPresenterMockTest` to `DetailViewModelMockTest` class
* Your mocked view is now an Android Observer (`android.arch.lifecycle.Observer`) of State:

```kotlin
@Mock
lateinit var view: Observer<State>
```

* Rename your `presenter` property to `viewModel` and change its type to `DetailViewModel`

Let's update the `before()` function to setup your dependency:

* Also make the `view` observe the ViewModel with `observeForever` function: `viewModel.states.observeForever(view)`  
* Uncomment the `InstantTaskExecutorRule` rule (this will help use the Architecture Components with unit tests)

Now update the tests to check that `view` has been notified with an `ArgumentCaptor`:

```kotlin
// setup ArgumentCaptor
val arg = ArgumentCaptor.forClass(State::class.java)
// Here we expect 2 calls on view.onChanged
verify(view, times(2)).onChanged(arg.capture())
	
val values = arg.allValues
// Test obtained values in order
Assert.assertEquals(2, values.size)
Assert.assertEquals(LoadingState, values[0])
Assert.assertEquals(DetailViewModel.WeatherDetailState(weather), values[1])
```
**note:** *InstantTaskExecutorRule makes your LiveData run instantly*

<br/>

### Next step: [1.2 - ViewModel & Events with the Splash View](./Part1.2)
