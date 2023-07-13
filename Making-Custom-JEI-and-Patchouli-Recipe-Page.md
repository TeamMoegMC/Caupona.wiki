# Making Recipe Image
The frying and cooking recipe is somehow complex that may not able to express its meaning by auto-generated pages. So we use custom picture page instead, and provide a default jei page. If you would like to make perfect modifications, you must want to make custom page.   
[All Assets Used in Page](https://github.com/TeamMoegMC/Caupona/tree/1.19/page_materials)
`base_icons` are icons to show stew base, but they are deprecated as we use auto generated icons.   
`page_icons` are every elements used in page formatting.    
`prefabs` are predefined page elements, with it, you can easily make a simple page.     
`tag_icons` are icons for caupona defined tags.   
You can use any image editing software to make page, here are examples made by us:   
[Stew cooking](https://github.com/TeamMoegMC/Caupona/tree/1.19/src/main/resources/assets/caupona/textures/gui/recipes/cooking)   
[Frying](https://github.com/TeamMoegMC/Caupona/tree/1.19/src/main/resources/assets/caupona/textures/gui/recipes/frying)    
Base and product should leave blank as we would fill it in program.   
# Putting inside resourcepack
After making your picture, put it in `assets/{Recipe Modid}/textures/gui/recipes/{Recipe Path}`, as for datapack developer or mod developer, your recipes located in `data/{Recipe Modid}/recipes/{Recipe Path}`, for kubejs developers, simply use `{Recipe Modid}:{Recipe Path}` as recipe id. JEI Category would detect automatically and use this provided image page.    
# Making Patchouli Page
## Frying Recipe
```
{
  "category": "{Your Page Category}",
  "icon": "{Recipe Result Item}",
  "name": "{Page Name}",
  "pages": [
    {
      "type": "caupona:fryrecipe",
      "base": "caupona:gravy_boat",
      "img": "caupona:textures/gui/recipes/frying/sauteed_hodgepodge.png",
      "result": "caupona:sauteed_hodgepodge",
      "recipe": "caupona:frying/sauteed_hodgepodge"
    }
  ]
}
```
Json Object inside `pages` is recipe image page:
```
{
  "type": "caupona:fryrecipe",
  "base": "caupona:gravy_boat",
  "img": "caupona:textures/gui/recipes/frying/sauteed_hodgepodge.png",
  "result": "caupona:sauteed_hodgepodge",
  "recipe": "caupona:frying/sauteed_hodgepodge"
}
```
|Param|Description|
|-----|-----|
|type|Template Name, must be this value.|
|base|Base item, must be gravy boat for frying recipe.|
|img|Recipe Image Location|
|result|Result item id|
|recipe|Recipe Resource Location|

The template would check recipe id to determine tooltip to display.    
## Cooking Recipe
```
{
  "category": "{Your Page Category}",
  "icon": "{Recipe Result Item}",
  "name": "{Page Name}",
  "pages": [
    {
      "type": "caupona:cookrecipe",
      "base": "caupona:milk_based",
      "img": "caupona:textures/gui/recipes/cooking/fish_chowder.png",
      "result": "caupona:fish_chowder",
      "recipe": "caupona:cooking/fish_chowder"
    }
  ]
}
```
Basically same as sauteed, except type is different and base is actual base, base must be item. Caupona provided some icon item like `milk_based`,`any_based`,`stock_based`,`water_or_stock_based`, you can also define your own.