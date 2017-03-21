The JSON definition file is used to provide metadata about individual widgets. This includes widget title, chart type, interactions, data url, chart and styling properties etc. Currently this JSON file needs to exist under _polyview/client/data_ folder.<br /> <br />

Below is the sample JSON tempalte that creates 4 individual widgets. In the below example the first widget drives the remaining 3 widgets.

```
{
	"dashboards": [{
		"dashboardTitle": "Audit Log Dashboard",
		"widgets": [{
			"id": "1111",
			"title": "Frequency Of the Report",
			"type": "table",
			"data": "http://10.173.147.1:8002/WsEcl/submit/query/roxie/alfrescofrequencyvalues/json",
			"chartOptions": {
				"width": "35%",
				"height": "50%"
			},
			"interactions": {
				"targetWidget_ID": ["1112", "1113", "1114"],
				"update_field": "timeperiod"
			},
			"fields": [{
				"endpointValue": "timeperiod",
				"type": "string",
				"label": "TimePeriod"
			}, {
				"endpointValue": "rowid",
				"type": "number",
				"label": "ID"
			}]
		}, {
			"id": "1112",
			"title": "Report By Action",
			"type": "table",
			"data": "http://10.173.147.1:8002/WsEcl/submit/query/roxie/alfrescoreportbyaction/json",
			"chartOptions": {
				"width": "100%",
				"height": "100%",
				"showRowNumber": true
			},
			"inputParameter": {
				"timeperiod": ""
			},
			"fields": [{
				"endpointValue": "action",
				"type": "string",
				"label": "Action"
			}, {
				"endpointValue": "txncount",
				"type": "number",
				"label": "Transaction Count"
			}]
		}, {
			"id": "1113",
			"title": "Report By SiteName",
			"type": "column",
			"data": "http://10.173.147.1:8002/WsEcl/submit/query/roxie/alfrescoreportbysitename/json",
			"fields": [{
				"endpointValue": "site_id",
				"type": "string",
				"label": "Site ID"
			}, {
				"endpointValue": "txncount",
				"type": "number",
				"label": "Transaction Count"
			}],
			"inputParameter": {
				"timeperiod": ""
			},
			"chartOptions": {
				"legend": {
					"position": "top"
				},
				"hAxis": {
					"title": "Site Id",
					"titleTextStyle": {
						"fontSize": 14,
						"color": "#053061",
						"bold": true,
						"italic": false
					}
				},
				"vAxis": {
					"title": "Transaction Count",
					"titleTextStyle": {
						"fontSize": 14,
						"color": "#053061",
						"bold": true,
						"italic": false
					}
				}
			}
		}, {
			"id": "1114",
			"title": "Report By User",
			"type": "pie",
			"data": "http://10.173.147.1:8002/WsEcl/submit/query/roxie/alfrescoreportbyuser/json",
			"chartOptions": {
				"is3D": true
			},
			"fields": [{
				"endpointValue": "user",
				"type": "string",
				"label": "User"
			}, {
				"endpointValue": "txncount",
				"type": "number",
				"label": "Transaction Count"
			}],
			"inputParameter": {
				"timeperiod": ""
			}
		}]
	}]
}

```

## JSON property definition

#### dashboards <br/> 
Array of Dashboards. A dashboard will contain multiple widgets <br/> 

#### dashboardTitle  <br/>
Dashboard title. Currently not being used <br/>

#### widgets <br/>
Array of widgets in a dashboard <br />

#### id<br/>
Widget ID. Currently the user has to specify a unique id for a widget. In future release this will be changed to be application generated.<br/>

#### title<br/> 
Widget title <br/>

#### type<br/>
Google chart type. This resembles the type property in google-chart polymer component. Please refer https://www.webcomponents.org/element/GoogleWebComponents/google-chart/google-chart for more details. <br/>
Currently supported charts in polyview are:<br/>
* Geo
* Column
* Pie
* Line
* Table

#### data <br/>
This is the ROXIE JSON REST URL. You can form this url by:<br/>
1. Enter the Roxie cluster. 
2. Click on the ROXIE query. 
3. Click on the 'Links' button.   
4. Select the JSON REST URL Link. Prefix this with the ROXIE cluster domain and IP.<br/>

e.g. If I have the following values:<br/>
_Roxie Cluster domain_: 10.0.0.1<br/>
_Port_: 8002<br/>
_JSON REST URL_: /WsEcl/submit/query/roxie/alfrescoreportbyuser/json<br/>
Then my final data url will be:
```
10.0.0.1:8002/WsEcl/submit/query/roxie/alfrescoreportbyuser/json
```

#### chartOptions <br/>
This is a JSON object which resembles the option property in google-chart polymer component. Any chart customizations must be specified in this Object. Please refer https://www.webcomponents.org/element/GoogleWebComponents/google-chart/google-chart for more details.<br/>

#### fields <br/>
Array of JSON objects which denotes the fields that will be used for x-axis and y-axis. The first object in the array denotes the x-axis and the second is the y-axis<br/>

e.g. The fields array looks like:<br/>
```
"fields": [
            { "endpointValue": "timeperiod", "type": "string", "label": "TimePeriod"},
            { "endpointValue": "rowid", "type": "number", "label": "ID"}
          ]
```
*endpointValue*: This refers to the actual row value defined in the roxie url. This is case-sensitive.<br/>
*type*: Refers to Google Charts data type. The values allowed are: string, number, Boolean.<br/>
*label*: This is the label value you want to see in the chart.<br/>

#### interactions
JSON object specifying the interactions definition.<br/>

e.g.
``` 
"interactions": {
                  "targetWidget_ID": ["1112", "1113", "1114"],
		  "update_field": "timeperiod"
                }
```	  

#### targetWidget_ID
This is an array of id that refers to the widget ids that will be updated.<br/>
*update_field*: This is the value that will be passed on to the target widget roxie query.<br/>
*inputParameter*: If this field is present in the JSON definition then this widget will be updated by another widget as a part of interactions definition. <br/>
e.g. In the below example, “timeperiod” value will be passed when the click event occurs.<br/>
```
"inputParameter": { "timeperiod": ""}
```
 