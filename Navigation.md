Для создании верхнего меню админки используется Admin.Navigation класс.
Создадим для примера просто меню из таких групп:
  Dashboard  System
               - Users
               - Products

```
Admin.NAvigation.map(function(){
  this.navigate('Dashboard', {route: ''});
  this.navigate('System', function(){
    this.navigate('Users');
    this.navigate('Products');
  });
});
```

