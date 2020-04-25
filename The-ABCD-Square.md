Introduction

Its so much fun to explore a new city. The food culture, the local travel places, coffee shops and much more. Although some of us generally don't have a lot of time to explore a city, especially when we are on a business trip or meeting a friend/date for one day, it would be nice if we could get a recommendation for a hotel which is in least proximity to our places of interest. This would vastly reduce our travel time around the spots and let us have more time with our loved ones. 

Lets say, Jim is on a business trip for one day in Toronto, Canada. He has to attend to his work whole day and only find time for exploring neighborhood in the evening. Jim likes a good brunch, a great coffee and prefers to unwind over a glass of wine and a fancy dinner. If he randomly books a hotel/Inn without searching for nearby brunches, coffee or bars, he could spend a lot of time in traffic moving from one part of the neighborhood to another. Which is a not great idea. 


If we could recommend a hotel to Jim before he arrives in Toronto which is very close to all- a great breakfast place, a coffee shop and a Bar cum dinner spot, it would be so much better as he wouldn't have to waste time in traffic. The idea here is to filter out a hotel which is the least far from this cluster- which has All- Brunch-Coffee-Dinner (A-B-C-D). 

This could be done by leveraging foursquare API to call for nearest coffee shops, breakfast places and dinner places within the minimum radius and then plotting it on a folium map along with the hotel we selected. 

Then we can introduce a function which can calculate the total distance one needs to cover around the neighborhood for getting dinner, coffee and brunch. Finally we can use the min () function to see which has the least walking distance, and that is our choice of hotel. 