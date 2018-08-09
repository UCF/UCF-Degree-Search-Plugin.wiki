The angular degree search uses a number of shortcodes to layout the various elements onto the page. There are **3** required shortcodes and **4** optional shortcodes.

## Required Shortcodes

### `[ds-angular]`
The `[ds-angular]` shortcode is the primary shortcode used to display the angular degree search. **All other shortcodes _must_ be wrapped in this primary shortcode**. The majority of the configuration options available are also set via attributes on this shortcode.

#### Attributes

| Attribute Name | Description | Default Value | Example |
| -------------- | ----------- | ------------- | ------- |
enabled_routes | A comma separated list of enabled routes. Currently available values are `college`, `program` and `search`. | 'college,program,search' | `[ds-angular enabled_routes="college"]` would only enable the college route.
program_type | Adds a default Program Type filter. Possible values depend on the slugs of the Program Type terms on your site. | empty | `[ds-angular program_type="undergraduate"]` would filter results to undergraduate programs by default.
college | Adds a default College filter. Possible values depend on the slugs of the College terms on your site. | empty | `[ds-angular college="arts-humanities"]` would filter results to programs at the College of Arts and Humanities.
update_h1 | If true, angular will automatically update the page's h1 based on the pattern set in the plugin settings. | false | `[ds-angular update_h1=true]` would allow angular to update the page's h1.
update_title | If true, angular will automatically update the page title based on the pattern set in the plugin settings. | false | `[ds-angular update_title=true]` would allow angular to update the page's title
limit | Limits the number of results that can be shown on a single page of results | 100 | `[ds-angular limit=15]` would limit results to 15 per page.

### `[ds-angular-search]`

The `[ds-angular-search]` shortcode provides the search input used to query degrees. **This shortcode must be inside of the `[ds-angular]` shortcode.

#### Attributes
| Attribute Name | Description | Default Value | Example |
| -------------- | ----------- | ------------- | ------- |
placeholder | Allows for a placeholder to be added to the input. | empty | `[ds-angular-search placeholder="History B.A."] would add the placeholder text "History B.A." to the input.

### `[ds-angular-results]`

The `[ds-angular-results]` shortcode specifies where the search results should be placed on the page. **This shortcode mustbe inside of the `[ds-angular]` shortcode.

#### Attributes
| Attribute Name | Description | Default Value | Example |
| -------------- | ----------- | ------------- | ------- |
class | Allows for the addition of css classes to the search result element (`<div>`) | `my-4` | `[ds-angular-results class="my-css-class"]` would output `<div class="my-css-class">... search results ... </div>`.

### Simple Examples
To put a simple degree search app onto the page with minimal markup you could use the following:

```
[ds-angular][ds-angular-search][ds-angular-results][/ds-angular]
```

## Optional Shortcodes
The following shortcodes are optional. The degree search application will function without any of them added. However, some functionality, like pagination and the search results count, are pretty crucial to the normal use of the application and are recommended.

### `[ds-angular-program-types]`

The `[ds-angular-program-types]` shortcode adds a list of Program Type filters that when clicked on, filter the results to only those of the selected Program Type. The results are output as an unordered list by default, so it is a good idea to override the template and/or wrap the filters in some sort of container div.

#### Attributes
| Attribute Name | Description | Default Value | Example |
| -------------- | ----------- | ------------- | ------- |
class | Allows for the addition of css classes to the wrapper div of the Program Type filters. | empty | `[ds-angular-program-types class="my-css-class"]` would output `<div class="my-css-class">... program types ... </div>`.

### `[ds-angular-colleges]`

The `[ds-angular-colleges]` shortcode adds a list of College filters that when clicked on, filter the results to only those of the selected College. The results are output as an unordered list by default, so it is a good idea to override the template and/or wrap the filters in some sort of container div.

#### Attributes
| Attribute Name | Description | Default Value | Example |
| -------------- | ----------- | ------------- | ------- |
class | Allows for the addition of css classes to the wrapper div of the Program Type filters. | empty | `[ds-angular-colleges class="my-css-class"]` would output `<div class="my-css-class">... colleges ... </div>`.

### `[ds-angular-pagination]`

The `[ds-angular-pagination]` shortcode outputs the pagination template used for when where are more results than are displayed on the page.

#### Attributes
| Attribute Name | Description | Default Value | Example |
| -------------- | ----------- | ------------- | ------- |
class | Allows for the addition of css classes to the wrapper div of the Program Type filters. | empty | `[ds-angular-pagination class="my-css-class"]` would output `<div class="my-css-class">... pagination ... </div>`.

### `[ds-angular-result-count]`

The `[ds-angular-result-count]` shortcode outputs the result count message after each query is complete. This can be a very good indication to the user that a search has completely, since it will update every time the search query, or program-type/college filters are updated. Currently, the search result message template is not adjustable.

#### Attributes
| Attribute Name | Description | Default Value | Example |
| -------------- | ----------- | ------------- | ------- |
class | Allows for the addition of css classes to the wrapper div of the Program Type filters. | empty | `[ds-angular-result-count class="my-css-class"]` would output `<div class="my-css-class">... result count message ... </div>`.

## Full Example

The following example outputs the angular application in multiple columns. The left column contains the search results and pagination and the right column contains the filters. The search input, result count and pagination appear above and below the columns.

_The following markup is using pseudo-Bootstrap 4 CSS Classes to give a general idea of layout options._

```
[ds-angular limit="25" update_h1="true" update_title="true"]
  <div class="container">
    [ds-angular-search placeholder="Search for a degree..."]

    <div class="col-md-9">
      [ds-angular-results class="my-2"]
      [ds-angular-pagination]
    </div>
    <div class="col-md-3">
      <h2>View Degrees By</h2>
      <div class="card">
        <h3>Colleges</h3>
        [ds-angular-colleges]
      </div>
      <div class="card">
        <h3>Program Type</h3>
        [ds-angular-program-types]
      </div>
    </div>
  </div>
[/ds-angular]
```
