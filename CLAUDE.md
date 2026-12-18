# Project rules for Claude

## What this is

URANG-Unique Random Number Generator is a small Windows Forms tool. It builds a random string of a
selectable length from a configurable set of characters, looks that string up in an Access
database, and stores it if it is not there yet. That lookup is what makes the generated values
unique. The repository is an application, it is **not** published as a NuGet package: no
`GeneratePackageOnBuild` and no push script. It ships as an Inno Setup installer that is attached to
the GitHub release of the tag, the repository itself does not contain it.

One solution `src/URANG-Unique Random Number Generator.sln` with exactly one project:

- `src/URANG-Unique Random Number Generator/URANG-Unique Random Number Generator.csproj`,
  `OutputType` `WinExe`, `UseWindowsForms`, the whole application.

There is no library project and **no test project** in this repository.

Layout inside `src/URANG-Unique Random Number Generator`:

- `Program.cs`: `Main` with `[STAThread]`, `EnableVisualStyles`, `SetCompatibleTextRenderingDefault`
  and `Application.Run(new Main())`. Nothing else.
- `Main.cs` plus `Main.Designer.cs` and `Main.resx`: the single form. The constructor builds the
  `OleDbConnection` and `OleDbCommand`, loads `Config.xml` and calls `InitializeComponent`.
  `ButtonGenerateClick` holds the entire generate loop, `InitConfiguration` and
  `CreateObjectsFromString<T>` load the configuration.
- `Config.cs`: the configuration type with `Chars` and `Density`. `Config.xml`: the shipped
  configuration, root element `Config`, copied to the output directory.
- `URANG_DB.accdb`: the Access database. One table `Keys` with the columns `ID` (autonumber) and
  `KeyName` (text), shipped empty.
- `URANG.ico`, `License.txt`: icon and license, both copied to the output.
- `GlobalUsings.cs`: all usings of the project.

`Setup` holds `URANG-Unique Random Number Generator-Setup.iss` (Inno Setup script) and
`build-setup-files.bat` (cleans `bin` and `obj`, publishes, deletes the `*.pdb`). The built
`URANG-Unique Random Number Generator-Setup.exe` lands in the same folder and is **not** tracked,
`.gitignore` keeps it out with an explicit `Setup/*.exe` next to the general `*.exe`.

Repository root: `README.md` (the only user documentation, including the config sample),
`Changelog.md`, `License.txt` (MIT), `Screenshot.JPG`, `.gitattributes` and `.gitignore`. The
`.editorconfig` sits in `src`, not in the root. There is no `Updating.md`, no `HowToUse.md` and no
`.github` folder.

## Build

```powershell
dotnet build "src/URANG-Unique Random Number Generator.sln"
```

Quote every path. Solution, project folder, project file and the built executable all contain
spaces, and the project name additionally contains a hyphen.

- Single target framework `net11.0-windows` in the project, no multi-targeting.
  `RuntimeIdentifiers` is `win-x64`, matching the ACE OLEDB provider the application talks to.
- All build properties live directly in the `.csproj`. There is **no** `Directory.Build.props` in
  this repository.
- `TreatWarningsAsErrors` is enabled, so every warning breaks the build, NuGet warnings (`NU****`)
  from restore included. A clean build reports zero warnings, keep it that way.
- `NU1803` (HTTP source usage during restore) is the one warning suppressed via `NoWarn`. Fix
  warnings instead of extending that list. `NuGetAudit` and `NuGetAuditMode=all` are on, so a
  vulnerable transitive package fails the build too.
- Versions come from GitVersion.MsBuild out of the git tags, for example `1.0.8-1` for the first
  commit after tag `1.0.7`. Never edit a version property or an assembly version by hand.
- Restore needs nuget.org. If a private feed is configured globally on the machine and answers 404
  for public packages, restore fails with `NU1301`. Then build with an explicit source:
  `dotnet build "src/URANG-Unique Random Number Generator.sln" --source https://api.nuget.org/v3/index.json`.
