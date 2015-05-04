#Glossary

####Study: 
The overarching data structure for a given collection of MRI scans.  Contains multiple groups of images. 

####Group: 
The data structure for one scan. Contains multiple slices. 

####Slices: 
The data structure for one 2D plane through the heart. Think of the heart like a loaf of bread, each slice creates a plane through whole loaf. Slices contain multiple time frames

####Time Frame: 
The instant an image is taken. A scan is taken over multiple seconds, so each slice has multiple time frames throughout the exposure. So as the heart beats, images are taken at the same spot (slice) but the heart is moving, so each image is different. 

####Systole (ES): 
When the heart is at the end of the contraction, beginning the filling stage.

####End Diastole (ED): 
When the heart is at the end of the filling, beginning the contraction stage.

####Contour: 
A smooth curve fit around a given part of the heart.
