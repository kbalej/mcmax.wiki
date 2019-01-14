main parameters for app execution are stored in x_o 

x_o = {
* name: "",   module, eg VS
* forms: {
   * name: {
       * name:,
       * parent:,       name
       * orderBy:,      sequence or any field /column in infoJSON
       * tablesID:,
       * tablesName:,
       * rowspPage: 20,
       * search: true or false, !x_o.forms[x_form].search    ng-hide()
       * htmlDoc:, doc specific template
       * htmlPrint:, print list specific template
       * htmlChart:, chart specific template
       * subForms: [],
       * fieldsJSON,
       * fieldsDate,
       * fieldsAuto,
       * fieldsCheckbox,
       * fieldsMap,
       * fieldsLookup,
       *  pages: {
             * name: {
                * name:,          type + description
                * type:,          SEARCH, LIST, EDIT, VIEW
                * description:,
                * calcFormula:    if calculated fields/columns
                * x:, eg date, LISTgraph
                * xMonthPerYear: true, LISTgraph
                * y:, eg cost, LISTgraph, 
                * image: field, LISTcarousel,
                * inlineEdit: false, LIST,
                * fields: {
                     * name:{   column name with labelComplement for search
                         * name:, 
                         * columnsID:,
                         * validation:"fieldError" or "",  class style, system defined property
                         * labelComplement:,    for search
                         * comparisonType:      for search
* tables {
    * ID : {
        * name:,
        * parent:,
        * orderBy:,
        * columns []  IDs
        * },
* columns: {
    * ID : {                                                                      
       * name:,
       * label:,
       * placeholder:;
       * title:,
       * fieldType:,
       * required :,
       * pattern :,
       * hideIf:,
       * excluded:,
       * default:,
       * calcNumber: false,
       * autoNumber: false,
       * min: 9,
       * max: 9, 
       * fractionSize:9,
       * rows:9,
       * multiple:true,
       * source:,
       * lookup:,
       * masterLookup:,
       * lookupFields:, collectionJsonField xElementJsonField n pairs -> completeLookupField
       * modelPath:,
       * specific:
* lookups: { dynamic
    * name: {
       * name: "columns",
       * masterLookup: "tables", level 2 only
       * masterID:, level 2 only
       * masterName:, level 2 only
       * getParameters:,
       * collection: [{}],
       * load: function () 
 	 