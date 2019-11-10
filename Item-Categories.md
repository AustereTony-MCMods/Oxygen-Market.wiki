### Concept

To search for items in the trading menu, there are several filters. Filters of categories and subcategories are used for basic filtering of existing offers, all other filters are applied after them. These Filters can be customized to display custom categories and items. By default, vanilla creative inventory categories are used. Categories are synchronized with the client when connected to the server.

### Customization

Categories and subcategories are configured through the file "item_categories.json" located along the path ".minecraft\config\oxygen\data\server\trade\presets\". For each category, a name and a set of subcategories are defined. For each subcategory, a name and a set of items are determined that will be displayed in it. To determine an item, its registration name is used, all other properties are ignored. As the name of categories/subcategories, you can use the final name (e.g. "Items"), or a localization key (e.g. "trade.category.items") for further localization through lang files.

**File Structure**

![](https://github.com/AustereTony-MCMods/Oxygen-Trade/blob/info/wiki/images/structure.png)

Standard file can be found [here](https://github.com/AustereTony-MCMods/Oxygen-Trade/blob/master/src/main/resources/assets/oxygen_trade/item_categories.json).

Regardless of the contents of the file, the category without filtering (named "All") will be created, it is used to display all available items. Also, subcategories without filtering will be added to each category to display all the items available for this category.

If you make changes to "item_categories.json", you must also update the version in "item_categories_version.txt". Version is determined as "long" number, just increase it by one (1), this will ensure synchronization with clients.