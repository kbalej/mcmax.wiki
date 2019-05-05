main parameters for app execution are stored in x_o 

x_o = {
* dbs: {moduleID:{name:""}} lookup module name per ID - for all modules in app
* ID: "", 
* name: "",   module, eg VS
* transportSchedular: true/false, 
* projectSchedular: true/false, 
* productionSchedular: true/false 
* forms: {
   * name: {
       * ID:,   in forms table
       * name:,
       * description:,   menu display
       * parentID:,       
       * orderBy:,      sequence or any field /column in infoJSON
       * tablesID:,
       * tablesName:,
       * rowspPage: 20,
       * detachSubLevel:,
       * filterForm:, free text, sql where condition
       * userOnly:, see only rows for current user, uid = current user
       * masterEmpty:, see orphaned rows only, with empy masterID
       * ignoreMaster:,
       * userReservedUpdate:,
       * userReservedDelete:,
       * startupForm:,
       * startWithSearch: true or false, init sets SEARCH, not LIST (by default)
       * subForms: [], auto
       * fieldsJSON, auto
       * fieldsDate, auto
       * fieldsAuto, auto
       * fieldsCheckbox, auto
       * fieldsMap, auto
       * fieldsLookup, auto
       * fieldsTotal, auto
       *  pages: {
             * name: {
                * name:,          type + description
                * type:,          SEARCH, LIST, EDIT, VIEW, TREE, MAP
                * description:,
                * inlineEDIT,  true, for LIST
                * graph: true, button after +, LIST
                * image: field, for CAROUSEL, LIST
                * copyTotal: from-field to-field, button after +, LIST
                * saveCode: true, button after +, TREE - for KB_functions
                * fields: {
                     * name:{   column name with labelComplement for search
                         * name:, 
                         * readOnly:, 
                         * columnsID:,
                         * labelComplement:,    SEARCH
                         * comparisonType:,     SEARCH
                         * validation:"fieldError" or "",  class style, auto
* tables {
    * ID : {
        * name:,
        * orderBy:,
        * parentID:, 0, 1, n (for shared subtables)
        * masterID = modulesID, 
        * db, module name 
        * calcFormula,  for EDIT page - automatic calculation of calculated fields/columns
        * uniqueColumns, name(s) of columns to be unique, for validation
        * dbtc, date when db table created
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
       * totalNumber; true, in LIST, DOC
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
       * collection: [],
       * tree: [],
       * tree1: [],   filtered
       * load: function  
       * select : function (id) 

 	 