## YAML File Structure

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