- There are no tests, `dotnet test` has nothing to run. A behaviour change is verified by running
  the application, generating a value and checking that the row arrived in `URANG_DB.accdb`. The
  database in `bin` is overwritten on every build (`CopyToOutputDirectory=Always`), so a check has
  to happen between the build and the next build. Never claim a run happened without running it.

## Code conventions

Follow the surrounding code, it is consistent throughout every file:

- File header comment block with `<copyright file="..." company="Hämmer Electronics">` and a
  `<summary>`, then the file-scoped namespace `URANG_Unique_Random_Number_Generator`.
- XML doc comments on every type and every member, private members included, no exceptions.
- `Nullable`, `ImplicitUsings` and `LangVersion latest` are enabled.
- New `using` directives go into `GlobalUsings.cs`, inside the existing `#pragma warning disable
  IDE0065` block, never at the top of a file. The editorconfig requires usings inside the namespace
  (`csharp_using_directive_placement=inside_namespace:warning`), which global usings cannot
  satisfy, that is what the pragma is for. Do not add other pragmas. The comment text in that block
  is German because Visual Studio generated it, leave it alone.
- Fields, properties, methods and events are always accessed with `this.` qualification
  (`dotnet_style_qualification_for_*` at severity `warning`).
- `src/.editorconfig` also enforces braces everywhere, no multiple blank lines, four spaces, CRLF,
  UTF-8, file scoped namespaces, `System` usings sorted first and `IDE0005` as warning. Analyzer
  warnings are fixed, not silenced.
- All source files are UTF-8 **without** BOM with CRLF endings. `Main.cs`, `Program.cs` and
  `Config.cs` contain `Hämmer` in the header, keep those bytes as UTF-8.
- `Main.Designer.cs` is generated code. Its control names (`numericUpDownLength`,
  `buttonGenerate`, `textBoxGenerate`, `label_Generate`, `label_Length`) do not match the section
  comments the designer wrote above them (`numericUpDown_Length`). Do not rename controls to tidy
  that up, the designer would have to be reopened for it.

## Known quirks

Do not silently "clean up" these, they are existing behaviour:

- **Access instead of a real database.** The application talks to `URANG_DB.accdb` through
  `Provider=Microsoft.ACE.OLEDB.12.0`. That provider is **not** part of .NET and not part of the
  self contained publish, the target machine needs the Microsoft Access Database Engine installed,
  in the same bitness as the application (`win-x64`). Without it the first click on Generate fails
  with a provider message box.
- **The database lives next to the executable.** `CopyToOutputDirectory=Always` overwrites the
  database in `bin` on every build, so keys generated during a test run are gone after the next
  build. The installer puts the application into `{commonpf}`, so the installed application writes
  into Program Files and needs the corresponding rights.
- **SQL by string concatenation.** `ButtonGenerateClick` pastes the generated string straight into
  `SELECT` and `INSERT`. That is why the comment in `Config.xml` forbids `'`, `\`, `<` and `>` in
  the character set. The values are self generated, the risk is a broken statement, not an
  injection from outside. Changing this to parameters would also mean the forbidden characters
  could be allowed again.
- **The generate loop blocks the UI thread.** It runs in the click handler, without a worker
  thread. For a long length and a full database the window stops repainting until it is done.
- **The give up threshold is a double.** `Math.Pow(this.config.Chars.Length, length)` overflows to
  infinity from a length of roughly 160 with the shipped character set, and `counter >= infinity`
  is never true. With such a length the loop cannot give up, but it also never collides in
  practice.
- **`Density` comes from the configuration.** `Config.xml` ships `0.55`, and the number is the
  share of the total value space that may be used before the generator gives up. Up to version
  1.0.7.0 the value was hardcoded in `Main.cs` and the configuration entry was read but ignored.
- **The uniqueness check is case insensitive.** `KeyName` carries a unique index and Access
  compares text without regard to case, so `a` and `A` are the same key. The generator draws from
  91 characters, but the database only distinguishes 64 of them, and the real value space is
  therefore much smaller than `Chars.Length` suggests. The `SELECT` runs with the same collation,
  so the application never tries to insert a duplicate, it just treats the other case as taken.
- **The configuration is optional in the wrong way.** If `Config.xml` is missing or broken,
  `InitConfiguration` shows a message box and the application continues with an empty `Chars` and
  `Density` `0`. The next click then fails inside the string generation.
- **AppVeyor badge without CI in the repository.** `README.md` links an AppVeyor build that is
  configured outside of this repository. There is no pipeline file here.
- **`src/URANG-Unique Random Number Generator.sln.DotSettings`** is tracked and holds nothing but a
  ReSharper user dictionary (`accdb`, `H_00E4mmer`, `URANG`). Leave it alone.
- **`Main.resx` is about 640 KB**, almost all of it the embedded form icon. It is not a file to
  hand edit.
- **`.gitattributes` sets `* text=auto`**, every rule of the Visual Studio template below it is
  commented out. `URANG_DB.accdb`, `Screenshot.JPG` and the setup executable are recognized as
  binary by heuristic, there is no explicit rule for them.
- **The Inno Setup script is Windows-1252 without BOM.** Its only non ASCII byte is the `ä` of
  `Hämmer Electronics`. Inno Setup 6 only reads a script as UTF-8 when a BOM is present, otherwise
  it falls back to the system code page, which happens to be Windows-1252 on this machine. An
  editor that saves the file as UTF-8 without BOM would produce `HÃ¤mmer Electronics` in the
  installer.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.8.0 (2026-08-18)** : Short description.`
