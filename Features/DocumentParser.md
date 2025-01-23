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
**As input**
```
Heure de départ      Ligne   Destination         Vias                                                                                                                                                                                                   Voie
0 01                 IC 5    Lausanne            Renens VD, Lausanne                                                                                                                                                                                    2
0 04                 S30     Payerne             Yvonand, Cheyres, Estavayer-le-Lac, Cugy FR, Payerne                                                                                                                                                   3
0 15                 R       Grandson            Grandson                                                                                                                                                                                               1
0 20                 R       Lausanne            Essert-Pittet, Chavornay, Bavois, Eclépens, Cossonay-Penthalaz, Vufflens-la-Ville, Bussigny, Renens VD, Prilly-Malley, Lausanne                                                                        2
0 36                 IC 5    Biel/Bienne         Neuchâtel, Biel/Bienne                                                                                                                                                                                 1
0 47                 R       Grandson            Grandson                                                                                                                                                                                               1
4 35                 R       Ste-Croix           Yverdon William Barbey, La Brinaz, Valeyres-sous-Montagny, Essert-sous-Champvent, Vuiteboeuf, Baulmes, Six-Fontaines, Ste-Croix                                                                        13
4 44                 R       Cully               Ependes VD, Chavornay, Bavois, Eclépens, Cossonay-Penthalaz, Vufflens-la-Ville, Bussigny, Renens VD, Prilly-Malley, Lausanne, Pully, Lutry, Villette VD, Cully                                         2
5 01                 R       Ste-Croix           Yverdon William Barbey, La Brinaz, Valeyres-sous-Montagny, Essert-sous-Champvent, Vuiteboeuf, Baulmes, Six-Fontaines, Ste-Croix                                                                        13
5 04                 S30     Fribourg/Freiburg   Yvonand, Cheyres, Estavayer-le-Lac, Cugy FR, Payerne, Corcelles-Sud, Cousset, Léchelles, Grolley, Belfaux CFF, Givisiez, Fribourg/Freiburg                                                             3D
5 05                 R       Biel/Bienne         Concise, Gorgier-St-Aubin, Bevaix, Boudry, Colombier NE, Auvernier, Neuchâtel-Serrières, Neuchâtel, St-Blaise CFF, Cornaux NE, Cressier NE, Le Landeron, La Neuveville, Twann, Tüscherz, Biel/Bienne   3AB
5 15                 R       Cully               Essert-Pittet, Chavornay, Bavois, Eclépens, Cossonay-Penthalaz, Vufflens-la-Ville, Bussigny, Renens VD, Prilly-Malley, Lausanne, Pully, Lutry, Villette VD, Cully                                      2
5 17                 R       Grandson            Grandson                                                                                                                                                                                               1
5 33                 R       Ste-Croix           Vuiteboeuf, Baulmes, Six-Fontaines, Ste-Croix                                                                                                                                                          13
5 34                 S30     Fribourg/Freiburg   Yvonand, Cheyres, Estavayer-le-Lac, Cugy FR, Payerne, Corcelles-Sud, Cousset, Léchelles, Grolley, Belfaux CFF, Givisiez, Fribourg/Freiburg                                                             3
5 42                 IR 57   Genève-Aéroport     Morges, Gland, Nyon, Genève, Genève-Aéroport                                                                                                                                                           2
5 47                 R       Cully               Ependes VD, Chavornay, Bavois, Eclépens, Cossonay-Penthalaz, Vufflens-la-Ville, Bussigny, Renens VD, Prilly-Malley, Lausanne, Pully, Lutry, Villette VD, Cully                                         2
5 51                 R       Grandson            Grandson                                                                                                                                                                                               1
5 59                 IC 5    Lausanne            Renens VD, Lausanne                                                                                                                                                                                    2
6 01                 IC 5    Rorschach           Neuchâtel, Biel/Bienne, Grenchen Süd, Solothurn, Bahn-2000-Strecke, Olten, Aarau, Zürich HB, Zürich Flughafen, Winterthur, St. Gallen, Rorschach                                                       1
6 03                 R       Ste-Croix           Vuiteboeuf, Baulmes, Six-Fontaines, Ste-Croix                                                                                                                                                          13
6 04                 S30     Fribourg/Freiburg   Yvonand, Cheyres, Estavayer-le-Lac, Cugy FR, Payerne, Corcelles-Sud, Cousset, Léchelles, Grolley, Belfaux CFF, Givisiez, Fribourg/Freiburg                                                             3D
6 05                 R       Biel/Bienne         Concise, Gorgier-St-Aubin, Bevaix, Boudry, Colombier NE, Auvernier, Neuchâtel-Serrières, Neuchâtel, St-Blaise CFF, Cornaux NE, Cressier NE, Le Landeron, La Neuveville, Twann, Tüscherz, Biel/Bienne   3AB
6 15                 R       Grandson            Grandson                                                                                                                                                                                               1
Heure de départ   Ligne   Destination         Vias                                                                                                                                                                                                   Voie
7 34              S30     Fribourg/Freiburg   Yvonand, Cheyres, Estavayer-le-Lac, Cugy FR, Payerne, Corcelles-Sud, Cousset, Léchelles, Grolley, Belfaux CFF, Givisiez, Fribourg/Freiburg                                                             3
7 42              IR 57   Genève-Aéroport     Morges, Gland, Nyon, Genève, Genève-Aéroport                                                                                                                                                           2
7 45              R       Grandson            Grandson                                                                                                                                                                                               1
7 47              R       Cully               Ependes VD, Chavornay, Bavois, Eclépens, Cossonay-Penthalaz, Vufflens-la-Ville, Bussigny, Renens VD, Prilly-Malley, Lausanne, Pully, Lutry, Villette VD, Cully                                         2
7 59              IC 5    Lausanne            Renens VD, Lausanne                                                                                                                                                                                    2
8 01              IC 5    Rorschach           Neuchâtel, Biel/Bienne, Solothurn, Bahn-2000-Strecke, Olten, Aarau, Zürich HB, Zürich Flughafen, Winterthur, St. Gallen, Rorschach                                                                     1
8 03              R       Ste-Croix           Vuiteboeuf, Baulmes, Six-Fontaines, Ste-Croix                                                                                                                                                          13
8 04              S30     Fribourg/Freiburg   Yvonand, Cheyres, Estavayer-le-Lac, Cugy FR, Payerne, Corcelles-Sud, Cousset, Léchelles, Grolley, Belfaux CFF, Givisiez, Fribourg/Freiburg                                                             3
```
**As output**
```json
[
    {
        "Heure de départ": "0 01",
        "Ligne": "IC 5",
        "Destination": "Lausanne",
        "Vias": "Renens VD, Lausanne",
        "Voie": "2"
    },
    {
        "Heure de départ": "0 04",
        "Ligne": "S30",
        "Destination": "Payerne",
        "Vias": "Yvonand, Cheyres, Estavayer-le-Lac, Cugy FR, Payerne",
        "Voie": "3"
    },
    {
        "Heure de départ": "0 15",
        "Ligne": "R",
        "Destination": "Grandson",
        "Vias": "Grandson",
        "Voie": "1"
    },
    ...
]
```

## Tests  
- Significant time has been invested in testing this project. Tests are written in BDD style and should validate (and be the source of truth about) the project's requirements and acceptance criteria.  
- The tests are written using NUnit3 and use the interface to test the implementation.  
- It's expected that any implementation of the interfaces will pass the tests.  
- We expect all maintainers to maintain 100% of code coverage for the tests + test for principal exceptions + test for principal edge cases.

