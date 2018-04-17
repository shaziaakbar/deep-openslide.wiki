# About 
The deep-openslide library has been designed to provide short snippets of code to process digital pathology slides when training deep neural networks. One of the bottlenecks with existing approaches is the ability to load and extract patches from digital slides quickly and efficiently. Here, we use the openslide library to achieve this and provide some functions to a) extract patches given specific locations, b) process digital slides to find tissue locations and c) extract patches on-the-fly in a custom-made minibatch function.

## Links
Instructions about how to install openslide is provided on the website: [http://openslide.org/](http://openslide.org/)
Note: the library has not bee tested for Windows users yet