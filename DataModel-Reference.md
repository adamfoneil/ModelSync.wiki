
# ModelSync.Library.Models.DataModel [DataModel.cs](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel.cs)
## Properties
- IEnumerable [Schemas](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel.cs#L19)
- IEnumerable [Tables](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel.cs#L20)
- IEnumerable [ForeignKeys](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel.cs#L21)
## Methods
- Task<DataModel> [FromSqlServerAsync](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel.cs#L23)
 (IDbConnection connection)
- DataModel [FromAssembly](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel.cs#L29)
 (Assembly assembly, [ string defaultSchema ], [ string defaultIdentityColumn ])
- DataModel [FromAssembly](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel.cs#L34)
 (string fileName, [ string defaultSchema ], [ string defaultIdentityColumn ])

# ModelSync.Library.Models.DataModel [DataModel_Compare.cs](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel_Compare.cs)
## Methods
- IEnumerable<ScriptAction> [Compare](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel_Compare.cs#L8)
 ([DataModel](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel.cs#L10) sourceModel, [DataModel](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel.cs#L10) destModel)

# ModelSync.Library.Models.DataModel [DataModel_Create.cs](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel_Create.cs)
## Methods
- Task [CreateTablesAsync](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel_Create.cs#L12)
 (IEnumerable<Type> modelTypes, IDbConnection connection, [ [SqlDialect](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Abstract/SqlDialect.cs#L18) dialect ], [ string defaultSchema ], [ string defaultIdentityColumn ])
- Task [CreateTablesAsync](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel_Create.cs#L21)
 (IEnumerable<Type> modelTypes, Func<IDbConnection> getConnection, [ [SqlDialect](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Abstract/SqlDialect.cs#L18) dialect ], [ string defaultSchema ], [ string defaultIdentityColumn ])
- Task<IEnumerable<ScriptAction>> [CreateIfNotExistsAsync](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel_Create.cs#L29)
 (IDbConnection connection, [SqlDialect](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Abstract/SqlDialect.cs#L18) dialect)

# ModelSync.Library.Models.DataModel [DataModel_Serialize.cs](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel_Serialize.cs)
## Properties
- Dictionary [TableDictionary](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel_Serialize.cs#L39)
## Methods
- DataModel [FromJsonFile](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel_Serialize.cs#L11)
 (string fileName)
- DataModel [FromJson](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel_Serialize.cs#L17)
 (string json)
- string [ToJson](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel_Serialize.cs#L22)
 ()
- void [SaveJson](https://github.com/adamosoftware/ModelSync/blob/master/ModelSync.Library/Models/DataModel_Serialize.cs#L31)
 (string fileName)
