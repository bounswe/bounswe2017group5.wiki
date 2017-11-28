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

