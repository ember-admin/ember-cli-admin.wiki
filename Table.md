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

###Actions:
По умолчанию отображаются `edit`, `show`, `delete` actions.
Можно добавить свои определив в контролере:
```
App.UsersController = Admin.ApplicationController.extend({
  additionalActions: [
    {
      title: "clone", //То что будет показываться при наведении
      "class": "btn btn-small btn-warning", // css класс
      action: "clone", //название action контролера
      iconClass: "glyphicon glyphicon-plus", //css иконка
      confirm: "Are you sure clone this without relations???" //окно подтверджения, если удалить, подтверджения не будет.
    }
  ],
  actions: {
    clone: function(model) {//реализация этого action
     //Для примера клонирование:
     var json = model.serialize();
     json.email = "clone_%@".fmt(json.email);
     var newModel = this.store.createRecord('user', json);
     vat _this = this;
     newModel.save().then(function() {
       _this.get('model.items').insertAt(0, newModel);
       // _this.get('model.items') все модели в таблице
    });
   }
  }
});
```
Или изменить существующие:
```
  collectionActions: [{title: "Edit", class: "btn btn-small btn-primary", action: "edit", iconClass: "glyphicon glyphicon-pencil"},
                      {title: "Show", class: "btn btn-small btn-success", action: "show",
                      iconClass: "glyphicon glyphicon-info-sign"},
                      {title: "Delete", confirm: "are you shure to delete this?", class: "btn btn-small btn-danger",
                      action: "destroy", iconClass: "glyphicon glyphicon-trash"}]
```
Больше: https://github.com/ember-admin/ember-admin.js/blob/master/src/application/mixins/controllers/base_actions_mixin.coffee
###Batch Actions:
Для групповых actions используется проперти `batchActions`.
По умолчанию:
```
  batchActions: [{title: "delete", confirm: "Are you sure to delete this?", action: "destroy"}]
```
Больше: https://github.com/ember-admin/ember-admin.js/blob/master/src/application/mixins/controllers/batch_actions_mixin.coffee