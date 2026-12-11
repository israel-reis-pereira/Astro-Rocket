
$Project = "C:\Users\Micro\Documents\projetos_teste\Astro-Rocket"
$Docs = "C:\Users\Micro\Documents\projetos_teste\Astro-Rocket\docs"
$Output = Join-Path $Docs "estrutura-projeto.txt"

# Criar a pasta docs caso não exista
New-Item -ItemType Directory -Path $Docs -Force | Out-Null

# Pastas que devem ser ignoradas
$IgnoredFolders = @(
    "node_modules",
    ".git",
    ".astro",
    "dist",
    "build",
    "coverage",
    ".vercel",
    ".netlify"
)

# Gerar a listagem
Get-ChildItem -LiteralPath $Project -Recurse -Force -File |
    Where-Object {
        $RelativePath = $_.FullName.Substring($Project.Length).TrimStart('\')
        $Parts = $RelativePath -split '\\'

        -not ($Parts | Where-Object {
            $_ -in $IgnoredFolders
        })
    } |
    Select-Object -ExpandProperty FullName |
    Sort-Object |
    Set-Content -LiteralPath $Output -Encoding UTF8

Write-Host "Arquivo criado com sucesso!" -ForegroundColor Green
Write-Host $Output -ForegroundColor Cyan

---
# Restaurar o arquivo empresas.json
Copy-Item `
  "src\data\empresas.backup.json" `
  "src\data\empresas.json" `
  -Force