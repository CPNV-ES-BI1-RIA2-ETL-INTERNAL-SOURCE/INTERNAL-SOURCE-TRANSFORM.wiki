# Business Transformer
The **Business Transformer** project is designed to handle the transformation of semi-structured document data into domain-specific business objects using a schema mapping. Its primary goal is to decouple data manipulation logic from domain logic, allowing flexible and reusable data transformations.

## Architecture
For this project, we have two parts :

### 1. **String Manipulation**
- This part provides a reusable set of functions to manipulate strings (non-structured data or non-business data).
- It comes with a standard implementation using the .NET standard library. Examples include splitting, prefix removal, and regex processing.
- The operations in this module are designed to ensure robustness, including handling edge cases such as empty inputs or invalid formats.

### 2. **Mapping**
- This part provides functionality to transform semi-structured document data into structured JSON documents or other business-specific objects.
- It uses a schema mapping defined in terms of `FieldMapping` objects that describe the transformation logic for each field.
- Key features include support for nested mappings, parent-child relationships in data, and the ability to dynamically process arrays.
- **Main Components:**
   - `FieldMapping<TFrom>`: Represents a mapping from an input field index (`TFrom`) to a transformed output field, including optional methods to apply transformations.
   - `JsonMappingTransformer`: Implements the logic to process a mapping and produce structured output.
   - **Methods**: Supports a wide range of reusable transformations such as regex application, localization-aware date parsing, and custom transformations via user-defined parameters.

---

## Key Features and Implementation Details

### Transformations
- **Dynamic Mappings:** The transformer supports dynamic mappings provided at runtime, making it highly flexible for various input schemas.
- **Bag Concept:** Temporary storage (referred to as "bag") allows sharing intermediate results across different transformation steps.
- **Method Chaining:** Multiple methods can be applied to a field sequentially to achieve complex transformations.

### Error Handling
- Comprehensive error handling includes checks for out-of-range indices, invalid formats, and missing keys in dynamic objects.
- Custom exceptions, such as `InvalidInputFormatException`, are thrown when the input data violates the expected schema.
- Note that, to catch all project related exception, we use interfaces instead of concrete classes so we can reserve inheritance for custom typed system exception like `ArgumentException`.

### Example of mapping
- **Input Schema:**
```json
[
  {
    "from": 0,
    "onlyBag": true,
    "name": "Name",
    "methods": [
      {
        "name": "RemovePrefixes",
        "parameters": {
          "prefixes": ["Bahnhof","Station"],
          "separator": "/"
        }
      }
    ]
  },
  {
    "from": 2,
    "name": "Departures",
    "methods": [
      {
        "name": "ProcessArray",
        "parameters": {
          "fields": [
            {
              "from": "Ligne",
              "name": "Train",
              "methods": [
                {
                  "name": "Regex",
                  "parameters": {
                    "pattern": "(?<G>[A-Z]+)\\s*(?<L>\\d+)?"
                  }
                },
                {
                  "name": "EmptyToNull",
                  "parameters": {}
                }
              ]
            }
          ]
        }
      }
    ]
  }
]
```

- **Explanation of the mapping:**
At the root level, we have two `FieldMapping` objects with these properties:
- `from`: The index of the row in the input data (if array) or the key in the input object / dictionary.
- `name`: The name of the field in the output JSON.
- `methods`: A list of transformations to apply to the field (can be chained).
- `onlyBag`: If true, the field will be stored in the bag and not output directly.

Each `Method` object has these properties:
- `name`: The name of the method to apply.
- `parameters`: A dictionary of parameters to pass to the method (structure depends on the method).
- `metaParameters`: A list of `MetaParameter` objects that define dynamic parameters based on the bag (resolved at runtime and then passed to the method as parameters).
---

#### Commonly used methods
##### 1. **`RemovePrefixes`**
- **Input:** (string)
- **Purpose:** Removes specific prefixes from a string.
- **Parameters:**
  - `prefixes` (string[]): The list of prefixes to remove.
  - `separator` (string): A character separator used to strip concatenated prefixes.
- **Returns:** (string) The input string with the specified prefixes removed.

##### 2. **`ParseLocalisedDate`**
- **Input:** (string)
- **Purpose:** Parses a date string in a specific format and culture.
- **Parameters:**
  - `format` (string): The expected date format (e.g., `"dd/MM/yyyy"`).
  - `cultures` (string[]): A list of culture codes for localization (e.g., `"en-US"`, `"de-DE"`).
- **Returns:** (DateTime) The parsed date value.

##### 3. **`Split`**
- **Input:** (string)
- **Purpose:** Splits a string into parts based on a given separator.
- **Parameters:**
  - `separator` (string): The character or substring to use as a delimiter.
- **Returns:** (string[]) An array of substrings.

##### 4. **`Regex`**
- **Input:** (string)
- **Purpose:** Applies a regular expression to a string and extracts matching groups.
- **Parameters:**
  - `pattern` (string): The regex pattern to match.
- **Returns:** (Dictionary<string, string>) A dictionary of named groups and their corresponding values.

##### 5. **`SplitLetterNumber`**
- **Input:** (string)
- **Purpose:** Splits a string into its letter and number components.
- **Returns:** (Dictionary<string, string>) A dictionary with keys `"Letter"` and `"Number"`.

##### 6. **`EmptyToNull`**
- **Input:** (string, Dictionary, Array)
- **Purpose:** Converts empty strings or objects with empty values to `null` (properties, elements or simple value).
- **Returns:** (string or object) The input value or `null` if it is empty (or key - values / elements with null instead of empty value).

##### 7. **`Take`**
- **Input:** (string, Dictionary, Array)
- **Purpose:** Retrieves a specific property or key from an object or array.
- **Parameters:**
  - `property` (string): The name of the property to extract.
- **Returns:** (string or object) The value of the specified property or key.

##### 8. **`ProcessArray`**
- **Input:** (Array<Object>)
- **Purpose:** Processes an array by applying nested field mappings to each element.
- **Parameters:**
  - `fields` (list): The mapping definitions for the elements within the array (similar to the root level).
  - `parentFields` (list, optional): Additional mappings for shared parent fields.
- **Returns:** (Array<Object>) The transformed array with nested mappings applied.

##### 9. **`CombineDateTime`**
- **Input:** (TimeSpan, DateTime)
- **Purpose:** Combines a `TimeSpan` (e.g., `"12:30"`) with a `DateTime` (e.g., `"2025-01-23"`) into a single `DateTime`.
- **Parameters:**
  - `dateToAppend` (DateTime): The base date to append the time to.
---

## Tests
- A lot of times has been put into the tests of this project. They are written in BDD style and should validate (and be the source of truth about) the requirements of the project. These should equal the requirements of the project / acceptance criteria.
- All implementations classes of this project rely on interfaces.
- The tests are written using NUnit3 and use the interface to test the implementation.
- It's expected that any implementation of the interfaces will pass the tests.
- We expect all maintainers to maintain 100% of code coverage for the tests + test for principal exceptions + test for principal edge cases.
