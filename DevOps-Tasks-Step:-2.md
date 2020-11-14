# Deploy to test environment
### Requirements: 

* IIS feature with .Net Framework

* Imported SSL certificates

* Installed SQL Server Express

* Set new environment variable


## Create deployment group
Create (Deployment Groups) -> register agent -> targets

## Setup first release

Configuration handling:

#### Global Setting:

globalSetting.json

globalSetting.<env>.json

Environment Variables

PS_ExecutionEnvironment

PS_GlobalSettingFile

**NET Framework**: web.config / app.config

**.NET Core**: appSetting.json

#### Configuration Transformation
"Db": "Server=#{DbServer}#;Database=#{DbName}#"

DbName = dbTodo

DbServer = .\SQLEXPRESS

.Net Framework app

IIS deployment tasks

Add .Net Core

Add WCF

Add Build Artifact
Add Test Environment
Remove Agent Phase


## Triggering
CI - при изменении кода
Scheduled
Build Completion

