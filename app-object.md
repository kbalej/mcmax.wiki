main parameters for app execution are stored in x_o 

x_o = {
* ID: "", 
* name: "",   module, eg VS
* diagrams: {
   * name: {
       * name:
       * vforms: {
          * name:,
          * table:,
          * orderBy:,
          * userOnly:,
          * masterEmpty:,
          * ignoreMaster:,
          * userReservedUpdate:,
          * userReservedDelete:,
* users: {
   * name: {
       * name: {
          * name:,
          * un:,
          * pwd:,
          * level:, architect, admin, superuser, user
          * db:,
          * accessRights: {
              * name: {
                   * name:,    form
                   * C: true/false
                   * R: true/false
                   * U: true/false
                   * D: true/false
* forms: {
   * name: {
       * name:,
       * parent:,       name
       * orderBy:,      sequence or any field /column in infoJSON
       * tablesID:,
       * tablesName:,
       * userOnly:,
       * masterEmpty:,
       * ignoreMaster:,
       * userReservedUpdate:,
       * userReservedDelete:,
       * rowspPage: 20,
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
        * parent:,   free, unverified text, defined by table structure - parentID
        * orderBy:,
        * db,  = module name, defined by table structure - masterID = module ID
        * calcFormula,  for EDIT page - automatic calculation of calculated fields/columns
        * uniqueColumns, name(s) of columns to be unique, for validation
        * dbtc,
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

 	 