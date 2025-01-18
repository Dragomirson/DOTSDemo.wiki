### 1. **Create a DataAsset:**
    
- Example: Create a DataAsset for a slow effect applied when a character is hit. Use the tag "SlowEffect" and set the duration to 5 seconds for automatic removal.
    
- Inherit from `DOTDataAsset` to build your own DataAsset.
    
- Configure parameters as needed in your custom DataAsset.
### 2. **Add and Implement the DOTInterface:**
    
- In your actor, apply the `DOTInterface` and implement its functions.
### 3. **Ensure the Modifier Activates:**
    
- In the `DOTPreSpawn` function, set `ReturnValue` to `True` to enable the modifier.
### 4. **Adding a Modifier via Blueprint:**
    
- Access `DOTSWorldSubsystem` from anywhere in your Blueprint graph. Typically, this can be retrieved via the `Get Game World` function followed by `GetSubsystem`.
    
- Call `Create Modifier` and provide required parameters (e.g., Target Actor, Data Asset).