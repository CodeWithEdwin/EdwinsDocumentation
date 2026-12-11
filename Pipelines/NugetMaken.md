<< [Home](https://codewithedwin.github.io/EdwinsDocumentation/)

# Algemeen
In sommige gevallen heb je een project die gebruik maakt van een NuGet package.
Als de code voor dat package in dezelfde repository zit als het project dat hem gebruikt, wil je niet 2x een PR open moeten zetten om de totale wijziging te doen.
Als het nuget package gewijzigd is, moet je deze eerst als nuget publiceren voordat je deze kunt gebruiken. Dus heb je 2x een PR nodig voor 1 wijziging.

Nu kunnen we dat oplossen door in de pipeline een nuget package te maken.
Dit package in een lokale nuget feed te zetten met een specifiek versienummer en dan in het project de nuget versie te vervangen.

Dat gaat als volgt.

Het builden van de solution:
```
- task: DotNetCoreCLI@2
  displayName: 'Build Package'
  inputs:
    command: build
    projects: '$(Build.SourcesDirectory)/**.slnx'
    arguments: '--configuration Release'
```

Het package maken met versie 0.0.0-local:
```
- task: DotNetCoreCLI@2
  displayName: 'Pack Package'
  inputs:
    command: custom
    custom: pack
    projects: '$(Build.SourcesDirectory)/**.csproj'
    arguments: >
      --configuration Release
      --output $(Build.SourcesDirectory)/[PackageSourceMap]
      --version=0.0.0-local
```

Een tijdelijke feed toevoegen:
```
# Voeg tijdelijke feed toe
- task: PowerShell@2
  displayName: 'Add LocalFeed'
  inputs:
    targetType: inline
    script: |
      dotnet nuget add source `
        "$(Build.SourcesDirectory)/[PackageSourceMap]" `
        --name LocalFeed
```

In het project de nieuwe zojuist gemaakte nuget gebruiken:
```
# Verwijder bestaande package referentie
- task: PowerShell@2
  displayName: 'Remove PackageName'
  inputs:
    targetType: inline
    script: |
      dotnet remove "[Project].csproj" package [PackageName]

# Voeg package opnieuw toe
- task: PowerShell@2
  displayName: '${{ parameters.ProjectName }}: Add [PackageName]'
  inputs:
    targetType: inline
    script: |
      dotnet add "[Project].csproj package [PackageName] --version 0.0.0-local
```

Je moet altijd de nuget feed weer verwijderen:
```
# altijd de nuget source verwijderen
# andere pipelines kunnen er last van hebben als hij blijft bestaan
# dat komt omdat de map waar de nuget source naar verwijst verwijderd wordt door de agent maar de nuget source zelf blijft bestaan
# daardoor kunnen de andere pipelines deze melding krijgen: error NU1301: The local source 'h:\b\1\315\s\local-feed' doesn't exist.
# Wat betekent dat deze altijd op de DefaultPipeline moet draaien om te zorgen dat andere pipelines geen fouten krijgen.
- task: PowerShell@2
  displayName: 'Remove LocalFeed'
  condition: always()
  inputs:
    targetType: 'inline'
    script: |
      dotnet nuget remove source LocalFeed
      if ($LASTEXITCODE -ne 0) {
        Write-Host "NuGet source LocalFeed is al verwijderd"
      }
      exit 0
```