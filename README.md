# Практическая работа № 15 — Vue погодный менеджер

## Результат
Выбор из шести городов, текущая температура, ветер и прогноз на три дня. Open-Meteo не требует API-ключа. Offline-demo использует исходный mock_forecast.json и явно помечен как демонстрация.

## Запуск
Node.js 20.19+ / 22.12+. `npm install`, `npm run dev` (http://localhost:5173), `npm test`, `npm run build`, `npm run preview`.

## Архитектура
CitySelector → App (выбранный город) → useWeather (data/loading/error) → weather.js (URL, fetch, нормализация) → CurrentWeather / ForecastList. Города читаются из CSV, коды и поля — из JSON. Например:
```text
https://api.open-meteo.com/v1/forecast?latitude=55.7558&longitude=37.6176&timezone=Europe%2FMoscow&current=temperature_2m%2Cweather_code%2Cwind_speed_10m&daily=weather_code%2Ctemperature_2m_max%2Ctemperature_2m_min&wind_speed_unit=ms&forecast_days=3
```
Ответ: current содержит температуру, код и ветер; daily содержит массивы дат, максимума, минимума и кода. Проверяется структура. Повторный запуск блокируется во время запроса.

## Проверка
Без города — empty. Выберите город — loading и success; выключите сеть — error, затем включите offline-demo. Неверный JSON проверяется unit-тестом. Проверить Console/Network и build после установки зависимостей. Данные mock не являются текущей погодой.
