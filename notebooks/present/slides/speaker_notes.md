# Presentation

## Outline

### Motivation (3 minutes)

- Have you ever followed a recipe and been disappointed in the results?
- Many variables at play; maybe your measurements were off, perhaps your stove or oven is hotter than the recipe author, perhaps the recipe was not well tested or written
- I started this project wondering if there was a way to take a recipe as-written, and find a way to improve it
- I love baking and immediately thought about pizza making - it's something I spend a lot of time researching and investigating to puruse the kinds I've had in New York City and other places.
- Turns out I'm not alone - people seem to be very interested in making pizza at home based on Google search trends and the success of companies like Ooni and Gozney who provide specialzied equipment

### Research Question (2 minutes)

- So my research started, as all good research does, with the research question;
- Can we actually take the data in a pizza dough recipe and determine what style it is?
- If we can, then are we able to measure or adjust a recipe to be closer to a particular result?

### Pizza Styles (1 minute)

We narrowed in on the most popular styles; New York, Neapolitan, Sicillian

- Summary for each, with a picture?


### Data (2 minutes)

- Unfortunately, there is not a large dataset of labeled pizza recipes available from trusted sources (I could have gone to AllRecipes.com, but it is filled with things like "Bananas Foster Pizza") *include picture of ridiculous allrecipes recipe
- As part of these project, I built my own by finding expert recipes by real food scientists, chefs, and pizza experts. We were able to find 40 recipes across New York Style, Sicillian, and Neapolitan styles from experts, well known pizza restaurants, and other leaders in online pizza making communities.
- The best recipes are written in baker's percentages. Doughs are usually simple and only have a few ingredients, and baker's percentages expresses these ingredients in terms of relative percentages to the weight of the flour, say, 100%, 65% water. This makes it simple to scale recipes, and for us, it creates nicely normalized representations of the recipes for modeling, such that these recipes can be compared side by side
- Remember for later that these labels come from the recipes themselves, as provided by the experts - we will test that later.

### Feature Space & Centroids (5 minutes)

- We take these recipes, convert htem into the standardized format, which gives us our feature space, or "pizza space" as I like to call it. By doing this, we can now numerically measure the distance between points in pizza space, letting us understand how far a given recipe is from another.
- Image of principle component 2d space
- So we take all our recipes, and based on the label provided by the recipe author, we can plot out where the Neapolitan neighborhood is, the New York neighborhood, and the sicillian.
- Furthermore, we can calculate the exact point between each neighborhood to find the center - we call this point the style centroid
- With all this work done, we can now calculate affinity scores, which put simply, represents the distance between any recipe and a centroid. We now have the means to describe how alike a recipe is to a particular style, and we can even do this in split percentages; a recipe can be 70% Neapolitan, 10% Sicillian, and 20% New York style

### Recipe Optimization

- Now that we can measure a recipe, and we know how far it is from a centroid, we can move that recipe towards the centroid, translating that movement in pizza space to actual changes in the baker's percentages.
- But for many people, their ideal outcome isn't exactly a neapolitan pie, or exactly a Sicillian. Part of the fun of making pizza at home is customization.
- So can we specify a blend of styles, and come up with a recipe that accomodates that blend? Turns out, yes!
- We do this using a specialized optimization function that gradually moves a recipe towards a point in pizza space. The function is parameterized; it can either exactly adjust a recipe to that point, or a penalty can be enabled to punish it for making large changes (swapping out flour types, adding or removing fats and sugars, repalcing your sourdough starter with commercial yeast, so on), which will balance the adjustment and only make the most impactful changes.

### Expert Labels, Affinity Centroids, and Optimized Recipes

- We have three main elements that seem somewhat subjective; the expert lables, the affinity centroids (computed from those labels), and the adjusted recipes. How can we prove that they are based in the same signal from the data?
- To test this, we trained and ran classification models against all of them.
- We found that the expert labels are generally well aligned.
- We also compared to the affinity centroids to make sure the centroid didn't drift from the labeled styles
- We then finally took each recipe in our corpus and adjusted it towards another style, passing those resulting recipes through the classifiers again to show the adjusted recipes reliably landed in the correct style neighborhood.

### Conclusion

- So we found that expert recipes are consistent and there is real signal in the pizza dough recipes that can be predictive of their culinary style
- We found that we can compute affinity centroids and use them as targets in adjusting recipes towards a particular outcome
- And we found that we can indeed "improve" a recipe towards a particular target style, even while constrained with specific ingredients or preferences that the baker may want.
- TO make this accessible, I've also created and app that let's you experiment with this framework. It allows you to start with a recipe, or your own, and calculate it's affinity scores. You can then adjust the recipe as aggressively or conservatively as you would like, and compute the actual notional measurements you'll need.
- This concludes my capstone presentation. I hope this inspires some data driven pizza making.