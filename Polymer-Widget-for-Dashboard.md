Below is a definition of a custom polymer component for creating dashboard. The main component **poly-widget** has 2 other components *poly-header* and *poly-chart*.<br/>
**poly-header** component renders the header for the widget<br/>
**poly-widget** component renders the google-chart and is responsible for handling the call to ROXIE services.<br/>

All custom elements can be found in **polyview/client/src/elements** directory

### poly-widget.html
```
<link rel="import" href="poly-chart.html">
<link rel="import" href="poly-header.html">

<dom-module id="poly-widget">
	<template>
		<style>
			.widgetHolderDiv {
				width: 100%;
				height: 100%;
			}

		</style>
		<div class="widgetHolderDiv">
			<poly-header title={{title}}></poly-header>
			<poly-chart id={{id}}
				    type={{type}}
	               		    url={{url}}
	               		    options={{options}}
	               		    fields={{fields}}
	               		    inputparams={{inputparams}}>
	    	        </poly-chart>
    	       </div>
	</template>
	<script type="text/javascript">
		Polymer({
			is: "poly-widget",
			properties: {
				id: String,
				title: String,
				url: String,
				type: String,
				options: Object,
				fields: Array,
				inputparams: String
			}
		});
	</script>
</dom-module>
```

### Component Structure

[[images/dashboard_components.png]]