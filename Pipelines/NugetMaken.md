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

De huidige versie uit de NuGet cache verwijderen:
```
# Clear cache
- task: PowerShell@2
  displayName: 'Clear cache'
  inputs:
    targetType: inline
    script: |
        $localNuGetCache = $(dotnet nuget locals global-packages -l) -replace 'global-packages: ', ''
        $packagePath = "$localNuGetCache\tip.kogegevenskoo.client\0.0.0-local"
        if (Test-Path $packagePath) {
            Write-Host "Package cache verwijderen"
            Remove-Item $packagePath -Recurse -Force
        } else {
            Write-Host "Package cache niet beschikbaar"
        }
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


# Project

Om nu hetzelfde te doen maar dan lokaal in visual studio kun je een powershell script maken die uitgevoerd wordt bij `dotnet restore [Project]`.
In de project file zet je zoiets:
```
<Target Name="BuildAndRestore" BeforeTargets="Restore">
	<Exec Command="powershell.exe -ExecutionPolicy Bypass -File &quot;$(ProjectDir)[ScriptPath]&quot; &quot;$(ProjectPath)&quot;" />
</Target>
```

dan maak je het volgende script:
```
param(
    [string]$ProjectPath
)

# Bepaal de Git folder door het path te nemen voor de map test of dev:
$gitPath = $ProjectPath -replace '\\(test|dev)\\.*$', ''

#path waar de nuget packages gepublished worden
$packagesNuGetPath = "$gitPath\[PackageSourceMap]"

# Lokale cache folder van nuget packages
$localNuGetCache = $(dotnet nuget locals global-packages -l) -replace 'global-packages: ', ''

Write-Host "************************"
Write-Host "-- Start PreBuild.ps1 --"

Write-Host "**** Build [Solution].slnx ****"
Write-Host "------------------------"
cd "$gitPath\[solutionMap]"
dotnet build **.slnx -c Release
if ($LASTEXITCODE -ne 0) {
	Write-Error "Build [Solution].slnx mislukt!"
	exit 1
}
Write-Host "------------------------"
Write-Host "**** Maak nuget Package ****"
Write-Host "------------------------"
cd "$gitPath\[ProjectMap]"
dotnet pack -c Release -o $packagesNuGetPath --version=0.0.0-local
if ($LASTEXITCODE -ne 0) {
	Write-Error "Aanmaken nuget Package mislukt!"
	exit 1
}
Write-Host "------------------------"

Write-Host "**** Cache verwijderen van Package versie 0.0.0-local ****"
Write-Host "------------------------"
$packagePath = "$localNuGetCache\[PackageName]\0.0.0-local"

if (Test-Path $packagePath) {
	Write-Host "Package cache verwijderen"
    Remove-Item $packagePath -Recurse -Force
} else {
	Write-Host "Package cache niet beschikbaar"
}
Write-Host "------------------------"

Write-Host "**** Voeg nuget source LocalFeed toe ****"
Write-Host "------------------------"
dotnet nuget add source $packagesNuGetPath --name LocalFeed
if ($LASTEXITCODE -ne 0) {
	Write-Error "Toevoegen nuget source LocalFeed mislukt!"
	exit 1
}
Write-Host "------------------------"

Write-Host "**** Verwijder Package ****"
Write-Host "------------------------"
dotnet remove "$ProjectPath" package [PackageName]
Write-Host "------------------------"

Write-Host "**** Voeg Package toe ****"
Write-Host "------------------------"
dotnet add "$ProjectPath" package  [PackageName] --version 0.0.0-local
if ($LASTEXITCODE -ne 0) {
	Write-Error "Toevoegen van Package is mislukt!"
	exit 1
}
Write-Host "------------------------"

# Let op: deze nuget source moet altijd verwijderd worden
Write-Host "**** Nuget source LocalFeed verwijderen ****"
Write-Host "------------------------"
dotnet nuget remove source LocalFeed
if ($LASTEXITCODE -ne 0) {
	Write-Error "Verwijderen van NuGet source 'LocalFeed' is mislukt!"
	exit 1
}
Write-Host "------------------------"

Write-Host "-- EINDE PreBuild.ps1 --"
Write-Host "************************"
```