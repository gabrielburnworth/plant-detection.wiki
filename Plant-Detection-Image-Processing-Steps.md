## Original image
Import an image with plants and weeds on a soil background.
![soil_image](https://cloud.githubusercontent.com/assets/12681652/22633217/55c185ec-ebd4-11e6-990e-5b57924aad75.jpg)

## Blur
Blur image to simplify and reduce noise.
![blurred](https://cloud.githubusercontent.com/assets/12681652/22633189/36930600-ebd4-11e6-8f89-487df2e535fc.jpg)

## Select green regions
Select only the green regions based on the green color range input.
![masked2](https://cloud.githubusercontent.com/assets/12681652/22633193/36985cd6-ebd4-11e6-9939-15b6021cffaa.jpg)  
_(Color regions shown are from the original unprocessed image.)_

## Transform
Erode and dilate boundaries of selected areas to reduce noise and combine parts of the same plant.
![morphed2](https://cloud.githubusercontent.com/assets/12681652/22633196/36a4fb6c-ebd4-11e6-81bc-417bb7f53fe1.jpg)  
_(Color regions shown are from the original unprocessed image.)_

## Mark
Mark each plant's center with a circle the size of the plant and show the selected plant's boundary.
![coordinates_found](https://cloud.githubusercontent.com/assets/12681652/22633194/369b7d3a-ebd4-11e6-8825-54d828a1c83b.jpg)  
_(Background shown is the original unprocessed image.)_

## Coordinate conversion
If coordinate conversion is performed, convert locations of plants to coordinates and compare against the locations of known plants. Known plants are shown with green circles, the identified plant that matches the known plant is shown with a blue circle, and other plants are shown with a red circle. The coordinate grid is overlain with the center of the image and the UTM.
![marked](https://cloud.githubusercontent.com/assets/12681652/22633191/3696aa58-ebd4-11e6-8a3a-cc000ef0df6f.jpg)  
_(Background shown is the original unprocessed image.)_

For details on the calibration required for coordinate conversion, see [Camera Coordinate Calibration Overview](camera-coordinate-calibration-overview).
