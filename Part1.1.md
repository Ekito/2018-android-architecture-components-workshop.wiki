

### Steps

* [1.0 - Preparing](./Part1.0)
* [1.1 - First ViewModel & LiveData with Weather Detail View](./Part1.1)
* [1.2 - ViewModel & Events with the Splash View](./Part1.2)
* [1.3 - Shared ViewModel between Activity/Fragments, with the Weather View](./Part1.3)


![](./img/detail_mvvm.png)

<br>


## 1.1 - First ViewModel & LiveData with Weather Detail View

This view simply displays weather detail chosen from weather view. Let's update the `DetailPresenter` class from package `view/detail` to a ViewModel version.

### TL;DR 🚀

Convert the `DetailPresenter` into `DetailViewModel`. Update the `getDetail()` function to push states with `LiveData` (`WeatherDetail`,`IsLoading` and `HasError`).  Update the `DetailActivity` to use the ViewModel instead of Presenter.

<br>

### TODO 🎯 - DetailViewModel

Let's rework our Presenter as a ViewModel:

* Rename `DetailPresenter` class to `DetailViewModel`
* Remove `DetailContract` and its function overrides
* `DetailViewModel` must now inherits from `RxViewModel()`
* We won't use any constructor injection for now, as the default ViewModel factory doesn't allow us to do so (In next exercises, we will use Koin). Then make constructor arguments as `lateinit var` properties:

```kotlin
class DetailViewModel : RxViewModel() {

	/*
	 * Dependencies out of constructor. Will be filled later by DetailActivity
	 */
	lateinit var dailyForecastRepository: DailyForecastRepository
	lateinit var schedulerProvider: SchedulerProvider
```    

* Write a **data class** to represent our view state, at the end of `DetailViewModel` class: 

```kotlin
data class WeatherDetail(val weather: DailyForecast) : ViewModelState()
```

* Replace `view` property with a **LiveData** property called **states** (backend on private `MutableLiveData`): 

```kotlin
private val _states = MutableLiveData<ViewModelState>()
val states: LiveData<ViewModelState>
    get() = _states
```

* Update the `getDetail()` function to use the `states` property to write `WeatherDetailState`,`LoadingState` and `ErrorState` instead of calling MVP View.

```kotlin
_states.value = IsLoading
_states.value = WeatherDetail(...)
_states.value = HasError(...)
```

**_Note ⚠️ :_** *LiveData property can be updated with `value` or `postValue`. This last is used when app is in background.*

<br>

### TODO 🎯 - Update Koin configuration

Android Architecture ViewModel API is used here without any dependency injection support for this exercise. 
In `app_module.kt`, just delete the presenter declaration from Koin:

```kotlin
// Delete this
factory<DetailContract.Presenter> { DetailPresenter(get(), get()) }
```

<br>

### TODO 🎯 - DetailActivity

We need to declare our ViewModel in `DetailActivity.kt` in order to use the `getDetail()` function and listen to ViewModel states.

* Remove overrides from `DetailContract` 
* Remove `onStart()`, `onStop()` functions and `presenter` property
* In `onCreate()` function, declare the `DetailViewModel` ViewModel with `ViewModelProviders`:

```kotlin
val detailViewModel = ViewModelProviders.of(this).get(DetailViewModel::class.java)
```

* Then get dependencies for `DetailViewModel` with Koin:

```kotlin
// Apply dependencies "manually"
detailViewModel.apply {
            // import org.koin.android.ext.android.get to use the get() function, to retrieve dependencies from an Activity
            dailyForecastRepository = get()
            schedulerProvider = get()
        }
```    

* And now let's observe our `viewModel` for incoming states. We use the Kotlin `When` pattern matching to bind `HasError` and `WeatherDetail`:

```kotlin
detailViewModel.states.observe(this, Observer { state ->
	when (state) {
            is ErrorState -> showError(state.error)
	    is DetailViewModel.WeatherDetail -> showDetail(state.weather)
	}
})
``` 

* Finally, call the `getDetail()` function from `detailViewModel`, with `detailId` property

**Note ⚠️:** *not all states are necessarily bound, it depends on our usage. The view decide to bind what it needs from the given ViewModel _contract_ (the inner State or Event of ViewModel)*

<br>

### Test & Run it 👍

Check that the app is OK on your device (you can select a weather detail). 

For unit test: 

* Comment `DetailPresenterMockTest` test 
* Uncomment the `DetailViewModelMockTest` OR [write your own DetailViewModelMockTest test](./PartTests#11---detailviewmodelmocktest)

<br/>

### Next step: [1.2 - ViewModel & Events with the Splash View](./Part1.2)
