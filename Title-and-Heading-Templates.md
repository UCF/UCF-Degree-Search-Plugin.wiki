The `[ds-angular]` shortcode can automatically update the page's title and h1 based on templates defined in the plugin settings. The template is defined by using a series of variables and a markup language specific to the javascript library Handlebars. This page will describe some of the operators and variables available for use.

## General Structure

The **Heading Template** setting can accept any valid HTML as well as the Handlebars markup. The **Title Template** only accepts text, and HTML titles cannot contain markup.

Here is a simple example of a title template:

`Degree Search | {{searchQuery}} Degrees | University of Central Florida`

If the user has typed "history" into the search field, this template would output "Degree Search | history Degrees | University of Central Florida" into the title element. If there was nothing typed into the search field, the output would be "Degree Search |  Degrees | University of Central Florida".

The same basically applies to the heading template, only that HTML tags can also be added. For example:

`Degree Search - <i>{{searchQuery}}</i> Degrees`

This template would output "Degree Search - _history_ Degrees" and "Degree Search -  Degrees", for the searchQuery "history" and no search query, respectively.

## Flow Control

There may be instances where you don't want a certain part of a template to process unless the variable being used is present. In these cases, there are conditional operators that can be used to make the template a little smarter.

For example, if we don't want the `{{searchQuery}} Degrees` part of our example template to be visible when there is no text in the search field, you can use the following template to do this:

`Degree Search{{#if searchQuery}} | {{searchQuery}} Degrees{{/if}} | University of Central Florida`

This would output:

`Degree Search | history Degrees | University of Central Florida` when the searchQuery is history and;
`Degree Search | University of Central Florida` when the searchQuery is empty.

### Conditional Operators

#### `{{#if var}}{{/if}}`

Will only process the inner part of the template if the variable is not empty or true.

Example:

Variables: `searchQuery` is "history"

Template: `Degree Search - {{#if searchQuery}}{{searchQuery}} Degrees{{/if}}

Output: `Degree Search - history Degrees`

#### `{{#each var}}{{/each}}`

Will loop through an array of objects, allowing you to output some text for each one.

Example:

Variables: `careerPaths`
```
[
   {
      "name": "History Teacher"
   },
   {
      "name": "Curator"
   }
]
```

Template: `for jobs in{{#each careerPaths}} {{name}},{{/each}}`

Output: `for jobs in History Teacher, Curator`

More built in helpers can be found [on the Handlebars website](https://handlebarsjs.com/builtin_helpers.html).

### Custom Helpers

The degree search plugin has two custom handlebar helpers.

#### `capitalize`

The `capitalize` helper will capitalize the first letter of each word accept for common articles and commonly used short words not capitalized in titles. To use the helper, place it before the variable that needs to be capitalized.

`{{capitalize searchQuery}}`

#### `stripDegree`

The `stripDegree` helper removes the words `Degree`, `Degrees`, `Program` and `Programs` from a string. This is used to make the `programType` names more consistent when including within a heading or title.

## Available Variables

`searchQuery` - The text currently entered into the search field.

`hasFilters` - A boolean (true/false) variable the will be true if any filters are selected (programType or college) and/or the `searchQuery` is not blank.

`selectedProgramType` - The currently selected Program Type filter. This will return the slug of the program type, e.g. `undergraduate-degree`.

`selectedProgramTypeDisplay` - The currently selected ProgramType filter. This will return the name of the program type, e.g. `Undergraduate Degrees`.

`selectedCollege` - The currently selected College filter. This will return the slug of the college, e.g. `arts-and-humanities`.

`selectedCollegeDisplay` - The currently selected College filter. This will return the name of the colleged, e.g. `College of Arts and Humanities`.

`totalResults` - The total count of results.

`currentPage` - The current page of results being viewed.

`totalPages` - The total number of pages for the current search.

`startIndex` - The index of the first result currently visible.

`endIndex` - The index of the last result currently visible.
