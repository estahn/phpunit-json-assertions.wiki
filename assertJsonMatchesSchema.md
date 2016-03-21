Asserts that json content is valid according to the provided schema.

```php
    /**
     * Asserts that json content is valid according to the provided schema file.
     *
     * Example:
     *
     *   static::assertJsonMatchesSchema('./schema.json', json_decode('{"foo":1}'))
     *
     * @param string       $schema  Path to the schema file
     * @param array|object $content JSON array or object
     */
    public static function assertJsonMatchesSchema($schema, $content)
```

## Simple example
The JSON document shows a blog entry with a number of attributes.

The JSON schema should validate:
* Has attributes `id`, `title`, `created_at`, `tags`, `_links`.
* Has **only** attributes defined above (fail on non specified attributes)
* Attribute should have the correct type
  * `id` is _integer_
  * `title` is _string_
  * `created_at` is _string_ with correct pattern
  * `tags` is _array_ with at least 1 item

### JSON document
```json
{
  "id" : 33,
  "title" : "This is blog title #33",
  "created_at" : "2009-03-24T16:24:32.057+01:00",
  "tags" : [
    "foo",
    "bar"
  ]
}
```

### JSON Schema
```json
{
  "$schema" : "http://json-schema.org/draft-04/schema#",
  "type" : "object",
  "required" : [ "id", "title" ],
  "additionalProperties" : false,
  "properties" : {
    "id" : { "type" : "integer" },
    "title" : { "type" : "string" },
    "created_at" : { "type" : "string", "pattern" : "\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2}" },
    "tags" : {
      "type" : "array",
      "minItems" : 1,
      "items" : { "type" : "string" },
      "uniqueItems" : true
    }
  }
}
```

### The Test
```php
class ExampleTest extends \PHPUnit_Framework_TestCase
{
    public function testExample()
    {
        $content = file_get_contents('my-dir/assertJsonMatchesSchema_simple.json');

        static::assertJsonMatchesSchema('my-dir/assertJsonMatchesSchema_simple.schema.json', $content);
    }
```

### Failure examples
Success is usually quite boring as you won't see much. Here are a couple of failure output examples:

**JSON document change:**
```json
"id" : "33"
```
**Output:**
```
- Property: id, Contraint: type, Message: String value found, but an integer is required
- Response: {"id":"33","title":"This is blog title #33","created_at":"2009-03-24 16:24:32","tags":["foo","bar"]}
Failed asserting that false is true.
```

**JSON document change:**
```json
"created_at" : "foobar"
```
**Output:**
```
- Property: created_at, Contraint: pattern, Message: Does not match the regex pattern \d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}
- Response: {"id":33,"title":"This is blog title #33","created_at":"foobar","tags":["foo","bar"]}
Failed asserting that false is true.
```

## Advanced example

![](http://yuml.me/diagram/scruffy;dir:LR/class/%5BCustomer%5D-%3E%5BWishlist%5D,%20%5BWishlist%5D-%3E%5BWishlistItem%5D,%20%5BWishlistItem%5D-%3E%5BProduct%5D,%20%5BCustomer%5D-%3E%5BOrder%5D,%20%5BOrder%5D-%3E%5BLineItem%5D,%20%5BLineItem%5D-%3E%5BProduct%5D.png)

### Normalize your schema