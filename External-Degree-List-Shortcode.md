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
            <td>TODO</td>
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
    </tbody>
</table>

### Examples

- Display a list of Bachelor's degrees.

  ```html
  [ucf-external-degree-list program_types="bachelor"]
  ```
