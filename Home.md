### Welcome to the topmovers wiki! The purpose of this wiki is to document functionality of this tool to help with maintaining and improving it. 

***

# High Level Overview: 
_Subject to change as the feature set evolves_

This tool allows you to download data on the Top Market Movers for a given day to an excel spreadsheet for further analysis. 

source of data: WSJ Market Data Center


# How it Works: 

### Inputs:
1. URL: http://www.wsj.com/mdc/public/page/2_3021-gaincomp-gainer-20180122.html
2. Date Range: MM-DD-YYYY
3. Table Class Name: mdcTable (this is the name of the html table class the contains the relevant data) 

### Process: 
The **myPage** class is used to pull, manipulate and write data from the website to the excel spreadsheet. 

![Class Card](https://imgur.com/a/zpMA0) https://imgur.com/a/zpMA0

![Class Process](https://imgur.com/a/X8M2W) https://imgur.com/a/X8M2W
