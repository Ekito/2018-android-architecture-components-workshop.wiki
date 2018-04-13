# Android Architecture & Architecture Components 

## The Weather App

![](./img/weather_app.png)

<br>

### Package structure

This project contains the following packages:

* `model`-  the weather model
* `view` - the views of the app
* `repository` - weather data repository components
* `data` - contains the datasource of the app (remote web services, database ...)
* `util` - util classes & extensions
* `di` - Koin dependency injection definitions

### Views

The app is composed of 3 views:

* `splash` - the first screen of the app, that loads the last weather or the default weather
* `weather` - main screen of the app, displaying the weather of the day and next days for the given location
* `detail` - display one weather data day, chosen from weather view

### Tests

Yes, we have some tests :)

* Unit tests in `test` folder, contains Presenter/ViewModel mock tests
* Android instrumented in `androidTest` folder, will be used for Room part

### Offline data

the weather app can work online or offline (see `MainApplication`). By default, the app is configured as offline. But you can type the following cities in offline mode:

- Paris
- Toulouse
- London
- Madrid
- Berlin

<br>

## The Workshop

### Workshop exercises

Follow carefully each exercise and read each step. **_TODO sections_** will contain what you will have to do in each part. 

### Prepare your environment

The project contains all the Gradle dependencies needed for all exercises.

Checkout the `master` branch and synchronize your project to download all needed dependencies.

### Git steps & tags

The project contains the following Git tags:

* START_PART1 (also master branch) - Start for part 1
* START_PART2 - End of part 1 and Start for part 2
* END - End of part 2
* For each step, one tag: STEP_1.0 ... STEP_2.3

Make a new branch from `master` for your work. Each exercise has its own Git commit solution.

<br>

![](./img/next.png)

<br>

## Part 1: From MVP to MVVM with Architecture Components

Migrate our MVP architectured app to MVVM with Android Architecture Components

### Steps

* [1.0 - Preparing](./Part1.0)
* [1.1 - First ViewModel & LiveData with Weather Detail View](./Part1.1)
* [1.2 - ViewModel & Events with the Splash View](./Part1.2)
* [1.3 - Shared ViewModel between Activity/Fragments, with the Weather View](./Part1.3)


## Part 2: Add database persistence with Room

Make the weather app fully persistent using the Android Architecture Room API

### Steps

* [2.1 - Create the weather entity](./Part2.1)
* [2.2 - Write the Weather DAO and set up the Room database](./Part2.2)
* [2.3 - Update the weather repository and run](./Part2.3)

