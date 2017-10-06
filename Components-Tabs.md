See the main constructions https://getbootstrap.com/docs/4.0/components/navs/#javascript-behavior
# Syntax
```php
$this->bs4->tabs(array $tabs, array $options);
```
Example construction out
```html
<div class="navtabs">
  <ul class="nav nav-tabs">
  <!-- Tab items -->
  </ul>
  <div class="tab-content">
  <!-- Panes items -->
  <div>
</div>
```

`$options` - is a array of standart options for `Html::tag()`. This options apply for main `div` container.
## Tabs
Simple use
```php
$this->bs4->tabs([
  'Tab1' => 'Content 1',
  'Tab2' => 'Content 2',
  'Tab3' => 'Content 3'
]);
```
# Dropdown tab
```php
$this->bs4->tabs([
  'Tab1' => 'Content 1',
  'Dropdown tab' => [
     'dropdown' => [
        'Tab2' => 'Content2',
        'Tab3' => 'Content3',
        '-', // menu divider 
        'Header label' => '#', //Header text between dropdown elements
        'Header' => [  // Header with options
          'header' => true
        ],
        'Tab4' => [
          'content' => 'Content4',
          /* any HTML attr and options for pane, a, li */
        ]
     ]
  ]
]);
```

# Tab options
```php
$this->bs4->tabs([
  'Tab1' => [
    'content' => 'Content 1',
    'attr1' => 'value1',
    //any attributes for pane
    'a' => [
      //attributes for tab <a> component
    ],
    'li' => [
      //attributes for <li> component
    ]
  ],
 'Tab2 dropdown' => [
   'dropdown' => [
      'Tab2' => [
        'content' => 'Content string',
        //any attributes
      ]
   ]
 ]
]);
```