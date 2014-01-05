### Для использования формы с гео картой нужно сделать следующее:
1. Добавить ссылки на нужные скрипты  в html:
  - `<script src="https://maps.googleapis.com/maps/api/js?v=3.exp&amp;sensor=false&amp;key={ApiKey}&libraries=places"></script>`
  - `<script src="http://api-maps.yandex.ru/2.0/?load=package.standard&lang=ru-Ru"></script>` 
 2. обьявить в модели поля которые будут использоваться для координат:
   * google maps:
     - `asGoogleMap: ['lan', 'lng', 'zoom']` - перое поле это - latitude, второе - longitude, третье - zoom 
    * yandex maps:
      - `asYandexMap: ['lan', 'lng', 'zoom']` - перое поле это - latitude, второе - longitude, третье - zoom

### Для вывода в темплейте используйте хелпер:
 - `= input-map`