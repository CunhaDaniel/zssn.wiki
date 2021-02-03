# Features project list

## Models

* Survivor: represents the survivors in the zombie invasion
* Itens: belongs to inventory
* Inventory: belongs to survivors 
* last location: represents the survivor location in lat and long in the apocalipse

## Business Rules

* The survivor don't needs keep the actual location, but they needs keep the last location.
* A infected survivor can't trade items with others survivors
* A infected survivor don't be listed in reports
* A infected survivor can't manipulated own items
* A survivor is tagged as infected when other 3 survivors reports their infection 
* Survivors can't add or remove items the items should be declared when they will created
* Survivors can trade items (Following the bellow table)

| Item        | Points           |
| ------------- |:-------------:| 
| water      | 4 points | 
| food      | 3 points      |  
| medicine | 2 points      |   
| ammunition | 1 point |

## Reports

* Infected and non-infected survivors percentage
* Lost points because infected survivors
* Average resources by survivor