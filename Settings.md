The UCF Degree Search Settings page includes general settings, settings specific to the [[Typeahead shortcode|Typeahead-Shortcode]] and settings specific to the [[Angular shortcode|Angular-Shortcode]].

## General Settings

| Setting Name | Default Value | Description |
| ------------ | ------------- | ----------- |
(Default) Number of Typeahead Results|5|Determines the default number of typeahead results to display if no value is provided to the `ucf-degree-search` shortcode.
Include Typeahead | true | When checked, the typeahead and bloodhound javascript libraries will automatically be included on pages using the `ucf-degree-search` shortcode.
Automatically Initialize | true | When checked, the typehead will be initialized on page load. Leave unchecked if [overriding certain typeahead settings via your own javascript](Typeahead-Shortcode#custom-initialization).
Utilize Short Name | true | When checked, the typeahead will use shortnames when displaying subplans (tracks) in the Angular shortcode results. If the post_meta `degree_short_name` is set, this will be displayed. If not, the `post_title` will be displayed.
Typeahead Form Action | https://www.ucf.edu/degree-search/ | If a URL is provided in this field, the Typeahead input will be wrapped in a form tag. When the user presses return or the submit input is clicked, a GET request will be submitted to the URL provided. This allows for sending users to a separate search page if they do not find the result they're looking for. Can be overridden by the `[ucf-degree-search]` shortcode attribute `form_action`.

## Rest API
| Setting Name | Default Value | Description |
| ------------ | ------------- | ----------- |
Degree Rest API Path | https://www.ucf.edu/online/wp-json/wp/v2/degrees/ | The API path to use for the Typeahead shortcode when retrieving results.
Query Parmeters (Default) | %q | The default query parameter structure to use when querying the Degree Rest API Path. For example, `?search=%q` would be the appropriate query parameter to use for the default Degree Rest API Path.

## Angular Search
| Setting Name | Default Value | Description |
| ------------ | ------------- | ----------- |
Angular Degree Search Rest API | https://www.ucf.edu/online/wp-json/ucf-degree-search/v1 | The API path to use for the Agnular shortcode when retrieving results.
Include Angular | true | When checked, the angular and angular-routes javascript files will be included on pages where the `[ds-angular]` shortcode is present.
Default Angular Title | `<h1>Degree Search</h1>` | The template to use when generating the title on the angular search page or pages. For more information on what tempalte tags are available for this, refer to the [Title and Heading Tempaltes](https://github.com/UCF/UCF-Degree-Search-Plugin/wiki/Title-and-Heading-Templates) page.
Default Angular Heading | `<span class="header-title">Degree Search</span> {{#if hasFilters}}<span class="header-subtitle">Find {{#if selectedProgramTypeDisplay}}{{stripDegree selectedProgramTypeDisplay}}{{/if}}{{#if searchQuery}} {{capitalize searchQuery}}{{/if}} Programs{{#if selectedCollegeDisplay}} at the {{selectedCollegeDisplay}}{{/if}} at UCF.</span>{{/if}}` | The template used to set the h1 on a page using the angular degree search shortcode. For more information what template tags are available for this, refer to the [Title and Heading Tempaltes](https://github.com/UCF/UCF-Degree-Search-Plugin/wiki/Title-and-Heading-Templates) page.
