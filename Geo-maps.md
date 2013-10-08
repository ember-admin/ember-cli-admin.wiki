## Для использования формы с гео картой нужно сделать следующее:
 - обьявить в модели поля которые будут использоваться для координат:
  ### google maps:
    - `asGoogleMap: ['lan', 'lng', 'zoom']` - перое поле это - latitude, второе - longitude, третье - zoom 
  ### yandex maps:
    - `asYandexMap: ['lan', 'lng', 'zoom']` - перое поле это - latitude, второе - longitude, третье - zoom

## Для вывода в темплейте используйте хелпер:
 - `= input-map`
