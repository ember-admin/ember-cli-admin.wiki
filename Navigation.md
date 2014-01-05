Для создания верхнего меню админки используется Admin.Navigation класс.
Создадим для примера меню из таких групп:
  Dashboard;  System -> Users, Products
```
Admin.Navigation.map(function(){
  this.navigate('Dashboard', {route: ''});
  this.navigate('System', function(){
    this.navigate('Users');
    this.navigate('Products');
  });
});
```

`navigate(title, options, function)`:

`title` - Отображаемое наименование меню;

`options`:  
+ `route` - какой Ember Route использовать для меню, для root задается ''. По умолчанию это `title.underscore()`,
+ `divider` - визуальный разделить, принимает значение `true|false`, по умолчанию `false`;

Больше о визуальном разделителе : http://getbootstrap.com/components/#dropdowns