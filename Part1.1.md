

### Steps

* [1.0 - Preparing](./Part1.0)
* [1.1 - First ViewModel & LiveData with Weather Detail View](./Part1.1)
* [1.2 - ViewModel & Events with the Splash View](./Part1.2)
* [1.3 - Shared ViewModel between Activity/Fragments, with the Weather View](./Part1.3)


![](./img/detail_mvvm.jpeg)

<br>


## 1.1 - First ViewModel & LiveData with Weather Detail View

This view simply displays weather detail chosen from weather view. Let's start our new ViewModel class from the `DetailPresenter` class (package `view/detail`).

### TL;DR 🚀

Create the `DetailViewModel` class from the `DetailPresenter` class. Write the `getDetail()` function to push states with `LiveData` (as `Loading`,`DetailLoaded` and `Failed` states).  Update the `DetailActivity` to use the ViewModel instead of Presenter.

<br>

### TODO 🎯 - DetailViewModel

Let's **create our ViewModel class**:

* Create class `DetailViewModel` in `detail` package and make it inherits from `RxViewModel`

We won't use any constructor injection for now, as the default ViewModel API doesn't allow us to do so (In next exercises, we will use Koin). 

* Write the following **properties**:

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
data class DetailLoaded(val weather: DailyForecast) : ViewModelState()
```

* Add **LiveData** property called **states** (backed by private `MutableLiveData`): 

```kotlin
private val _states = MutableLiveData<ViewModelState>()
val states: LiveData<ViewModelState>
    get() = _states
```

* **Copy the `getDetail()` function** from `DetailPresenter` and use the `states` property to write `Detail`,`Loading` and `Failed` instead of calling MVP View.

```kotlin
_states.value = Loading
_states.value = DetailLoaded(...)
_states.value = Failed(...)
```

**_Warning_ ⚠️:** *LiveData property can be updated with `value` or `postValue`. This last is used when app is in background.*

<br>

### TODO 🎯 - Update Koin configuration

Android Architecture ViewModel API is used here without any dependency injection support for this exercise. 
In `app_module.kt`, just **delete the presenter declaration** from Koin:

```kotlin
// Delete this
factory<DetailContract.Presenter> { DetailPresenter(get(), get()) }
```

<br>

### TODO 🎯 - DetailActivity

We need to declare our ViewModel in `DetailActivity.kt` in order to use the `getDetail()` function and listen to ViewModel states.

* Remove **overrides** from `DetailContract` 
* Remove `onStart()`, `onStop()` functions and **`presenter` property**

Now prepare your DetailViewModel:
 
* In `onCreate()` function, **declare** the `DetailViewModel` ViewModel with `ViewModelProviders`:

```kotlin
val detailViewModel = ViewModelProviders.of(this).get(DetailViewModel::class.java)
```

* Then **get dependencies** for `DetailViewModel` with Koin:

```kotlin
// Apply dependencies "manually"
detailViewModel.apply {
       // import org.koin.android.ext.android.get to use the get() function, to retrieve dependencies from an Activity
       dailyForecastRepository = get()
       schedulerProvider = get()
    }
```    

* And now let's **observe** our `detailViewModel` for **incoming states**. We use the Kotlin `When` pattern matching to bind `Failed` and `Detail`:

```kotlin
detailViewModel.states.observe(this, Observer { state ->
	when (state) {
        is Failed -> showError(state.error)
	    is DetailViewModel.DetailLoaded -> showDetail(state.weather)
	}
})
``` 

* Finally, **call the `getDetail()` function** from `detailViewModel`, with `detailId` property

**_Warning_ ⚠️:** *not all states are necessarily bound, it depends on our usage. The view decide to bind what it needs from the given ViewModel _contract_ (the inner State or Event of ViewModel)*

<br>

### Test & Run it 👍

Check that the app is OK on your device (you can select a weather detail). 

For unit test: 

* Comment `DetailPresenterMockTest` test 
* Uncomment the `DetailViewModelMockTest` OR [write your own DetailViewModelMockTest test](./PartTests#11---detailviewmodelmocktest)
* You can safely delete `DetailPresenter` class.

<br/>

### Next step: [1.2 - ViewModel & Events with the Splash View](./Part1.2)
