HoNic engine is a house scoring system. This works by having a coefficient value for any given characteristic.

The formula is like this:

`nice = loc*room*parking*store*floor/(price/meter)*((year/5)+1)`

You can see the usage in [MyHouse.py](https://github.com/Danial-Movahed/SOAS/blob/NewGeneration/Gui/MyHouses.py#L23)

For houses set for sale, the calculation is very straight forward.

But for houses set for rent, first we need to calculate the selling price of the house and then use that to calculate the score.

The formula is like this:

`Real_Price = ((Rent_Price_in_Tomans/30000)+Mortgage_Price_In_Millions)*7.2/1000`

This formula is based on my researches in different public websites, mostly Divar.