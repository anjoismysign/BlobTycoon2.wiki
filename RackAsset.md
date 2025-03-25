## YAML File Structure

* **Action-Holder**
    - Example:
      ```yaml
      Action-Holder:
        Actions:
        - "action_name1"
        - "action_name2"
        Cooldown: 0
      ```
      
* **Max-Storage**
    - Example:
      ```yaml
      Max-Storage: 2
      ```

* **Structure-Model**
   - Optional TranslatableItem replacement
   - Example:
     * ```yaml
       Structure-Model:
         Structure: "path/to/model"
         Place-Sound: BlobTycoon.Stone-Place
         Remove-Sound: BlobTycoon.Stone-Break
       ```
     * ```yaml
       Structure-Model:
         Structure: "path/to/model"
         Place-Sound: BlobTycoon.Stone-Place
         Remove-Sound: BlobTycoon.Stone-Break
         TranslatableItem: "BlobTycoon.Stone"
       ```


* **Structure-Data**
    - Example:
      ```yaml
      Structure-Data:
        Area:
          X: 6
          Y: 6
          Z: 6
        Remove-Pivot:
          X: 3
          Y: 3
          Z: 3
        Remove-Relative-Offset:
          X: -3
          Y: 0
          Z: -3
        Selector-Offset:
          X: -3
          Y: 0
          Z: -3
       ```
     
* **Sellable**
    - Example:
      ```yaml
      Sellable:
        Buying-Currency: "coins"
        Buying-Price: 1000
        Selling-Currency: "coins"
        Selling-Price: 500
      ```
      
* **TagSet**
    - Example:
      ```yaml
      TagSet: "tag1"
      ```
      
* **EarnerHolder**
    - Example:
      ```yaml
      EarnerHolder:
        coins:
          Amount: 1
      ```
      
* **ScalarEarnerHolder**
    - Example:
      ```yaml
      ScalarEarnerHolder:
        coins:
          Amount: 1
      ```

* **MechanicsProcessorHolder**
   - Mechanics:
     - power
     - cooling
   - Types:
     - Consumption
     - Production
   - Example:
     ```yaml
     MechanicsProcessorHolder:
       Consumption:
         power:
           Amount: 65
       Production:
         cooling:
           Amount: 110
     ```