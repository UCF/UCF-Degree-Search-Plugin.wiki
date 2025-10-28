## `[ucf-external-degree-list]`

Displays a basic list of degrees.  Unlike the `[degree-list]` shortcode provided by the [UCF Degree CPT Plugin](https://github.com/UCF/UCF-Degree-CPT-Plugin), this shortcode fetches degrees from a feed URL, meaning that you don't have to have the Degree CPT Plugin installed on your WordPress site to display degrees.

Degrees are fetched using the feed URL provided in the [["Angular Degree Search Rest API"|Settings]] plugin setting.

### Attributes

<table>
    <thead>
        <th>Name</th>
        <th>Description</th>
        <th>Default</th>
    </thead>
    <tbody>
        <tr>
            <td>program_types</td>
            <td>A comma-separated list of Program Type slugs to filter results by.</td>
            <td><code>null</code></td>
        </tr>
        <tr>
            <td>colleges</td>
            <td>A comma-separated list of College slugs to filter results by.</td>
            <td><code>null</code></td>
        </tr>
        <tr>
            <td>sort_by</td>
            <td>Corresponds to the name of a predefined sorting filter, by which results should be sorted/grouped.  A theme or other compatible plugin should register a filter on the <code>ucf_degree_external_list_sort_{$sort_by}</code> hook, where <code>$sort_by</code> refers to the value of this param.<br>If this param is used in this shortcode, but a filter with the given name is not defined, this param will have no effect.</td>
            <td><code>null</code></td>
        </tr>
        <tr>
            <td>layout</td>
            <td>A layout to display the list of shortcodes with. This plugin comes with one layout out-of-the-box, the 'classic' layout.</td>
            <td><code>"classic"</code></td>
        </tr>
        <tr>
            <td>limit</td>
            <td>The number of degrees to return. By default, all available degrees matching the provided filtering criteria are returned.</td>
            <td><code>-1</code></td>
        </tr>
        <tr>
            <td>group_heading</td>
            <td>Determines the element to use for each group's heading when using the <code>sort_by</code> parameter.</td>
            <td><code>h3</code></td>
        </tr>
        <tr>
            <td>heading_classes</td>
            <td>The CSS Classes added to the group headings.</td>
            <td><code>null</code></td>
        </tr>
        <tr>
            <td>list_classes</td>
            <td>The CSS Classes added to the unordered list surrounding each group of degrees.</td>
            <td><code>null</code></td>
        </tr>
        <tr>
            <td>list_item_classes</td>
            <td>The CSS Classes added to each list item within each list of degrees.</td>
            <td><code>null</code></td>
        </tr>
        <tr>
            <td>anchor_classes</td>
            <td>The CSS Classes added to each degree listing anchor element.</td>
            <td><code>null</code></td>
        </tr>
    </tbody>
</table>

### Examples

- Display a list of Bachelor's degrees.

  ```html
  [ucf-external-degree-list program_types="bachelor"]
  ```

### Available Program Types

Listed below are the available program types and their slugs.

* Graduate Program (graduate-program)
    * Doctorate (doctorate)
    * Graduate Certificate (graduate-certificate)
    * Master (master)
    * Specialist (specialist)
* Professional Program (professional-program)
* Undergraduate Program (undergraduate-program)
    * Bachelor (bachelor)
    * Minor (minor)
    * Undergraduate Certificate (undergraduate-certificate)