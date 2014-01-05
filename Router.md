Для создания CRUD ресурса с педжинацией используется класс `Admin.MetaRoute`.

Пример: нужно создать страницу с отображением и редактированием(созданием) пользователей.

```
App.Router = Ember.Router.extend();
Admin.MetaRoute.map(App.Router, function(){
  this.resources('users');
}); 
```

Мы получаем роуты для: `users`, `users/:id/edit`, `users/new`, `users/:id/show`, `users/page/:page`.

`Admin.MetaRoute` в следующих версиях будет считаться устаревшим.