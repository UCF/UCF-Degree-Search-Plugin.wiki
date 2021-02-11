To include the degree search typeahead on a page, simply add the shortcode at the place in the content area you want it to appear. However, there are some additional attributes that can be overridden to customize the shortcode.

## Attributes
| Name | Description | Type | Default |
| ---- | ----------- | ---- | ------- |
placeholder | Sets the input's placeholder attribute, allowing you to provide an example search for users. | Text | empty
query_params | The query parameters to pass to the typeahead rest API point. Use the `%q` variable to pass the user's input. | Text | `?search=%q`
result_count | The number of results to display in the typeahead. | Number | 5
form_action | The URL to submit a GET request to when the user presses return while making a search, | URL | empty
form_query_#_name | Allows for the addition of arbitrary query parameters to be added to the submission of the `form_action`. For example, `form_query_1_name="colleges"` will add a hidden input within the form with the name of "colleges." | Text | empty
form_query_#_value | Allos for the addition of arbitrary query parameter values to be added to the submission of the `form_action`. For example, if `form_query_1_name="colleges"` and `form_query_1_value="arts-humanities"` a hidden input will be added with the name of "colleges" and the value of "arts-humanities." This has to effect of adding `?colleges=art-humanities` to the end of the request. | Text | empty

***

## Custom initialization
If you need to customize how degree search typeaheads initialize, e.g. with custom query or datum tokenizers, you can [disable automatic initialization of degree search typeaheads](Settings#general-settings), and enqueue a custom initialization script by doing the following in your theme's functions.php:

```php
function mytheme_register_scripts() {
	wp_register_script(
		'my-degree-typeahead-init-js', // rename script handle for your theme's script
		get_stylesheet_directory_uri() . '/path/to/degree-typeahead-init.js', // update path for your theme
		array( 'jquery', 'ucf-degree-search-js' )
	);
	// ... (Other theme CSS/JS registrations can go here)
}

add_action( 'wp_enqueue_scripts', 'mytheme_register_scripts' );


function mytheme_enqueue_degree_search_typeahead() {
	wp_enqueue_script( 'my-degree-typeahead-init-js' );
}

add_action( 'ucf_degree_search_enqueue_scripts_after', 'mytheme_enqueue_degree_search_typeahead' );
```

Your typeahead initialization script should initialize `UCFDegreeSearch()` for every typeahead on the page.
```js
(function ($) {
  var degreeSearch = new UCFDegreeSearch({
    // ...
  });
}(jQuery));
```

See [ucf-degree-search.js](https://github.com/UCF/UCF-Degree-Search-Plugin/blob/master/src/js/ucf-degree-search.js) to get an idea of what properties are available for `UCFDegreeSearch` and can be customized.  `UCFDegreeSearch` uses the corejs-typeahead library; [see their documentation](https://github.com/corejavascript/typeahead.js/#documentation) and [examples](https://typeahead.js.org/examples/) for a better understanding of how the actual typeahead logic works.