First [[create a geometry|Creating a geometry]], [[create an exposure|Creating an exposure]] and [[create a material|Creating a material]] (or use one of the included ones).

Then, run the simulation:
````
bin/cdsem geometry.tri exposure.pri material0.mat material1.mat > output
````

The output can be inspected visually with the viewer:
````
cat output | bin/viewer
````
