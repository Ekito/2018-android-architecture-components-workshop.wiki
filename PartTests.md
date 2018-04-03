### Steps

* [2.1 - Create the weather entity](./Part2.1)
* [2.2 - Write the Weather DAO and set up the Room database](./Part2.2)
* [2.3 - Update the weather repository and run](./Part2.3)


* [2.1 - Create the weather entity](./Part2.1)
* [2.2 - Write the Weather DAO and set up the Room database](./Part2.2)
* [2.3 - Update the weather repository and run](./Part2.3)


<br>

### 1.1 - DetailViewModelMockTest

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
* Uncomment the `InstantTaskExecutorRule` rule to allow LiveData execution in test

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

<br>

### 1.2 - SplashViewModelMockTest

Update the corresponding tests in `SplashViewModelMockTest.kt`:

* Rename `SplashPresenterMockTest` class to `SplashViewModelMockTest`
* Uncomment `InstantTaskExecutorRule`
* Rename `presenter` property to `viewModel`
* Change type of `view` property to `Observer<Event>`
* Update `before()` function to observe your viewModel
* Update the tests using `ArgumentCaptor` to check the returned events 

<br>




