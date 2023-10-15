# Background of the research
As an urban planner (도시계획과공학과) student I have a particular interest in investigating public open spaces and parks. For this given assignment I have done a research on the parks in Busan city, South Korea and done georeferencing of one of the most famous attractions of Busan - Haeundae Beach. 
 
# Part 1. 
For the first part of the assignment, I got the spreadsheet file (xls. )titled "도시공원 내 놀이시설 현황" from the official portal "공공데이터포털" (Busan Open Data Portal). `Refer to data.busan.go.kr/apiSet/detail.nm`. This file includes all the necessary information such as the ******list of parks, locations, coordinate points (x,y)****** etc. for the accomplishment of the task (refer to the pic. below)

 
![image](https://github.com/nurdaulettor/wiki/assets/144208561/3a4e88d7-464f-4dad-866b-a309d5c5a37a)

![image](https://github.com/nurdaulettor/wiki/assets/144208561/196f9a18-f054-45ae-a893-8b1634ce8101)


The field to be joined is ****"location" ("주소")**** and the joining was executed through the online analytical tool "[X-Ray Map (gCRM 및 GIS 분석 도구)]> (http://www.biz-gis.com/XRayMap/)". (See the pic.below)
![image](https://github.com/nurdaulettor/wiki/assets/144208561/1a171747-ea60-4474-96fa-4a140ce56c01)
> After the implementation of the program we get all the park locations on the map (See the red dots on the map below).> 
![image](https://github.com/nurdaulettor/wiki/assets/144208561/1de3955f-c9d0-4be7-bf07-51afc222a706)

> To upload the .csv file the file is supposed to be converted into ".xlsx" file and applied as an additional layer with the existing "Open Street Map" plugin in QGIS. (Refer to the photo depicted below). > 
![image](https://github.com/nurdaulettor/wiki/assets/144208561/83e367b8-b943-4d2f-9c2a-5a1e373105fd)

****Note: the park locations that were marked as red dots in X-Map now shown as green dots in QGIS. ****

This is the end of the Part 1 of the assignment.

# Part 2.

For the second part of the assignment we are supposed to get a shapefile for any area in Korea. I chose a shapefile for the whole Busan city. The shape file is from the official website of "National Spatial Infrastructure Portal" http://data.nsdi.go.kr/dataset/15147 titled "LSMD CONT UD801 26 202310". The area is depicted in photos below in gradient-purple color.
![image](https://github.com/nurdaulettor/wiki/assets/144208561/8bca88f3-f8d8-4908-b35e-938b2bcd351e)
> ![image](https://github.com/nurdaulettor/wiki/assets/144208561/6153899c-36f9-42d4-8b45-ba54194b48df)> 
> ![image](https://github.com/nurdaulettor/wiki/assets/144208561/c28c01e3-bb91-49a8-8bd7-e188a762d442)> 

# Part 3

The third part of the assignment is about performing georeferencing operation. 
The detailed steps for performing the operation are described below. 
First, I got a map of the Haeundae Beach Area from the Internet. Haeundae Beach is one of the most visited attractions of Busan. The image format is in .jpg

Refer to the picture below.

![image](https://github.com/nurdaulettor/wiki/assets/144208561/31c95c34-ca1c-4594-87df-66f475ef2296)

The Haeundae Beach area is depicted in the picture below.

![image](https://github.com/nurdaulettor/wiki/assets/144208561/da73edb3-d05b-42cd-b51b-37ddf3b8fd23)

To perform georeferencing 6 CGS points were identified both on the picture and QGIS map, that are dotted in red. I chose the critical edge points that are supposed to give more precise matching of the coordinates on both maps. See the photo below.

![image](https://github.com/nurdaulettor/wiki/assets/144208561/9c12410a-eabf-4196-903e-8167c938d909)

The transformation settings are presented below:

![image](https://github.com/nurdaulettor/wiki/assets/144208561/2f26dd5a-3fa3-4c01-9b5d-aa5c8a243c48)


The final result of the georeferencing operation is shown in the photo below:

![image](https://github.com/nurdaulettor/wiki/assets/144208561/ffe5b067-6b54-47bb-b104-0e1b325cff4b)

To see the matching areas with map, I've changed the transparency of the layer to 60% as shown below: 
![image](https://github.com/nurdaulettor/wiki/assets/144208561/a25d8ed0-3531-43fe-91ae-85a4092e6e78)


 







