# Settings
Reversio can parse one or more settings file at a time; each settings file can contain one or more _jobs_. A job contains a sequence of _steps_, and the steps are grouped in _flows_.
Each file is processed in order, and each job/step is processed in the order it appears in the file.

The root of a settings file looks like this:
```
{
  "Jobs": [
    {
      "Provider": "System.Data.SqlClient",
      "ConnectionString": "",
      "Steps": [
            ...
      ]
    },
    {
      "Provider": "System.Data.SqlClient",
      "ConnectionString": "",
      "Steps": [
            ...
      ]
    },
    ...
}
```
* The _Provider_ is fixed, as Reversio currently supports only Sql Server as source
* The _ConnectionString_ is used by the job to access its source: a job can access one and only one source

There are four types of step: _Load_, _PocoGenerate_, _PocoWrite_, and _DbContext_.

## Order of execution
Steps in a job must comply with the following ordering rule:
```
((Load)+ PocoGenerate PocoWrite)+ DbContext*
```
You can _Load_ entities from the source multiple times (assuming that each time you load different entities), then you can _PocoGenerate_ them. This sequence is called _flow_. When you generate the POCOs, the flow is _closed_ and you can't load more entities in it until a _PocoWrite_ is executed. After that, you can create a new flow as as a sequence of Load(s)-PocoGenerate-PocoWrite. 
All POCOs generated in each flow will feed the resulting DbContext. The _DbContext_ step is always to be executed last.
If you want to generate multiple DbContexts, you must generate each in a separated job.

### Example step schemas:
* In most cases you just need the four steps in sequence: `Load PocoGenerate PocoWrite DbContext`
* If you want to generate your POCOs from different schemas to different folders, each schema becomes a separate flow: `Load1 PocoGenerate1 PocoWrite1 Load2 PocoGenerate2 PocoWrite2 DbContext`
* Applying different filter policies to different schemas or different entity types (e.g. Tables vs Views): `LoadTables LoadViews PocoGenerate PocoWrite DbContext`

## Load
The load step must be executed first in a flow. It is the only step that actually interacts with the database and reads tables, views, constraints, and indices.

```json
{
  "StepType": "Load",
  "EntityTypes": [ "Table", "View" ],
  "Schemas": [ "dbo" ],
  "Exclude": {
    "ExcludeExact": [],
    "ExcludeRegex": []
  }
}
```
* _EntityTypes_ (mandatory): which entity to load; currently only `Table` and `View` are supported
* _Schemas_: list of schemas to read; if nothing is specified, no filter will be applied and all schemas will be read
* _ExcludeExact_: Will exclude objects with a name matching exactly the specified blacklist; the name can be in the form `TableName` or `Schema.TableName`
* _ExcludeRegex_: Will exclude every object that matches at least one of the specified blacklist regexes

## PocoGenerate
This step generates the POCOs but does not write them out as files yet.
```json
{
  "StepType": "PocoGenerate",
  "Namespace": "MyProject.Model",
  "ClassAccessModifier": "public",
  "ClassPartial": true,
  "VirtualNavigationProperties": false,
  "Usings": [],
  "Extends": [],
  "ClassNameReplace": [
    {
      "Regex": "",
      "ReplaceWith": ""
    },
  ],
  "ClassNameForcePascalCase": true,
  "PropertyNameReplace": [
    {
      "Regex": "_",
      "ReplaceWith": ""
    }
  ],
  "PropertyNameForcePascalCase": true,
  "PropertyNullableIfDefaultAndNotPk": false
}
```
* _Namespace_ (mandatory): The namespace to assign to each POCO contained in the current flow
* _ClassAccessModifier_: can be blank, `private`, `internal`, or `public`
* _ClassPartial_: POCOs will be generated as partial classes, to allow for custom code injection
* _VirtualNavigationProperties_: All navigation properties will have the `virtual` keyword
* _Usings_: additional namespaces to be added in the `using` section
* _Extends_: all POCOs will extend/implement the specified class/interfaces
* _ClassNameReplace_: A list of custom policies to format class names by replacing/removing parts based on a regex matching
* _ClassNameForcePascalCase_: Reversio will try to convert a class name to PascalCase where possible; this happens after the regex-based replaces
* _PropertyNameReplace_: Same as _ClassNameReplace_, but applies to property names
* _PropertyNameForcePascalCase_: Same as _ClassNameForcePascalCase_, but applies to property names
* _PropertyNullableIfDefaultAndNotPk_: If a column is nullable but has a default value, the corresponding property will be market as `Nullable` where applicable

## PocoWrite
This step writes the POCOs generated in the previous step to an output folder.
```json
{
  "StepType": "PocoWrite",
  "OutputPath": "./Model",
  "CleanFolder": true,
  "Exclude": {
    "ExcludeExact": [],
    "ExcludeRegex": []
  }
}
```
* _OutputPath_ (mandatory): Where to store the POCOs; must be a folder
* _CleanFolder_: If `true`, every .cs file.cs in the output path will be deleted prior to execution; this prevents old, unused files to be carried over when a table gets renamed or deleted
* _Exclude_: Follows the same rules described for the Load step, but it's applied on POCOs: excluded POCOs won't be written in the output folder but will still appear on the DbContext; use this if you want a custom class to be used in the DbContext but you don't want Reversio to generate/overwrite an omonym; _rules are applied to Table names, not POCO names_

## DbContext
This step writes the DbContext.
```json
{
  "StepType": "DbContext",
  "OutputPath": "./Model/MyDbContext.cs",
  "Namespace": "MyProject.Model",
  "ClassName": "MyDbContext",
  "Extends": [ "DbContext" ],
  "IncludeIndices": true
}
```
* _OutputPath_ (mandatory): Must be a file path and not a folder
* _Namespace_ (mandatory): The namespace to assign to the DbContext class
* _ClassName_ (mandatory): DbContext class name
* _Extends_: the DbContext will extend/implement the specified class/interfaces (e.g. `DbContext`, `IdentityContext`, etc.)
* _IncludeIndices_: indices will be used where applicable in the form of `HasIndex()` calls
