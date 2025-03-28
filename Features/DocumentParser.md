# Document Parser  
The Document Parser project is responsible for "standardizing" the structure of incoming documents so that the Business Transformer can actually transform the data it contains.  
The main focus of this implementation is to instantiate objects compatible with the "Business Transformer" while minimizing the use of business knowledge to reduce the impact of business changes.  

## Architecture  
For this project, we have two parts:
### 1. Document Parser
- it is used to generate JSON format to organize the data hierarchically without real business knowledge except a "contract" with the "Export" of the ETL.
- An interface using generics is provided to allow the implementation of the Parse function.  
- The contract:  
  - The input MUST be a list of strings.  
  - Tables MUST have at least 3 white spaces between columns.  
  - An input MUST NOT have more than one table.  
  - If column width changes in the table, headers MUST be redefined (Headers MUST be the same 1:1)
### 2. Document Table Parser
- This part provides a complete "toolkit" as methods that was made to extract the data by their key from a table.
- Has strong dependencies on the table format which add some constraints to the input that can be sent to the API. In the other hand it allows this class to be a all in one that strongly relieves the rest of the document parser.

## Key Features and Implementation Details
### Document parsing 
- **String parsing**: As the only "complex" parsing case is from the table, every strings out of these are simply kept as they are.
### Table parsing 
_(a line = a row from the table)_
- **Table detection**: As the "Extract" provides strings from PDFs, their main behaviors is to be read by humans which makes these looking like standard words or sentences. In contrast, tables, which are visually sorted elements, add a lot of white space to the OCR results. By being the only relevant way to technically recognize a table, the document parser detect table when the line contains 3 white spaces in a row.
- **Headers definition**: Headers are the very first line of a table. By following this logic, When a table is detected, the first iteration is used to define the headers then the other ones to parse the values.
- **Columns definition**: To keep the information of which value belongs to which header, the parser should know about the columns definitions. It is done by getting the index of each first letter from every headers as a "column starting boundary". As the PDFs may adapt the column spacing depending on the content of the pages, the headers has to be redefined on each one of these to make sure that the column definition is still matching the input (headers can be redefined by simply using the exact same name as the one on the top of the table).
- **Value parsing**: On the read of a line, the parser will take each chars from a column start up to the first char of the next column (unincluded) trim this string then return the entire processed line as a key:value object.

### Example of a table 
See https://github.com/CPNV-ES-BI1-RIA2-ETL-INTERNAL-SOURCE/INTERNAL-SOURCE-TRANSFORM/tree/develop/DocumentParserTests/Data

## Tests  
- Significant time has been invested in testing this project. Tests are written in BDD style and should validate (and be the source of truth about) the project's requirements and acceptance criteria.  
- The tests are written using xUnit and use the interface to test the implementation.  
- It's expected that any implementation of the interfaces will pass the tests.  
- We expect all maintainers to maintain 100% of code coverage for the tests + test for principal exceptions + test for principal edge cases.