3. Set `MyAppVersion` in `Setup/URANG-Unique Random Number Generator-Setup.iss` to the same four
   part version. Keep the encoding and the CRLF endings of that file.
4. Commit that.
5. Tag the commit with the plain version number, no `v` prefix (`1.0.8`, `1.0.7`, ...). The
   existing tags are lightweight tags, create new ones the same way. The tag has to exist
   **before** the installer is built, otherwise GitVersion burns a prerelease version into the
   shipped executable.
6. Run `Setup/build-setup-files.bat`, then compile the installer with
   `ISCC.exe "Setup/URANG-Unique Random Number Generator-Setup.iss"`.
7. Push the commits and the tag.
8. Create the GitHub release for that tag and attach the installer to it. Do **not** commit the
   installer. Up to version 1.0.8.0 it was committed with `git add -f`, and with the self
   contained publish that writes about 35 MB into the history per release, permanently.

There is no `gh` CLI on this machine. The token that `git push` uses works against the API, take
it from the Windows credential manager and never print it:

```powershell
$repo = 'SeppPenner/URANG-Unique-Random-Number-Generator'
$tag = '1.0.9'
$file = 'Setup/URANG-Unique Random Number Generator-Setup.exe'
$c = "protocol=https`nhost=github.com`n`n" | git credential fill
$tok = ($c | Select-String '^password=').ToString().Split('=', 2)[1]
$h = @{ Authorization = "Bearer $tok"; 'X-GitHub-Api-Version' = '2022-11-28'; 'User-Agent' = 'release' }
$body = @{ tag_name = $tag; name = $tag; body = 'See the Changelog.' } | ConvertTo-Json
$rel = Invoke-RestMethod -Method Post -Uri "https://api.github.com/repos/$repo/releases" -Headers $h -Body $body
$upload = ($rel.upload_url -replace '\{.*\}', '') + '?name=' + [uri]::EscapeDataString((Split-Path $file -Leaf))
Invoke-RestMethod -Method Post -Uri $upload -Headers $h -ContentType 'application/octet-stream' -InFile $file
```

GitHub turns the spaces of the file name into dots, the asset of release 1.0.8 is therefore called
`URANG-Unique.Random.Number.Generator-Setup.exe`.

The version in the `Changelog.md` has four parts (`1.0.8.0`), the tag has three (`1.0.8`).
GitVersion turns the tag into the assembly version, so an untagged commit produces something like
`1.0.8-1+Branch.master.Sha...`.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release versions come from tags on exact commits, an amended commit leaves its tag pointing at a
  commit that no longer exists in the branch.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project files such as `.csproj` are **always English**, regardless
  of the language used in the conversation.
- **No em dashes or en dashes** (`—`, `–`), neither in prose, commit messages, code comments nor
  documentation. Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
