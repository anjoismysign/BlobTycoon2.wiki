## YAML File Structure

1. **MinPoint**  
   Contains details for the starting point of the plot.
    - Must include a key for the world name (e.g., `World`).
    - Should include coordinate keys (e.g., `x`, `y`, `z`) that will be converted to a vector.

2. **Size**  
   Defines the dimensions of the plot.
    - Should include keys for the size dimensions (typically `x`, `y`, `z`).

3. **Direction**  
   Specifies the plot orientation.
    - Valid values are: `NORTH`, `SOUTH`, `EAST`, `WEST`.

4. **Home**  
   Provides a reference coordinate for the plot.
    - Should include coordinate keys (e.g., `x`, `y`, `z`).

## Sample YAML File

Below is an example YAML file that meets the requirements:

```yaml
MinPoint:
  x: 100.0
  y: 64.0
  z: 200.0
  World: world_nether
Size:
  x: 50.0
  y: 10.0
  z: 40.0
Direction: SOUTH
Home:
  x: 25.0
  y: 65.0
  z: 220.0
```