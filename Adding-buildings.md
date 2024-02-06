This is a continuation of [Contribution rules](https://github.com/Kuvrot/Neneyotl/wiki/Contribution-and-coding-rules)

#### Adding buildings

* All buildings 3D models must be in .Obj
* The building mesh (default) must be rotated 135 in the Y axis
* The building hierarchy must be the following
  * > Parent object (this have the scripts, the obstacle, and other components)
      * > Default (Just has the mesh renderer)
          * > Canvas
              * > Slider

* If the building produce units then the hierarchy must be the following: 
  * > Parent object (this have the scripts, the obstacle, and other components)
      * > Default (Just has the mesh renderer)
          * > Canvas
              * > Progress image (A filled image)
              * > Slider
      * Its important to note that the Progress image always must be above the Slider

## How to add a building
   1. Add your .obj model to the buildings folder inside the models folder
   2. Go to `prototype -> prefabs -> buildings` and use a preexisting prefab building for yours (just remember to respect the hierarchy showed above).
   3. Add your building to the BuildingPrefabs list in the BuildingManager
   4. If your building has some interactions then make a menu inside `UIRoot` in the hierarchy and add it to the `BuildingMenuManager` script.
   5. You need to specify when your menu bust be showed 
   ```
      public void BuildingMenu ()
      {
        if (BuildingManager.instance.selectedBuilding != null)
        {
            string names = BuildingManager.instance.selectedBuilding.GetComponent<Building>().buildingName;

            if (names == "Settlement")
            {
                BuildingManager.instance.building_ui = Menus[1];

            }else if (names == "Eagle house")
            {
                BuildingManager.instance.building_ui = Menus[2];

            }else if (names == "Fortress")
            {
                BuildingManager.instance.building_ui = Menus[3];
            }
            else if (names == "Archery")
            {
                BuildingManager.instance.building_ui = Menus[4];
            }
            else if (names == "Your building name")
            {
                BuildingManager.instance.building_ui = Menus[your menu position on the list];
            }
            else
            {
                BuildingManager.instance.building_ui = Menus[0];
            }
        }
   ```








