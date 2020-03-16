### Initialize
$html = new blakepro\Template\Html();

***

### Tags

 `$html->tag($name, $html, $attr = [], $close_tag = TRUE);`

##### Example:

`$html->tag($name, $html, []);`

##### Return:

`<html></html>`

***

### Row

 `$html->row($array);`

##### Example:

`$html->row($array);`

##### Return:

`<html></html>`

***

### Meta

 `$html->meta($url, $time = 0);`

##### Example:

`$html->meta($url, $time = 0);`

##### Return:

`<html></html>`

***

### Icon

 `$html->icon($name, $prefix = 'fas fa-';`

##### Example:

`$html->icon($name, $prefix = 'fas fa-';`

##### Return:

`<html></html>`

***

### Input

`$html->input($attr = [], $label = '');`

##### Example:

`$html->input($attr = [], $label = '');`

##### Return:

`<html></html>`





---------------------------


* $html->meta($url, $time = 0)

* $html->icon($name, $prefix = 'fas fa-')

* $html->input($attr = [], $label = '')

* $html->button($title, $attr = [])

* $html->textarea($html, $attr = [])

* $html->p($html, $attr = [])

* $html->div($html, $attr = [])

* $html->img($attr = [])

* $html->script($script, $attr = [])

* $html->br($no = '')

* $html->hr($no = '')

* $html->h($number, $html, $attr = [])

* $html->b($html, $attr = [])

* $html->label($html, $attr = [])

* $html->table($table)

* $html->alert($title, $text, $type)

* $html->pre($array)

* $html->print_pre($array)

* $html->html($html, $echo = TRUE)

* $html->template($url_json, $attr = [])