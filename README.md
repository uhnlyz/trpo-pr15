# Практическая работа № 15 - Погодный менеджер

## Что сделано
Приложение на Vue для просмотра погоды. Можно выбрать один из шести городов, посмотреть температуру, ветер и прогноз на три дня. Данные запрашиваются через Open-Meteo, ключ API не нужен. Есть режим Offline-demo с mock_forecast.json.

## Как запустить
Node.js 20.19+ или 22.12+.
```bash
npm install
npm run dev
```
Открыть http://localhost:5173.

## Файлы
- CitySelector.vue - выбор города.
- CurrentWeather.vue и ForecastList.vue - текущая погода и прогноз.
- useWeather.js - загрузка, ошибка и данные.
- weather.js - URL запроса, fetch и обработка ответа.
- dataset/ - города, поля API, коды погоды и пример ответа.

Города читаются из cities.csv. Поля current и daily берутся из api_fields.json, подписи к кодам погоды из weather_codes.json. Ветер в м/с.

## Как проверить
```bash
npm test
npm run build
npm run preview
```
Выбрать город, дождаться прогноза, проверить ошибку при отключённой сети и режим Offline-demo. Тесты, сборка и сценарии Chromium с тестовым ответом API прошли на коммите 4e6a185. Живой запрос к Open-Meteo нужно проверить отдельно. Данные Offline-demo не являются актуальной погодой.
