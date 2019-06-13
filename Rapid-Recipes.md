# Rapid Recipes

***
You want to go grocery shopping, but beforehand you need to figure out what you want to cook. So you go online and bookmark a set of 14 recipes for the next two weeks. When it comes time to make your shopping list, you have to manually visit each page & copy+paste/type/write down all the ingredients. However, not every ingredient is in the same measurement & there are also duplicate ingredients. Which requires an average person to manually visit their shopping list and make corrections to figure out how much of each ingredient they need to buy. (very time consuming)

***

We plan to design an application that can webscrape every similarly designed recipe website to pull in ingredient lists, perform unit conversions across different ingredients, find duplicate ingredients & add their amounts to the counterparts. Which would perform as the base of a larger web-application where users would be provided more (possibly premium)features. Features would include being able to see the price of certain ingredients as well as their entire shopping list, share shopping lists with other users (as well as other social media pages), connecting to Walmart’s pickup service so users could order their lists from our site,  & more as we continue designing.

***

We’re using Java for backend of the web-application. Possibly outsource for the frontend as I want to appeal to certain niches of people and the application should be sleek & simple. Currently, there are 5 primary classes that control the process of the working model. 

**[WebScrape.java](https://github.com/ryanspivey/Rapid-Recipes/blob/master/src/webScrape/WebScrape.java)** is the driver class. It takes in a URL and inserts it into an ArrayList <BaseRecipe>. This allows users to enter multiple links into the <BaseRecipe> list. If the user enters “-1” then the console will stop accepting entries & will insert the <BaseRecipe>list into a ‘Stacker’ object.

**[Stacker.java](https://github.com/ryanspivey/Rapid-Recipes/blob/master/src/webScrape/Stacker.java)** is a class that takes in an ArrayList<BaseRecipe>. The beef of this class is a getDuplicates() method which searches through a single array of all ingredients from all recipes for duplicate ingredients. However, not every duplicate ingredient name is identically similar (i.e. salt vs table salt). So when searching through the list, every element must be compared with every other element. When duplicates are found, their amounts should be added respectively to their counterparts & then deleted from the original list
Ingredient.java is the class that holds information about specific ingredients. It holds an ingredient’s name, amount, & unit.

**[BaseRecipe.java](https://github.com/ryanspivey/Rapid-Recipes/blob/master/src/websites/BaseRecipe.java)** is the class that holds information on all the ingredients within a single recipe. It’s constructed as an ArrayList<Ingredient> to hold all the ingredients.

**[UnitConversion.java](https://github.com/ryanspivey/Rapid-Recipes/blob/master/src/webScrape/unitConversion.java)** is a simple unit conversion class to convert common kitchen measurements. 

**[Fraction.java](https://github.com/ryanspivey/Rapid-Recipes/blob/master/src/webScrape/Fraction.java)** is a class for parsing fractions in the amounts given for ingredients. For example ‘¼ cup milk’ = 0.25 cup milk. This class is probably unnecessary and can be implemented as a method within a different class.

***

If all goes well, this application will provide a very useful service to anyone who spends a lot of money/time grocery shopping-- single people, broke people, mothers, bodybuilders, and the list goes on. Everyone needs to eat and no one wants to go grocery shopping, but this project could make that process simpler for everyone.