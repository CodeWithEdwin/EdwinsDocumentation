<< [Home](https://codewithedwin.github.io/EdwinsDocumentation/)

# UpdateNuGetPackages.ps1
Een script dat alle nuget packages update in alle csproj bestanden. Er wordt geupdate naar de nieuwste versie of de versie gespecificeerd in: UpdateNuGetPackages.json.
Script:
```
param(
    [string]$Path = "..\",
    [string]$ConfigFile = ".\UpdateNuGetPackages.json"
)

Write-Host "TreatWarningsAsErrors uitschakelen in *.props" -ForegroundColor Cyan

# Alle .props-bestanden zoeken, inclusief submappen
$files = Get-ChildItem -LiteralPath $Path -Filter "*.props" -Recurse -File

$changedFiles = 0

foreach ($file in $files) {

    $content = [System.IO.File]::ReadAllText($file.FullName)

    # Alleen true vervangen door false
    $pattern = '(<TreatWarningsAsErrors>\s*)true(\s*</TreatWarningsAsErrors>)'

    $newContent = [regex]::Replace(
        $content,
        $pattern,
        '${1}false${2}',
        [System.Text.RegularExpressions.RegexOptions]::IgnoreCase
    )

    if ($content -eq $newContent) {
        continue
    }

    [System.IO.File]::WriteAllText(
        $file.FullName,
        $newContent
    )

    Write-Host "Bijgewerkt: $($file.FullName)" -ForegroundColor Cyan
    $changedFiles++

}

Write-Host "`nTreatWarningsAsErrors uitgeschakeld in $changedFiles bestanden" -ForegroundColor Green

# Configuratie laden
$packageVersions = @{}

if (Test-Path -LiteralPath $ConfigFile) {
    $config = Get-Content -LiteralPath $ConfigFile -Raw |
        ConvertFrom-Json

    foreach ($property in $config.packages.PSObject.Properties) {
        $packageVersions[$property.Name] = [string]$property.Value
    }
}

# Alle csproj-bestanden zoeken, inclusief submappen
$projects = @(
    Get-ChildItem -LiteralPath $Path -Filter "*.csproj" -Recurse -File
)

$updates = @()

foreach ($project in $projects) {

    Write-Host "Controleren: $($project.FullName)" -ForegroundColor Cyan

    # Nieuwste beschikbare versies ophalen
	# Zowel stdout als stderr opvangen
	$output = & dotnet list $project.FullName package --outdated --format json 2>&1

	$exitCode = $LASTEXITCODE

	if ($exitCode -ne 0) {
		Write-Warning "NuGet-controle mislukt: $($project.FullName)"
		Write-Warning "ExitCode: $exitCode"

		foreach ($line in $output) {
			Write-Host $line -ForegroundColor Red
		}

		continue
	}

	$json = $output | Out-String

    $result = $json | ConvertFrom-Json

    $latestVersions = @{}

    foreach ($p in $result.projects) {
        foreach ($framework in $p.frameworks) {
            foreach ($package in $framework.topLevelPackages) {
                if ($package.latestVersion) {
                    $latestVersions[$package.id] = $package.latestVersion
                }
            }
        }
    }

    # CSProj inlezen
    [xml]$xml = Get-Content -LiteralPath $project.FullName -Raw

    $references = $xml.SelectNodes(
        "//*[local-name()='PackageReference']"
    )

    foreach ($reference in $references) {

        $packageName = $reference.GetAttribute("Include")

        if (-not $packageName) {
            continue
        }

        # Huidige versie ophalen
        $currentVersion = $reference.GetAttribute("Version")

        $versionNode = $reference.SelectSingleNode(
            "*[local-name()='Version']"
        )

        if (-not $currentVersion -and $versionNode) {
            $currentVersion = $versionNode.InnerText
        }

        if (-not $currentVersion) {
            continue
        }

        # Gewenste versie bepalen
        $targetVersion = $null

        if (
            $packageVersions.ContainsKey($packageName) -and
            $packageVersions[$packageName] -ne "latest"
        ) {
            $targetVersion = $packageVersions[$packageName]
        }
        elseif ($latestVersions.ContainsKey($packageName)) {
            $targetVersion = $latestVersions[$packageName]
        }

        if (-not $targetVersion) {
            continue
        }

        if ($currentVersion -eq $targetVersion) {
            continue
        }

        $updates += [PSCustomObject]@{
            Project        = $project.FullName
            Package        = $packageName
            CurrentVersion = $currentVersion
            TargetVersion  = $targetVersion
        }
    }
}

# Overzicht tonen
if ($updates.Count -eq 0) {
    Write-Host "Geen NuGet-updates gevonden." -ForegroundColor Green
	pause
    return
}

Write-Host "`nBeschikbare wijzigingen:" -ForegroundColor Yellow

$updates |
    Sort-Object Project, Package |
    Format-Table -AutoSize


# CSProj-bestanden aanpassen
foreach ($projectGroup in ($updates | Group-Object Project)) {

    $projectPath = $projectGroup.Name
	
    Write-Host "`nBijwerken: $projectPath" -ForegroundColor Cyan
	
    [xml]$xml = Get-Content -LiteralPath $projectPath -Raw

    $references = $xml.SelectNodes(
        "//*[local-name()='PackageReference']"
    )

    foreach ($updateItem in $projectGroup.Group) {

        foreach ($reference in $references) {

            if ($reference.GetAttribute("Include") -ne $updateItem.Package) {
                continue
            }

            if ($reference.HasAttribute("Version")) {

                $reference.SetAttribute(
                    "Version",
                    $updateItem.TargetVersion
                )
            }
            else {

                $versionNode = $reference.SelectSingleNode(
                    "*[local-name()='Version']"
                )

                if ($versionNode) {
                    $versionNode.InnerText = $updateItem.TargetVersion
                }
            }

            Write-Host (
                "Updated: {0} {1} -> {2}" -f
                $updateItem.Package,
                $updateItem.CurrentVersion,
                $updateItem.TargetVersion
            ) -ForegroundColor Green
        }
    }

    $xml.Save($projectPath)

    Write-Host "Opgeslagen: $projectPath" -ForegroundColor Cyan
}

Write-Host "`nAlle NuGet-updates verwerkt." -ForegroundColor Green

pause
```


De inhoud van ziet UpdateNuGetPackages.json er zo uit:
```
{
  "packages": {
     "<PackageNaam1>": "<PackageVersie>",
     "<PackageNaam2>": "<PackageVersie>"
  }
}
```