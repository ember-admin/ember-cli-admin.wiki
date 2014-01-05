###Редактирование:
Для редактирования ресурса по умолчанию используется темплейт `ember-admin/edit`. 
Вы можите определять свои темплейты используя следующее наименование: `users/edit`
При этом `outlet 'form'` не будет рендерится, это нужно делать самостоятельно или использовать `partial`.
 
###Отображение:
Для `show` соблюдается такое же наименование, `users/show`

###Создание:
Для `new` -> `users/new`

###Form:
По умолчанию в форме присутствуют все атрибуты модели кроме `hasMany`. 
Изменить это можно перепроделив в контролере `formAttributes`, учтите что атрибуты должны быть определены массивом хешей с ключом `name`
Подробнее: https://github.com/ember-admin/ember-admin.js/blob/master/src/application/mixins/controllers/attributes_mixin.coffee#L3-L7

Так же нужно определить `fileuploads` атрибуты: http://github.com/ember-admin/ember-admin.js/blob/master/src/application/mixins/controllers/attributes_mixin.coffee#L13-L17

В остальном используется для форм решение https://github.com/dockyard/ember-easyForm 

По умолчанию используется такой конфиг:
```

Ember.EasyForm.Config.registerWrapper('twitter-bootstrap', {
  formClass: 'form-horizontal',
  fieldErrorClass: 'has-error',
  errorClass: 'help-inline',
  hintClass: 'help-block',
  labelClass: 'control-label',
  inputClass: 'form-group',
  wrapControls: true,
  controlsWrapperClass: 'controls'
});

```