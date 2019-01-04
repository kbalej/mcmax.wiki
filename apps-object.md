   $scope.x_o = {
         name: "KB",
         forms: {
             <form1>: {
                   name: "",
                   parent: "",            -- name
                   orderBy: "",          -- name or sequence
                   tablesID: "",
                   tablesName: "",
                   rowspPage: 20,
                   search: true or false, !x_o.forms[x_form].search    ng-hide()
                   subForms: [],
                   fieldsJSON,
                   fieldsDate,
                   fieldsCheckbox,
                   fieldsMap,
                   fieldsLookup,
                   pages: {
                        <name>: {
                             name: "",     <type> + <description>
                             type: "",       SEARCH, LIST, EDIT, VIEW
                             description: "",
                             calcFormula: ""                                                           if calculated fields/columns
                             fields: {
                                  <name>:{                                                                 column name with labelComplement for search
	                           columnsID:"<columnsID>",
	                           validation:"fieldError" or "",                            class style, system defined property
	                           labelComplement:"<labelComplement>",    for search
	                           comparisonType:"<comparisonType">          for search
	       ...
          tables {
               ID : {
                    name: "",
                    parent: "",
                    orderBy: "",
                    columns []           IDs
                    },
               ...
          columns: {
               ID : {                                                                      
                     name: "name",
                      label: "Name",
		placeholder: "";
	           title:"",
		fieldType:"",
	           required :"",
	           pattern :"",
	           hideIf: "",
	           excluded: "",
	           default:"",
	           calcNumber: false,
	           autoNumber: false,
	           min: 9,
	           max: 9, 
	           fractionSize:9,
	           rows:9,
	           multiple:true,
	           source:"",
	           lookup:"",
	           masterLookup:"",
	           lookupFields:"",              collectionJsonField    xElementJsonField, n pairs, -> completeLookupField
	           modelPath:"",
	           specific:""
	      }

	      lookups: {           dynamic
	            columns: {
	                name: "columns",
	                masterLookup: "tables",   // level 2 only
	                masterID: null,           // level 2 only
	                masterName: null,         // level 2 only
	                getParameters: "columns|name|sequence|",
	                collection: [{}],
	                load: function () {
	                    if (typeof this.masterID !== "undefined" && this.masterID !== null) {
	                            $http.get($scope.apiEndpoint + '/api/X/' + this.getParameters + this.masterID.substring(vl, vl + 37)).then
	                                (function (response) {
	                                    $scope.x_o.lookups["columns"].collection = JSON.parse(response.data);
	                                }, function (err) {
	                                    $scope.x_o.lookups.columns.collection = [{}];
	                                });
	                   } else {
	                        $scope.x_o.lookups.columns.collection = [{}];
                   }