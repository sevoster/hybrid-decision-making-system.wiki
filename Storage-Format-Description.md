# Storage Format Description

Using MongoDB to store data: rules and facts.

## Fact Format

Example of fact document in database:

```json
{
    "id": 129,
    "type": "a",
    "text": "Does it work?",
    "out": [1, 0.8, 12],
    "coefficient": 0.9 
}
```
* **_id_** - unique identificator (using for search in database)
* **_type_** - type of fact:
    * _'a'_ - antecedent
    * _'c'_ - consequent
    * _'ic'_ - intermediate consequent
* **_text_** - human readable description
* **_out_** - list of coefficients of out edges (only for antecedents)
* **_coefficient_** - coefficient of confidence (only for consequents)

# Rule Format

Example of rule document in database:
```json
{
    "predecessors": [
        {
            "id": 0,
            "coefficient": 0.2
        },
        {
            "id": 1,
            "coefficient": 0.7
        }
    ],
    "successor": {
        "id": 12,
        "coefficient": 0.9
    }
}
```
* **_predecessors_** - list of predecessors (antecedents|intermediate consequents) with coefficients of confidence
    * _id_ - identificator of antecedent
    * _coefficient_ - confidence value for this rule
* **_successor_** - consequent description
    * _id_ - indentificator of consequent
    * _coefficient_ - confidence coefficient