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
* `weather` - activity & fragments - Weather of the day + next days (click on a weather to open it in detail view)
* `detail` - activity - Weather detail

### Tests

The `fr.ekito.myweatherapp.mock.view` in `test` folder, contains Presenter/ViewModel mock tests

## Part 1: MVP to MVVM with Arch Components

Migrate app from MVP to MVVM with Android Architecture Components

## Steps

### 0. Hot spots & prepare...

### 1. Weather Detail View

### 2. Splash View

### 3. Weather View


## Part 2: Add database persistence with ROOM


## Steps

### 1. Entities

### 2. DAO

### 3. Pluging it!