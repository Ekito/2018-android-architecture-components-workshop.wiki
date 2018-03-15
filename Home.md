# Android Architecture & Architecture Components 

## Weather App

This repository contains the following projects:

* `weatherapp` - WeatherApp in MVP style architecture

### Package structure

For each projects, we have the following package:

* `di` - Koin dependency injection definitions
* `model`-  The weather model
* `repository` - weather data repository components (retrofit/okhttp and local)
* `util` - util classes & extensions
* `view` - the views of the app

### Views

The application is devided in 3 view:

* `splash` - activity - search default location)
* `result` - activity & fragments - Weather of teh day + next days (click on a weather to open it in detail view)
* `detail` - activity - Weather detail

### Tests

The `fr.ekito.myweatherapp.mock.view` in `test` folder, contains Presenter/ViewModel mock tests

## Part 1: MVP to MVVM with Arch Components

Migrate app from MVP to MVVM with Android Architecture Components

## Steps

### 1. Preparing

#### UIModel

Write UIModel.kt file in `view` package
Add content:

```kotlin
open class UIModel()
data class ErrorUIModel(val error : Throwable) : UIModel()
```

#### Converting a Presenter class to a ViewModel class

* rename file from Presenter to ViewModel
* remove contract & overrides
* remove view variable
* use `RxViewModel()` instead `RxPresenter()`

#### Using your ViewModel in your Android View

* remove old presenter property and replace with viewModel property : 

```kotlin
val viewModel : <YOUR_VIEWMODEL>  by viewModel()
```

* in given Activity/Fragment `onCreate/onViewCreated`: setup LiveData observer:

```kotlin
viewModel.<LiveData>.observe(this, Observer{ 
	// Handle your UIModel here
})
```

### 2. Detail View

**TL;DR**

--

* Convert to `DetailViewModel`
* Expose `val uiData = MutableLiveData<UIModel>()`
* Write UI states with model:

```kotlin
data class WeatherDetailUIModel(val weather : DailyForecastModel) : UIModel()
```

* Update ViewModel to use UIModels
* Update `DetailActivity.kt`
* Update `DetailPresenterMockTest.kt `

--

**Migrating Weather Detail View**

in DetailPresenter.kt

* convert to DetailViewModel
* expose a stream of UIModel : `val uiData = MutableLiveData<UIModel>()`
* Write the WeatherDetailUIModel : `data class WeatherDetailUIModel(val weather : DailyForecastModel) : UIModel()`
* update your ViewModel to write UI states (`uiData.value = WeatherDetailUIModel ...`)

replace your Koin declaration replace `factory` with `viewModel` & fix declaration

in DetailActivity.kt

* remove presenter property with viewModel property : `val viewModel : DetailViewModel  by viewModel()`
* in onCreate observer
* handle WeatherDetailUIModel & ErrorUIModel states

in DetailPresenterMockTest.kt

* uncomment InstantTaskExecutorRule rule
* update tests

### 3. Result List View

**TL;DR**

--

* Convert to `ResultListViewModel `
* Expose `val uiData = MutableLiveData<UIModel>()`
* Write UI states with model:

```kotlin
data class WeatherListUIModel(val items: List<ResultItem>) : UIModel()
```

* Update ViewModel to use UIModels
* Update ResultListFragment.kt
* Update ResultListPresenterMockTest.kt

--

**Migrating Weather List View**

in ResultListPresenter

* convert to ResultListViewModel
* expose a stream of UIModel : `val uiData = MutableLiveData<UIModel>()`
* Write the WeatherListUIModel : `data class WeatherListUIModel(val items: List<ResultItem>) : UIModel()`
* update your ViewModel to write UI states (`uiData.value = WeatherListUIModel ...`)

replace your Koin declaration replace `factory` with `viewModel` & fix declaration

in ResultListFragment

* replace presenter property with viewModel property : `val viewModel : ResultListViewModel  by viewModel()`
* in onViewCreated, setup observer
* handle WeatherListUIModel & ErrorUIModel states

in ResultListPresenterMockTest

* uncomment InstantTaskExecutorRule rule
* update tests


### 4. Splash View

**TL;DR**

--

* Convert to `SplashViewModel `
* Expose `val uiData = MutableLiveData<UIModel>()`
* Write UI states with model:

```kotlin
data class SplashUIModel(val isLoading : Boolean) : UIModel()
```

* Update ViewModel to use UIModels
* Update SplashActivity.kt
* Update SplashPresenterMockTest.kt

--

**Migrating Splash View**

in SplashPresenter

* convert to SplashViewModel
* expose a stream of UIModel : `val uiData = MutableLiveData<UIModel>()`
* Write the WeatherDetailUIModel : `data class SplashUIModel(val isLoading : Boolean) : UIModel()`
* update your ViewModel to write UI states (`uiData.value = SplashUIModel ...`)

replace your Koin declaration replace `factory` with `viewModel` & fix declaration

in SplashActivity.kt

* replace presenter property with  viewModel property : `val viewModel : SplashViewModel  by viewModel()`
* in onCreate, setup observer
* handle SplashUIModel & ErrorUIModel states

in SplashPresenterMockTest.kt

* uncomment InstantTaskExecutorRule rule
* update tests


### 5. Result Header View

**TL;DR**

--

* Convert to `ResultHeaderViewModel `
* Expose `val uiData = MutableLiveData<UIModel>()`
* Expose `val events = MutableLiveData<UIevent>()`
* Write UIEvents, in `UIEvent.kt`:

```kotlin
open class UIEvent()
data class SearchLocationSucceed(val location : String) : UIEvent()
data class SearchLocationFailed(val location : String, val error : Throwable) : UIEvent()
```

* Write UI states with model:

```kotlin
data class SplashUIModel(val isLoading : Boolean) : UIModel()
```

* Update ViewModel to use UIModels (`WeatherDetailUIModel` et `ErrorUIModel`)
* Update ResultHeaderFragment.kt
* Update ResultHeaderPresenterMockTest.kt

--

**Migrating Header Weather View**

Write UIevent.kt file in `view` package
Add content:

```kotlin
sealed class UIEvent()
```

in ResultHeaderPresenter

* convert to ResultHeaderViewModel
* expose a stream of UIModel : `val uiData = MutableLiveData<UIModel>()`
* expose a stream of UIEvent : `val events = MutableLiveData<UIevent>()`
* reuse update WeatherDetailUIModel  ViewModel to write UI states (`uiData.value = WeatherDetailUIModel ...`)

Write events:

```kotlin
data class SearchLocationSucceed(val location : String) : UIEvent()
data class SearchLocationFailed(val location : String, val error : Throwable) : UIEvent()
```

* update your code to use events `events.value = SearchLocationSucceed `

replace your Koin declaration replace `factory` with `viewModel` & fix declaration

in ResultHeaderFragment

* replace presenter property with viewModel property : `val viewModel : ResultHeaderViewModel  by viewModel()`
* in onViewCreated: setup observer
* handle WeatherDetailUIModel & ErrorUIModel states
* handel SearchLocationSucceed & SearchLocationFailed events

in ResultHeaderPresenterMockTest

* uncomment InstantTaskExecutorRule rule
* update tests


## Part 2: Add database persistence with ROOM


## Steps

### 1. Entities

### 2. DAO

### 3. Pluging it!