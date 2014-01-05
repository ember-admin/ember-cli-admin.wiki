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

`belongsTo` модели которые обявлены как `fileuploads` отображаются через тег `<img>` где используется уменьшенное изображение `thumb_url`и при клике показывается большое изображение как `url` аттрибут `belongsTo` модели.

Это поведение можно переопределить переоткрыв `Admin.Base.Views.Table.TdView`
```
Admin.Base.Views.Table.TdView = Ember.View.extend({
  attributeBindings: ["style"],
  relations: "name title".w(), //отображаемые `belongsTo`
  fileuploads: "thumb_url".w(), //аттрибут для отображения `img` атрибутов `fileuploads` 
  templateName: "base/_td_template",
  .......
})
```