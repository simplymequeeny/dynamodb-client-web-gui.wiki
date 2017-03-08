Welcome to the dynamodb-client-web-gui wiki!

# How to use the dynamodb-client-web-gui web application

### Assumptions
The dynamodb-client-web-gui web application is up and running.  See [README.md](https://github.com/simplymequeeny/dynamodb-client-web-gui/blob/master/README.md) on how to run the executable jar file and pre-requisites

Open up a browser then navigate to http://localhost:9100.  You should see the list of tables in the left panel and on the top right labeled red indicate which dynamodb you are using, if it is dynamodb local or aws dynamodb.  

## Fetching Data
### in DynamoDB Local
The first table on the table list is automatically selected, and the items are displayed on the right side panel 
![](http://res.cloudinary.com/simplymequeeny/image/upload/v1488965388/Figure_1_op4slw.png)
__Items from selected table are automatically fetched.__

### in AWS DynamoDB
The first table on the table list is automatically selected as well, but the items are not.  You need to manually fetch the items by clicking the Green button on the top right corner.
![](http://res.cloudinary.com/simplymequeeny/image/upload/v1488965388/Figure_2_uxs8sr.png)
After clicking the said button, items are displayed.
![](http://res.cloudinary.com/simplymequeeny/image/upload/v1488965388/Figure_3_xa4kiq.png)

## Filtering and Sorting
To filter data just place the search term in the input fields located above the column headers.
To Sort just click the column header you wish to be sorted.

## To View A Record
Double click a record on the table to see its expanded form in a JSON tree format.
![](http://res.cloudinary.com/simplymequeeny/image/upload/v1488688243/figure_3_jd617x.png)

For issues/feedback/whatever, please log in the [issues](../issues) tab.

Thanks for using!