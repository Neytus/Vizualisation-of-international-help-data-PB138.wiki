# Vizualisation of International Help Data 

## Project Goal 

Creation of a web application to visualize World Bank International Assistance data (http://www.iatiregistry.org/publisher/worldbank) and UNDP (http://www.iatiregistry.org/publisher/undp). To show country-by-country assistance in the appropriate way (absolute and per capita), comparison of assistance from two organizations, filtering by years.

## Development description

The project has been developed in the following stages:
1. In order to start, it was necessary to analyze the aforementioned web pages and the relevant data content in XML files. 
As a part of the project's backend, which has been written in C#, methods to download the webpage links and the necessary following data have been created. 
2. In the next step, backend was expanded to parse and merge csv files, which contained geographical data about all the countries - population, numerical codes, alphabetic codes. As a result, a single xml file containing country data has been generated. An XML schema to validate the file has also been created. 
3. Finalizing the backend, methods for data extraction from the downloaded xml files (UNDP and World Bank transactions) have been developed. The results are all merged into a single xml file, which is then converted into the json format, which has been utilized by the frontend. 
4. Frontend of the project application (using HTML, CSS, JavaScript, D3.js libraries and jQuery) has been developed. As a result, a webpage is generated which visualizes all the gathered and sorted data. It allows the user to select a specific country and a year and then offers a comparison between the 2 international organisations.  

## Techologies used:
* Backend - C#, HTML Agility pack, csv files, XPath, Xml, Xml Schema, Microsoft Visual Studio
* Frontend - HTML, CSS, JavaScript, D3.js libraries, jQuery, Json data format, NetBeans IDE

## Team:
* Juraj Bielik
    * team leader
    * XML developer
* Lukáš Dolniak
    * backend developer - C#
* Lukáš Kakos
    * frontend developer - JavaScript
* Dominik Mlynka
    * XML developer 


