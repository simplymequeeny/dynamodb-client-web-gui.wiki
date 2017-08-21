Welcome to the dynamodb-client-web-gui wiki!

# How to use the dynamodb-client-web-gui web application

### Assumptions
The dynamodb-client-web-gui web application is up and running.  See [README.md](https://github.com/simplymequeeny/dynamodb-client-web-gui/blob/master/README.md) on how to run the executable jar file and pre-requisites

Open up a browser then navigate to http://localhost:9100.  You should see the list of tables in the left panel and on the top right labeled red indicate which dynamodb you are using, if it is dynamodb local or aws dynamodb.  

## Fetching Data
Select the table in the dropdown list.

for AWS DynamoDB Data.  Click the 'FETCH' button to display the data of the selected table.

## Filtering and Sorting
To filter data just place the search term in the input fields located above the column headers.
To Sort just click the column header you wish to be sorted.

## To View A Record
Double click a record on the table to see its expanded form in a JSON tree format.
![](http://res.cloudinary.com/simplymequeeny/image/upload/v1488688243/figure_3_jd617x.png)

## Export data to CSV
Click the Grid menu (column header - right most) then choose Export all data as CSV or Export visible data as CSV.  

For issues/feedback/whatever, please log in the [issues](../issues) tab.

Thanks for using!