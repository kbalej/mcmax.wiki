main parameters for app execution are stored in x_o 

x_o = {
* name: "",   module, eg VS
* diagrams: {
   * name: {
       * name:
       * vforms: {
          * name:,
          * tablesName:,
          * firstPage:,
          * userOnly: true/false,,
          * masterEmpty: true/false
* diagrams: {
   * name: {
       * name:
       * vforms: {
          * name:,
          * tablesName:,
          * firstPage:,
          * userOnly: true/false,,
          * masterEmpty: true/false
* users: {
          * name: {
                * name:
*               * un,
*               * pwd,
*               * level:, architect, admin, superuser, user
*               * db:,    module
*               * access: {
*                    * form: {
*                         * form,
*                         * C: true/false          
*                         * R: true/false          
*                         * U: true/false          
*                         * D: true/false          
* forms: {
   * name: {
       * name:,
       * parent:,       name
       * orderBy:,      sequence or any field /column in infoJSON
       * tablesID:,
       * tablesName:,
       * rowspPage: 20,
       * search: true or false, show SEARCH button when LIST
       * startWithSearch: true or false, init sets SEARCH, not LIST (by default)
       * myOnly: true or false, see only rows for current user, uid = current user  
       * masterIDempty: true or false, -> see orphaned rows only, with empy masterID 
       * subForms: [], auto
       * fieldsJSON, auto
       * fieldsDate, auto
       * fieldsAuto, auto
       * fieldsCheckbox, auto
       * fieldsMap, auto
       * fieldsLookup, auto
       *  pages: {
             * name: {
                * name:,          type + description
                * type:,          SEARCH, LIST, TREE, EDIT, VIEW
                * description:,
                * print: true,
                * export: true,
                * calcFormula: calculated fields/columns, EDIT
                * inlineEdit: false, LIST,
                * chart: true,
                * image: field, CAROUSEL,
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
        * id, module name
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

 	 