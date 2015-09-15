# Pseudo-selectors

<table>
  <thead>
    <tr>
      <th>pseudo-selector</th>
      <th>use</th>
      <th>description</th>
      <th>state</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>:contains</td>
      <td>:contains('example string')</td>
      <td>Select all elements that contain the specified text.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:has</td>
      <td>:has(label)</td>
      <td>Selects elements which contain at least one element that matches the specified selector.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:eq</td>
      <td>li:eq(0)</td>
      <td>Select the element at index n within the matched set.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:gt</td>
      <td>:gt(0)</td>
      <td>Select all elements at an index greater than index within the matched set.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:lt</td>
      <td>:lt(5)</td>
      <td>Select all elements at an index less than index within the matched set.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:odd</td>
      <td>:odd</td>
      <td>Selects odd elements (based on it's position), zero-indexed.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:even</td>
      <td>:even</td>
      <td>Selects even elements (based on it's position), zero-indexed.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:selected</td>
      <td>:selected</td>
      <td>Selects all <option> elements that are selected.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:checked</td>
      <td>:checked</td>
      <td>Matches all checkbox, radio and select elements that are checked or selected.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:visible</td>
      <td>:visible</td>
      <td>Selects all elements that are visible.</td>
      <td>no support</td>
    </tr>
    <tr>
      <td>:target</td>
      <td>:target</td>
      <td>Selects the target element indicated by the fragment identifier of the document's URI (the hash at the end of the url).</td>
      <td>no support</td>
    </tr>
    <tr>
      <td>:root</td>
      <td>:root</td>
      <td>Selects the element that is the root of the document. Most of the time it will be <html></td>
      <td>no support</td>
    </tr>
    <tr>
      <td>:parent</td>
      <td>:parent</td>
      <td>Select all elements that have at least one child node (either an element or text).</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:only-of-type</td>
      <td>:only-of-type</td>
      <td>Selects all elements that have no siblings with the same element name.</td>
      <td>partial support</td>
    </tr>
    <tr>
      <td>:only-child</td>
      <td>:only-child</td>
      <td>Selects all elements that are the only child of their parent.</td>
      <td>partial support</td>
    </tr>
    <tr>
      <td>nth-of-type</td>
      <td>nth-of-type</td>
      <td>Selects all elements that are the nth child of their parent in relation to siblings with the same element name.</td>
      <td>partial support</td>
    </tr>
    <tr>
      <td>:nth-last-of-type</td>
      <td>:nth-last-of-type</td>
      <td>Selects all the elements that are the nth-child of their parent in relation to siblings with the same element name, counting from the last element to the first.</td>
      <td>partial support</td>
    </tr>
    <tr>
      <td>nth-last-child</td>
      <td>nth-last-child</td>
      <td>Selects all elements that are the nth-child of their parent, counting from the last element to the first.</td>
      <td>partial support</td>
    </tr>
    <tr>
      <td>nth-child</td>
      <td>nth-child</td>
      <td>Selects all elements that are the nth-child of their parent.</td>
      <td>partial support</td>
    </tr>
    <tr>
      <td>:not</td>
      <td>:not</td>
      <td>Selects all elements that do not match the given selector.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:last-of-type</td>
      <td>:last-of-type</td>
      <td>Selects all elements that are the last among siblings of the same element name.</td>
      <td>partial support</td>
    </tr>
    <tr>
      <td>:hidden</td>
      <td>:hidden</td>
      <td>Selects all elements that are the last among siblings of the same element name.</td>
      <td>no support</td>
    </tr>
    <tr>
      <td>:first</td>
      <td>:first</td>
      <td>Selects the first matched element.</td>
      <td>partial support</td>
    </tr>
    <tr>
      <td>:focus</td>
      <td>:focus</td>
      <td>Selects element if it is currently focused.</td>
      <td>no support</td>
    </tr>
    <tr>
      <td>:enabled</td>
      <td>:enabled</td>
      <td>Selects all elements that are enabled.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:empty</td>
      <td>:empty</td>
      <td>Select all elements that have no children (including text nodes).</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:disabled</td>
      <td>:disabled</td>
      <td>Selects all elements that are disabled.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:animated</td>
      <td>:animated</td>
      <td>Select all elements that are in the progress of an animation at the time the selector is run.</td>
      <td>no support</td>
    </tr>
    <tr>
      <td>:input</td>
      <td>:input</td>
      <td>Selects all input, textarea, select and button elements.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:button</td>
      <td>:button</td>
      <td>Selects all elements of type button.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:checkbox</td>
      <td>:checkbox</td>
      <td>Selects all elements of type checkbox.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:file</td>
      <td>:file</td>
      <td>Selects all elements of type file.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:image</td>
      <td>:image</td>
      <td>Selects all elements of type image.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:password</td>
      <td>:password</td>
      <td>Selects all elements of type password.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:radio</td>
      <td>:radio</td>
      <td>Selects all elements of type radio.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:reset</td>
      <td>:reset</td>
      <td>Selects all elements of type reset.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:submit</td>
      <td>:submit</td>
      <td>Selects all elements of type submit.</td>
      <td>supported</td>
    </tr>
    <tr>
      <td>:text</td>
      <td>:text</td>
      <td>Selects all elements of type text.</td>
      <td>supported</td>
    </tr>
  </tbody>
</table>
