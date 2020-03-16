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

`$html->row([]);`

##### Return:

`<html></html>`

***

### Meta

`$html->meta($url, $time = 0);`

##### Example:

`$html->meta($url, 5);`

##### Return:

`<html></html>`

***

### Icon (FontAwesome default prefix)

`$html->icon($name, $prefix = 'fas fa-');`

##### Example:

`$html->icon($name);`

##### Return:

`<html></html>`

***

### Input

`$html->input($attr = [], $label = '');`

##### Example:

`$html->input([], '');`

##### Return:

`<html></html>`

***

### Button

`$html->button($title, $attr = []);`

##### Example:

`$html->button($title, []);`

##### Return:

`<html></html>`

***

### Textarea

`$html->textarea($html, $attr = []);`

##### Example:

`$html->textarea($html, []);`

##### Return:

`<html></html>`

***

### Paragraph

`$html->p($html, $attr = []);`

##### Example:

`$html->p($html, []);`

##### Return:

`<html></html>`


***

### Div

`$html->div($html, $attr = []);`

##### Example:

`$html->div($html, []);`

##### Return:

`<html></html>`

***

### Image

`$html->img($attr = []);`

##### Example:

`$html->img([]);`

##### Return:

`<html></html>`

***

### Script

`$html->script($script, $attr = []);`

##### Example:

`$html->script($script, []);`

##### Return:

`<html></html>`

***

### Br

`$html->br($no = 0);`

##### Example:

`$html->br(2);`

##### Return:

`<html></html>`

***

### Hr

`$html->hr($no = 0);`

##### Example:

`$html->hr(2);`

##### Return:

`<html></html>`

***

### Heading

`$html->h($number, $html, $attr = []);`

##### Example:

`$html->h($number, $html, []);`

##### Return:

`<html></html>`

***

### Bold

`$html->b($html, $attr = []);`

##### Example:

`$html->b($html, []);`

##### Return:

`<html></html>`

***

### Label

`$html->label($html, $attr = []);`

##### Example:

`$html->label($html, []);`

##### Return:

`<html></html>`

***

### Table

`$html->table($table);`

##### Example:

`$html->table($table);`

##### Return:

`<html></html>`

***

### Alert

`$html->alert($title, $text, $type);`

##### Example:

`$html->alert($title, $text, $type);`

##### Return:

`<html></html>`

***

### Pre

`$html->pre($array);`

##### Example:

`$html->pre($array);`

##### Return:

`<html></html>`

***

### Html

`$html->html($html, $echo = TRUE);`

##### Example:

`$html->html($html);`

##### Return:

`<html></html>`

***

### Template

`$html->template($url_json, $attr = []);`

##### Example:

`$html->template($url_json, $attr = []);`

##### Return:

`<html></html>`

