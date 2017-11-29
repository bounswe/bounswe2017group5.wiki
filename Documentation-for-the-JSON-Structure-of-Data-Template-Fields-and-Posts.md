We utilize the JSON data type of PostgreSQL both for storing the fields information of a designed data template,
and for storing the user-put information into the data template fields as they share a post.
We have opted for the JSON data type, to accommodate the flexible structure of data template fields,
in accordance with our customer's demands.

JSON data type of PostgreSQL corresponds to the `JSONField` model field of Django,
available starting with the [version 1.9](https://docs.djangoproject.com/en/1.9/ref/contrib/postgres/fields/#jsonfield).
One important thing to note is that this field actually stores a string of JSON,
so make sure to stringify your objects as JSON before sending them to the Django API.

## JSON structure of Data Template Fields

The JSON structure for our data template fields have been designed with the possible need of extra flexibility in mind.
This does not necessarily mean that an end-user of our application will have that flexibility of control over
the fields of the data templates they design,
and we rather plan to keep this flexibility away from them to keep things simple and appealing to them.
Verbally, we may define the JSON structure as follows:

- It is an _array_ of __field__ objects, each one of them having:
  - a _string_ called `"type"` (1),
  - a _string_ called `"legend"`,
  - an _array_ called `"inputs"`, which is an array of __input__ objects, each one of them having:
    - a _string_ called `"type"` (2),
    - optionally, a _string_ called `"label"`,
    - optionally, a _string_ called `"side"`, to specify which side of the input itself the label is to be placed

Above names are designed to hold the following information and subjected to following restrictions within their values:

|  Name  |  Information  |  Restrictions  |  Examples  |
|--------|---------------|----------------|------------|
|  `"type"` (1)  |  Type of the whole field.  |  One of the predefined set of types we offer to our users.  |  <ul><li>`"checkbox"`<li>`"multisel"`<li>`"textarea"`<li>`"text"`<li>`"date"`</ul> |
|  `"legend"`  |  A label for the whole field.  |  Any non-malicious string that the designer of the template might have given to it.  |  <ul><li> TODO </ul>  |
|  `"type"` (2)  |  Type of the input.  |  One of the many input types that we support. Should be given in lowercase letters.  |  <ul><li> `"checkbox"`<li>`"url"`<li> `"textarea"`<li> `"select"`  </ul> |
|  `"label"`  |  A label for the input.  |  Any non-malicious string that the designer of the template might have given to it, or the value `false` for the absence of label.  |  <ul><li> `false`<li> TODO  </ul> |
|  `"side"`  |  Indicates the side on which the label of the input appears.  |  May be one `"R"` for right, `"L"` for left, or absent.  |  <ul><li> `"R"`<li> `"L"` </ul> |

The `input` object is not yet final, and we may (have to) extend it to accommodate information for some future template fields we are yet to implement.

### Example 1

TODO

### Example 2

TODO

## JSON structure of Posts (Post Data)

TODO
