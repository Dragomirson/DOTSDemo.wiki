### Contains Modificators by Name

- **Description**: Checks if a modifier with a specific name exists on the target actor.
- **Inputs**:
    - `Target Actor`: The actor to check.
    - `Modifier Name`: The name of the modifier.
- **Output**: Returns `true` if found, `false` otherwise.

### Contains Modificators by Tags

- **Description**: Verifies if modifiers with specified tags exist on the actor.
- **Inputs**:
    - `Target Actor`: The actor to check.
    - `Gameplay Tags`: Tags for filtering.
    - `Tag Match Type`: Match all (`HasAll`) or any (`HasAny`) tags.
- **Output**: Returns `true` if modifiers match the criteria.

### Get All Modifiers

- **Description**: Retrieves a list of all active modifiers on the actor.
- **Inputs**:
    - `Target Actor`: The actor to query.
- **Output**: An array of active modifiers.

### Create Modificator

- **Description**: Adds a new modifier to an actor.
- **Inputs**:
    - `Target Actor`: The actor receiving the modifier.
    - `Data Asset`: Defines the modifier's behavior.
    - `Instigator Actor`: Optional actor triggering the modifier.
    - `Trigger in Any Thread`: Enables multithreaded execution.
    - `Force Update Interval`: Sets a custom update interval.

### Find Modificators by Name

- **Description**: Searches for modifiers with a specific name.
- **Inputs**:
    - `Target Actor`: The actor to search.
    - `Modifier Name`: The modifier name to find.
- **Output**: An array of matching modifiers.

### Remove Modificators by Tags

- **Description**: Deletes all modifiers matching specified tags.
- **Inputs**:
    - `Target Actor`: The actor to clean up.
    - `Gameplay Tags`: Tags for filtering.
    - `Tag Match Type`: Match all (`HasAll`) or any (`HasAny`) tags.
    - `Call Destroy in Interface`: Optionally invoke the interface destroy logic.