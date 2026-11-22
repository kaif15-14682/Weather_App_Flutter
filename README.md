# Weather App (Flutter)

Current weather and a short forecast for any city, from the OpenWeatherMap API through the `weather` package. It opens on Dhaka.

## Features

- Search for any city by name
- Current temperature, conditions and icon
- Max and min temperature, wind and humidity, with a button to share them
- A scrolling strip of upcoming forecast steps

## Built with

Flutter and Dart, with weather, intl, font_awesome_flutter and share.

## Run it

```bash
flutter pub get
flutter run --dart-define=OPENWEATHER_API_KEY=your_key
```

The app needs a free OpenWeatherMap API key. Pass it in at run time, as above, so it never gets committed.
