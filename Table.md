###Атрибуты для отображения:
В таблице по умолчанию отображаются все атрибуты кроме `hasMany`. Порядок объявления атрибутов соблюдается.
Для настройки отображения в контролере можно определить `tableAttributes` property.
По умолчанию они определенны:
```
  tableAttributes:(function(){
    return this.get('modelAttributes');
  }).property('modelAttributes.@each')
```
`modelAttributes` - Все аттрибуты(`DS.attr`) модели кроме `hasMany`;