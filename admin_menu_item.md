# Description

Add menu item to menu.

# Exemple

```php
Hook::addAction('admin_menu_item', function($menuItem, $position) {
    if(isset($menuItem['name']) && $menuItem['name'] == 'pages-index' && $position == 'after') {
        return view('omega::admin.partials.menu-item', [
            'icon' => 'fa fa-blog',
            'label' => 'Blog',
            'route' => route('omega-plugin-blog.index')
        ]);
    }
});
```