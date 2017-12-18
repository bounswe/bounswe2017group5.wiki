> **Recent Changes:** Added the documentation for the [`select` type fields of data templates](#select-new), [`select` type inputs](#select-new-1), and the [`options` field of the input objects](#options).

We utilize the JSON data type of PostgreSQL both for storing the fields information of a designed data template,
and for storing the user-put information into the data template fields as they share a post.
We have opted for the JSON data type, to accommodate the flexible structure of data template fields,
in accordance with our customer's demands.

JSON data type of PostgreSQL corresponds to the `JSONField` model field of Django,
available starting with the [version 1.9](https://docs.djangoproject.com/en/1.9/ref/contrib/postgres/fields/#jsonfield).
One important thing to note is that this field actually stores a string of JSON,
so make sure to stringify your objects as JSON before sending them to the Django API.

# JSON structure of Data Template Fields

The JSON structure for our data template fields have been designed with the possible need of extra flexibility in mind.
This does not necessarily mean that an end-user of our application will have that flexibility of control over
the fields of the data templates they design,
and we rather plan to keep this flexibility away from them to keep things simple and appealing to them.
Verbally, we may define the JSON structure as follows:

- It is an _array_ of __field__ objects, each one of them having:
  - a _string_ called `"type"` (1),
  - a _string_ called `"legend"`,
  - an _array_ called `"inputs"`, which is a __non-empty__ array of __input__ objects, each one of them having:
    - a _string_ called `"type"` (2),
    - optionally, a _string_ called `"label"`,
    - optionally, a _string_ called `"side"`,
    - <a name="options">optionally, an _array_ called `"options"`, which is an array of strings. __NEW__</a>

Above names are designed to hold the following information and subjected to following restrictions within their values:

|  Name  |  Information  |  Restrictions  |
|--------|---------------|----------------|
|  `"type"` (1)  |  Type of the field  |  One of the [predefined set of types](#field-types) we offer to our users  |
|  `"legend"`  |  Label for the field  |  Any non-empty string that the designer of the template might have given to it  |
|  `"type"` (2)  |  Type of the input  |  One of the many [input types that we support](#input-types). Should be given in lowercase letters  |
|  `"label"`  |  Label for the input  |  Any non-empty string that the designer of the template might have given to it, or the value `false` for the absence of label  |
|  `"side"`  |  Side on which the label of the input appears  |  May be `"R"` for right, `"L"` for left, or absent  |
|  `"options"`  |  Options of a dropdown input  |  Has to be a __non-empty__ array of non-empty strings  |

The `input` object is not yet final, and we may (have to) extend it to accommodate information for some future template fields we are yet to implement.

## Field Types
We have the following field types available:

### `"checkbox"`
This type of field contains a single input of type [`"checkbox"`](#checkbox-1).  
The web frontend refers to this type of field with the friendly name "Checkbox".

### `"multisel"`
This type of field contains multiple inputs of type [`"checkbox"`](#checkbox-1).  
The web frontend refers to this type of field with the friendly name "Multiple Selection".

### `"textarea"`
This type of field contains a single input of type [`"textarea"`](#textarea-1).  
The web frontend refers to this type of field with the friendly name "Text Area".

### `"text"`
This type of field contains a single input of type [`"text"`](#text-1).  
The web frontend refers to this type of field with the friendly name "Text Line".

### `"number"`
This type of field contains a single input of type [`"number"`](#number-1).  
The web frontend refers to this type of field with the friendly name "Number".

### `"date"`
This type of field contains a single input of type [`"date"`](#date-1).  
The web frontend refers to this type of field with the friendly name "Date".

### `"email"`
This type of field contains a single input of type [`"email"`](#email-1).  
The web frontend refers to this type of field with the friendly name "E-mail".

### `"url"`
This type of field contains a single input of type [`"url"`](#url-1).  
The web frontend refers to this type of field with the friendly name "URL".

### `"tel"`
This type of field contains a single input of type [`"tel"`](#tel-1).  
The web frontend refers to this type of field with the friendly name "Phone Number".

### `"select"` __NEW__
This type of field contains a single input of type [`"select"`](#select-new-1).  
The web frontend refers to this type of field with the friendly name "Dropdown".

## Input Types
We have the following input types available:

### `"checkbox"`
This type of input is capable of holding a single Boolean value.  
The web frontend realizes this input by using the `<input type="checkbox">` objects.

### `"textarea"`
This type of input is capable of holding multi-line plain-text value.  
The web frontend realizes this input by using the `<textarea>` objects.

### `"text"`
This type of input is capable of holding a single-line plain-text value.  
The web frontend realizes this input by using the `<input type="text">` objects.

### `"number"`
This type of input is capable of holding a single numerical value.  
The web frontend realizes this input by using the `<input type="number">` objects. The web frontend currently only supports whole numbers.

### `"date"`
This type of input is capable of holding a single date value.  
The web frontend realizes this input by using the `<input type="date">` objects.

### `"email"`
This type of input is capable of holding a single e-mail address as a value.  
The web frontend realizes this input by using the `<input type="email">` objects.

### `"url"`
This type of input is capable of holding a single URL as a value.  
The web frontend realizes this input by using the `<input type="url">` objects.

### `"tel"`
This type of input is capable of holding a single telephone number as a value.  
The web frontend realizes this input by using the `<input type="tel">` objects.

### `"select"` __NEW__
This type of input is capable of holding one of the strings found within the [`options`](#options) as its value.  
The [`options` field](#options) (required) is used for keeping the allowed list of string values for the input.  
The web frontend realizes this input by using the `<select>` objects and with `<option>` objects within it.

## Examples

TODO

# JSON structure of Posts (Post Data)

The current JSON structure is under maintenance.