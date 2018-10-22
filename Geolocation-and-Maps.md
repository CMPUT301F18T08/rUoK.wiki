## US 10.01.01
| UseCaseName | SpecifyLocation |
| ------: | :------ | 
| Participating Actors | Patient (Primary) |
| Goal | Specify a geo location of record on map |
| Trigger | Patient select location option |
| Precondition | Geo location of records connected to map |
| Postcondition | On success, geo location of the record will change on the map |
| Basic flow | 1. System prompts patient to enter a geo location<br>2. Patient submits geo location<br>3. System specify a location on the map |
| Exceptions | 3: If there are no matching geo location<br>3.1: System displays an error<br>3.2: System returns to step 1 |

## US 10.02.01
| UseCaseName | FindLocation |
| ------: | :------ | 
| Participating Actors | Patient (Primary), Provider (Secondary) |
| Goal | Specify a geo location of record on map |
| Trigger | Patient select search option |
| Precondition | Geo location of records connected to map |
| Postcondition | On success, geo location of the record will display on the map |
| Basic flow | 1. System prompts patient to enter title of the record<br>2. Patient submits title<br>3. System specify a location on the map |
| Exceptions | 3: If there are no matching title<br>3.1: System displays an error<br>3.2: System returns to step 1 |

## US 10.03.01
| UseCaseName | ViewLocations |
| ------: | :------ | 
| Participating Actors | Patient (Primary), Care provider (Secondary) |
| Goal | Demonstrate a map of all records for a patient |
| Trigger | Patient or Care provider choose view_map |
| Precondition | view_map is connected to a map |
| Postcondition | On success, every record specified on the map with location |
| Basic flow | 1. Patient or care provider choose view_map<br>2. System prompts map |
| Exceptions | 2: If there are no map connect<br>2.1: System displays an error<br>2.2: System exit|