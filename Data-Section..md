Data Section 

Data used here-  

* Postal codes and borough names data
* Latitude and longitude data for each neighborhood

For finding out the ABCD cluster and the hotels, we use the Toronto postal code data from Wikipedia page. The table consists of Postal codes, name of each borough and neighborhood of Toronto, Canada. We clean the data, remove the rows with unassigned borough, and put the same borough to neighborhood with no name- for the sake of clustering points here. We can scrape the html page using Python's Beautiful Soup and get the table into a data frame. 

Alternatively, we can fetch the data directly to a Pandas data frame using - pd.read_html('wiki page here'). This directly fetches all rows and columns of page into a proper data frame. 

Data looks something like this- (Example)
Postal code     Neighborhood Name        Borough name

And then from geocoder, we get the latitude and longitude date for the city and the neighborhoods. We can find the latitude and longitude of places using foursquare too, but here we use geocoder. As a course material, we were offered a Toronto latitude and longitude data as a readily available file, we make use of that here. 

After feeding the file into a data frame, we concatenate the two data frames- postal codes and latitude and longitude. But before that we sort our postal codes data frame so that we have a same aligned column of postal codes common in both the data frames. 

Final data example looks like this- 

Postal Code     Neighborhood name      Borough Name       Latitude          Longitude
M17             Marbel hill            Scarborough        43.773            79.332
