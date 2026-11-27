# Two example runs

These concise illustrative runs show how changing the editable `FOR` block preserves the requested 28-row layout. They are examples for the assignment, not nutrition guidance.

## Run 1 — baseline FOR block

Age 35; lightly active; Chennai, hot season; no allergies; dislikes bitter gourd; one adult; about 30 minutes for weekday cooking.

| Day | Meal | Dish | Portion |
|---|---|---|---|
| Monday | Breakfast | Idli with sambar | 2 idli; 1 cup sambar |
| Monday | Lunch | Rice, keerai kootu, beans poriyal | 1 cup cooked rice; 1 small bowl kootu; 1/2 cup poriyal |
| Monday | Snack | Guava | 1 medium |
| Monday | Dinner | Vegetable dosa with tomato chutney | 2 medium dosa; 2 tbsp chutney |
| Tuesday | Breakfast | Ven pongal with sambar | 1 cup pongal; 1/2 cup sambar |
| Tuesday | Lunch | Lemon rice with chana sundal and cucumber | 1 cup rice; 1/2 cup sundal; 1/2 cup cucumber |
| Tuesday | Snack | Buttermilk | 1 glass (about 200 ml) |
| Tuesday | Dinner | Adai with avial | 2 medium adai; 1 small bowl avial |
| Wednesday | Breakfast | Ragi dosa with sambar | 2 medium dosa; 3/4 cup sambar |
| Wednesday | Lunch | Rice, sambar, cabbage poriyal | 1 cup cooked rice; 1 cup sambar; 1/2 cup poriyal |
| Wednesday | Snack | Papaya | 1 cup, diced |
| Wednesday | Dinner | Idiyappam with vegetable kurma | 2 nests; 3/4 cup kurma |
| Thursday | Breakfast | Vegetable upma with curd | 1 cup upma; 1/2 cup curd |
| Thursday | Lunch | Curd rice with carrot-beans poriyal | 1 cup curd rice; 1/2 cup poriyal |
| Thursday | Snack | Roasted peanuts | 2 tbsp |
| Thursday | Dinner | Pesarattu with ginger chutney | 2 medium pesarattu; 2 tbsp chutney |
| Friday | Breakfast | Puttu with kadala curry | 1 medium puttu; 3/4 cup curry |
| Friday | Lunch | Rice, rasam, pumpkin kootu | 1 cup cooked rice; 1 cup rasam; 3/4 cup kootu |
| Friday | Snack | Orange | 1 medium |
| Friday | Dinner | Oats and vegetable uthappam with sambar | 2 small uthappam; 1/2 cup sambar |
| Saturday | Breakfast | Set dosa with sambar | 2 small dosa; 3/4 cup sambar |
| Saturday | Lunch | Bisibelebath with cucumber raita | 1 1/4 cups; 1/2 cup raita |
| Saturday | Snack | Sundal | 1/2 cup |
| Saturday | Dinner | Appam with vegetable stew | 2 appam; 3/4 cup stew |
| Sunday | Breakfast | Idli with vegetable sambar | 2 idli; 1 cup sambar |
| Sunday | Lunch | Rice, avial, paruppu rasam | 1 cup cooked rice; 3/4 cup avial; 1 cup rasam |
| Sunday | Snack | Watermelon | 1 cup, diced |
| Sunday | Dinner | Chapati with vegetable kurma | 2 medium chapati; 3/4 cup kurma |

## Run 2 — changed FOR block only

Age 52; moderately active; Coimbatore, cool season; peanut allergy; dislikes curd; one adult; about 30 minutes for weekday cooking. The constraints and format remain the same; peanuts and curd are avoided.

| Day | Meal | Dish | Portion |
|---|---|---|---|
| Monday | Breakfast | Idli with sambar | 2 idli; 1 cup sambar |
| Monday | Lunch | Rice, avial, moong dal | 1 cup cooked rice; 3/4 cup avial; 1/2 cup dal |
| Monday | Snack | Apple | 1 medium |
| Monday | Dinner | Ragi dosa with tomato chutney | 2 medium dosa; 2 tbsp chutney |
| Tuesday | Breakfast | Vegetable semiya upma | 1 cup |
| Tuesday | Lunch | Kambu sadam with keerai kootu | 1 cup cooked millet; 3/4 cup kootu |
| Tuesday | Snack | Roasted gram | 1/4 cup |
| Tuesday | Dinner | Adai with vegetable sambar | 2 medium adai; 3/4 cup sambar |
| Wednesday | Breakfast | Pesarattu with ginger chutney | 2 medium; 2 tbsp chutney |
| Wednesday | Lunch | Rice, arachuvitta sambar, carrot poriyal | 1 cup cooked rice; 1 cup sambar; 1/2 cup poriyal |
| Wednesday | Snack | Guava | 1 medium |
| Wednesday | Dinner | Vegetable uthappam with sambar | 2 small; 3/4 cup sambar |
| Thursday | Breakfast | Ven pongal with sambar | 1 cup pongal; 1/2 cup sambar |
| Thursday | Lunch | Lemon rice with green gram sundal | 1 cup rice; 1/2 cup sundal |
| Thursday | Snack | Buttermilk | 1 glass (about 200 ml) |
| Thursday | Dinner | Idiyappam with vegetable kurma | 2 nests; 3/4 cup kurma |
| Friday | Breakfast | Ragi idli with sambar | 3 small idli; 3/4 cup sambar |
| Friday | Lunch | Rice, pumpkin kootu, cabbage poriyal | 1 cup cooked rice; 3/4 cup kootu; 1/2 cup poriyal |
| Friday | Snack | Orange | 1 medium |
| Friday | Dinner | Chapati with chana masala | 2 medium; 3/4 cup masala |
| Saturday | Breakfast | Appam with vegetable stew | 2 appam; 3/4 cup stew |
| Saturday | Lunch | Vegetable biryani with cucumber salad | 1 1/4 cups; 1/2 cup salad |
| Saturday | Snack | Steamed sundal (no peanut garnish) | 1/2 cup |
| Saturday | Dinner | Dosa with mixed vegetable sambar | 2 medium; 1 cup sambar |
| Sunday | Breakfast | Puttu with kadala curry | 1 medium puttu; 3/4 cup curry |
| Sunday | Lunch | Rice, keerai masiyal, rasam | 1 cup cooked rice; 3/4 cup masiyal; 1 cup rasam |
| Sunday | Snack | Papaya | 1 cup, diced |
| Sunday | Dinner | Vegetable oats dosa with chutney | 2 medium; 2 tbsp chutney |

## What changed after the first draft

I added an editable context block for location, season, cooking time, household size, allergies, and dislikes so the model has less room to guess. I also fixed the table to 28 rows in a defined day-and-meal order and clarified household portions. The second run changes only that block; its peanut allergy and curd dislike are reflected while the output structure stays stable.
