# Build Process with VSTS(ASTS)
### Get sources (master)

Phase 1 (run on agent)

- Добавляем шаг NuGet Tool Installer (4.3.0 -> change version to 4.7.0 из раздела Tool)

- Затем, NuGet (раздел Package) - NuGet Restore (use packages from VSTS/TFS feed вставить название и в Destination directory указать путь, напр. bin\pkg

- Далее, NPM (указать Working Folder с package.json) - напр.web/FlogView

- И наконец, Bower (указать bower.json)

Далее добавляем шаг **Build**

- Visual Studio Build (выбираем в качестве Solution *.sln файл)

В качестве MSBuild Arguments указываем

``` /p:DeployOnBuild=true /p:WebPublishMethod=Package /p:PackageAsSingleFile=true /p:PackageLocation="$(build.artifactstagingdirectory)"```

Далее доюавляем шаг **Utility**

- Publish Build Artifacts (параметры подставляются автоматически)


Можно добавить шаг **Copy Files** с указанием: 

Source Folder: ```$(Build.SourcesDirectory)\svc```

Contents: ```\bin\**\*```

Target Folder: ```$(build.artifactstagingditrctory)\svc```

Далее еще один шаг: **Publish Build Artifacts**



