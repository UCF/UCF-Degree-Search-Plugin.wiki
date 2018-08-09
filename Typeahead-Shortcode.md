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
