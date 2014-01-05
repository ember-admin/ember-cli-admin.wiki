###Загрузка картинок
Для всех картинок создана сущность `Admin.Asset`.
```

Admin.Asset = DS.Model.extend({
  original_filename: DS.attr('string'),
  content_type: DS.attr('string', {
    defaultValue: ""
  }),
  guid: DS.attr('string', {
    defaultValue: ""
  }),
  assetable_id: DS.attr('string'),
  assetable_type: DS.attr('string'),
  thumb_url: DS.attr('string'),
  url: DS.attr('string'),
  type: DS.attr('string', {
    defaultValue: "Asset"
  }),
  is_main: DS.attr('boolean', {
    defaultValue: false
  })
});
```
`thumb_url` - используется для отображения уменьшенного изображения.
`url`  - для отображения большой картинки.

Для каждой модели изображения нужно использовать свой адаптер на базе `Admin.FileuploadAdapterMixin`:
```
Admin.FileuploadAdapterMixin = Ember.Mixin.create({
  createRecord: function(store, type, record) {
    var adapter, url;
    url = this.buildURL(type.typeKey);
    adapter = this;
    return new Ember.RSVP.Promise(function(resolve, reject) {
      var data, request, str,
        _this = this;
      data = {};
      data[type.typeKey] = store.serializerFor(type.typeKey).serialize(record, {
        includeId: true
      });
      if (record["_excludeParams"]) {
        str = $.param(record._excludeParams(data[type.typeKey]));
      } else {
        str = $.param(data[type.typeKey]);
      }
      url = "%@?%@".fmt(url, str);
      data.context = adapter;
      request = new XMLHttpRequest();
      request.open('POST', url, true);
      request.setRequestHeader('Content-Type', record.get('content_type'));
      request.onreadystatechange = function() {
        if (request.readyState === 4 && (request.status === 201 || request.status === 200)) {
          data = JSON.parse(request.response);
          return Ember.run(null, resolve, data);
        }
      };
      return request.send(record.get('file'));
    });
  }
});
```

При создании на сервер идет `raw post data` и параметры которые берутся из атрибутов модели, их можно изменить добавив в модель:
```
_excludeParams: function(hash){
  ["url", "thumb_url"].forEach(function(param) {
    return delete hash[param];
  });
  return hash;
}
```

Для обявление в модели параметров которые нужно использовать как `fileuploads`:
```
  App.User = DS.Model.extend({
    .....
    avatar: DS.belongsTo('avatar'),
    fileuploads: ['avatar']
    .....
  })
```

Для использование в форме, нужно использовать helper `bound-fileupload`

Логика создание конкретого `asset` обявлена в `Admin.Mixins.Controllers.FileUploadMixin`
можно изменить логику заменив метод `createAsset` в контролере.
Подробнее: https://github.com/ember-admin/ember-admin.js/blob/master/src/application/mixins/controllers/fileupload_mixin.coffee