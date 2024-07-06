| | Integration |
|---|-------------|
| Lead | Identify comparable variable-methods. |
| Do | Integrate the new data collection.|
| Measure | Is it clear how the variables connected across the data and why? Could someone else reasonably agree with your decisions?|

Integrating new data into a data collection is highly context dependent.
Data methods are sometimes comparable under one context but not under a second.
These decisions are not possible to automate at this point (although future semantic work might change this) and must be manually mapped by a domain expert.

We generally recommend creating a map of the variables/methods from the contributing data to the data collection.
This can be done either by a table combined with a `dplyr::join`-family function or `dplyr::case_when` statement.
The goal of this phase is not code-for-automation but code-for-documentation.