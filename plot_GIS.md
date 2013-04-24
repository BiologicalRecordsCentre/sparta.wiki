This function provides a useful tool for plotting GIS data using the world and country maps provided within the package, or your own shapefiles loaded via readShapePoly() in the package [maptools](http://cran.r-project.org/web/packages/maptools/index.html).

There is a **map of the world** included in the sparta package, originally sourced from [Natural Earth](http://www.naturalearthdata.com/). To plot this map try the following:
    
    > # Load sparta
    > library(sparta)    >
    >
    > #Load the map
    > data(world)
    > 
    > #Plot the map
    > plot_GIS(world, main = "World Map", grid.div = 10)

![Example 1](http://i1286.photobucket.com/albums/a619/BRCsparta/example1_zpsfa0e1e85.jpeg)

Here we have selected to map the world shape file, giving our plot the title 'World Map', and have set our grid line intervals to 10.

Tip: If you are using R studio run the following code at the start of your session to get maps to appear in a new window '

Next we can plot the same map but this time specify the region we want to plot using xlim and ylim and change the colour of sea and land to something more appropriate:

    > plot_GIS(world, main = "World Map", grid.div = 10, xlim = c(-10,20), ylim = c(30,60),
               fill.col = "lightgreen", bg.col = "lightblue")

![Example 2](http://i1286.photobucket.com/albums/a619/BRCsparta/example2_zps174da5d9.jpeg)

Building on the previous example, here we change the colour of the grid lines and their scale, and add some axis labels:

    > plot_GIS(world, main = "World Map", grid.div = 5, grid.col = 'black', xlab = 'Longitude',
               ylab = 'Latitude', xlim = c(-10,20), ylim = c(30,60), fill.col = "lightgreen",
               bg.col = "lightblue")

![Example 3](http://i1286.photobucket.com/albums/a619/BRCsparta/example3_zps959ab622.jpeg)

We may wish to create a much simpler plot than this. For example, below we create a plot with no labels, axes or grid:

    > plot_GIS(world, xlab="", ylab="", show.axis = FALSE, show.grid = FALSE, fill.col = "lightgreen",
               no.margin = TRUE, xlim = c(-20,55), ylim = c(-40,40))

![Example 4](http://i1286.photobucket.com/albums/a619/BRCsparta/example4_zpsf6d9f685.jpeg)

So far we have been defining our plot area using latitude and longitude. We can instead use the name of countries, or a list of names:

    > countries<-c('England','Wales','Scotland','Ireland','N. Ireland')
    > # To see a list of all names available type 'world$name'
    > plot_GIS(countries, main="UK Capital Cities", show.grid = FALSE,fill.col = "lightgreen", bg.col ="lightblue")

![Example 5](http://i1286.photobucket.com/albums/a619/BRCsparta/example5_zps9ab895e5.jpeg)

There are a couple of issues with this map. First the axis tick marks are at odd values because of the limits of our x- and y-axes. Also because there is an island out to the far left that we are not interested in our map is wider than we would like. We can ask the plot to round the axis ticks and axis limits to the nearest grid division by using the grid.div and round.grid arguements. To correct for the westerly island that is distorting our map we can manually set the x-axis limits using xlim.  

    > plot_GIS(countries, main="UK Capital Cities", show.grid = FALSE,fill.col = "lightgreen",
               bg.col = "lightblue", grid.div=1, round.grid=TRUE, xlim=c(-11,2))

![Example 6](http://i1286.photobucket.com/albums/a619/BRCsparta/example6_zpsd7c3357b.jpeg)

We are starting to get more towards what we're after now. However, what if we didn't want the boundary lines of England, Scotland and Northern Ireland? Simple, all we do is add the argument, *dissolve = TRUE*:

    > plot_GIS(countries, main="UK Capital Cities", show.grid = FALSE,fill.col = "lightgreen",
               bg.col = "lightblue", grid.div=1, round.grid=TRUE, xlim=c(-11,2), dissolve = TRUE)

![Example 7](http://i1286.photobucket.com/albums/a619/BRCsparta/example7_zps53a37d52.jpeg)

Now we are happy with how the map looks we can add points and text. To do this we simply use the *points()* and *text()* arguments you may be familiar with from other plotting functions in R. Here we add the names of capital cities: 


    > plot_GIS(countries, main="UK Capital Cities", show.grid = FALSE,fill.col = "lightgreen",
               bg.col = "lightblue", grid.div=1, round.grid=TRUE, xlim=c(-11,2), dissolve = TRUE)
    >
    > city.x.coordinates = c(0.1062, -3.2200, -3.1771, -6.2661, -5.9167)
    > city.y.coordinates = c(51.5171, 55.9500, 51.4780, 53.3428, 54.6000)
    > points(city.x.coordinates,city.y.coordinates,pch=16, col="red")
    > text(city.x.coordinates[1:2], city.y.coordinates[1:2], labels = c("London", "Edinburgh"), col="black", pos=1)
    > text(city.x.coordinates[3], city.y.coordinates[3], labels = "Cardiff", col="black", pos=3)
    > text(city.x.coordinates[4:5], city.y.coordinates[4:5], labels = c("Dublin", "Belfast"), col="black", pos=2)

![Example 8](http://i1286.photobucket.com/albums/a619/BRCsparta/example8_zps1810d83d.jpeg)

Earlier on we used the round.grid argument to ensure that the axis tick marks, as well as the axis limits were at sensible points. When round.grid is set to TRUE, the plotting function uses the value in grid.div (which defaults to 1) as the figure to round to. To make this clear, look at the following example. In this scenario we define an area to plot using xlim and ylim but tell the function to round to the nearest ten. You can see on the final plot the area we defined using xlim and ylim, shown as a dashed red rectangle.  The function has then rounded the tick marks and axis ranges to the nearest 10.

    > plot_GIS(world, main = "This is Sparta!", xlim=c(15,25), ylim = c(33,43), grid.div = 10,
               fill.col = "lightgreen", bg.col = "lightblue", round.grid=TRUE)
    > rect(15,33,25,43, border ="red", lty=2)
    > points(x = 22.4303, y = 37.0765, col="red", pch=16, cex = 1.7)
    > text(x = 22.4303, y = 37.0765, labels = "Sparta", pos = 2, cex = 1.5)

![Example 9](http://i1286.photobucket.com/albums/a619/BRCsparta/example9_zps5c7ac39b.jpeg)

Time for a biological example. Here we are going to make use of a great function called 'rgbif' which gets data straight from [GBIF](http://www.gbif.org/) (Global Biodiversity Information Facility). If you don't have this install it (to install it we first need a package called devtools, the same package you used to install sparta):

    > # install devtools if you don't have it already
    > # install.packages("devtools")
    > library(devtools)
    > install_github('rgbif', 'ropensci')
    > library(rgbif)

With the rgbif package installed we can then download data for a given species. Here we download the records for *Falco subbuteo* (Eurasian Hobby), from the Netherlands. This may take a minute to download.

    > spp<-occurrencelist(scientificname="Falco subbuteo", coordinatestatus = TRUE, originisocountrycode="NL", maxresults=100)

Now that we have our data we can plot a map of the Netherlands and add the records we just downloaded:

    > plot_GIS("Netherlands", round.grid = TRUE, xlab = "Long", ylab = "Lat", main = "Falco subbuteo", grid.div = 0.5)
    > points(spp$decimalLongitude, spp$decimalLatitude, pch = 16, col = "blue4", cex = 0.8)

![Example 10](http://i1286.photobucket.com/albums/a619/BRCsparta/example10_zps228498a0.jpeg)