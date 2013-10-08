## Для использования формы с гео картой нужно сделать следующее:
1. Добавить ссылки на нужные скрипты:
  - ` = javascript_include_tag "https://maps.googleapis.com/maps/api/js?v=3.exp&sensor=false&key={API_KEY}&libraries=places"`
  - `= javascript_include_tag "http://api-maps.yandex.ru/2.0/?load=package.standard&lang=ru-Ru"` 
 2. обьявить в модели поля которые будут использоваться для координат:
  * google maps:
    - `asGoogleMap: ['lan', 'lng', 'zoom']` - перое поле это - latitude, второе - longitude, третье - zoom 
  * yandex maps:
    - `asYandexMap: ['lan', 'lng', 'zoom']` - перое поле это - latitude, второе - longitude, третье - zoom

## Для вывода в темплейте используйте хелпер:
 - `= input-map`