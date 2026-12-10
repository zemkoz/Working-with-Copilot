# Příprava na workshop: Vývoj s GitHub Copilotem

## O workshopu

Vžijeme se do role vývojáře, který právě nastoupil do týmu a dostal na starost existující aplikaci **OrderManager**. Projekt není dokonalý: chybí mu dokumentace i testy a některé části zůstaly nedokončené.

S pomocí GitHub Copilotu se zorientujeme v kódu, navrhneme zlepšení a postupně přidáme novou funkcionalitu.

**Znalost C# ani .NET není podmínkou.** Workshop je určen i kolegům, kteří běžně pracují například s Javou nebo Pythonem.

## Co si připravit

- Visual Studio Code
- .NET 10 SDK
- Rozšíření **C#** a **C# Dev Kit** od Microsoftu
- Rozšíření **REST Client**
- Přístup ke GitHub Copilotu
- Projekty **AIDemoLibrary** a **OrderManager**, které poskytne organizátor

## 1. Instalace Visual Studio Code

1. Otevřete stránku [Visual Studio Code](https://code.visualstudio.com/).
2. Stáhněte a nainstalujte verzi pro svůj operační systém.
3. Po dokončení otevřete VS Code.

> Není nutné instalovat celé Visual Studio.

## 2. Instalace .NET SDK

.NET SDK obsahuje nástroje pro sestavení a spuštění .NET projektů. Je nutné nainstalovat **SDK**, nejen runtime.

1. Otevřete stránku [.NET 10 – stažení](https://dotnet.microsoft.com/download/dotnet/10.0).
2. V části **SDK** vyberte instalátor pro svůj systém.
3. Dokončete instalaci.
4. Otevřete nový terminál a ověřte instalaci:

```text
dotnet --list-sdks
```

Ve výpisu by se měla nacházet verze začínající na `10.0`.

OrderManager používá .NET 10. AIDemoLibrary cílí na .NET 8; .NET 10 SDK ho dokáže sestavit, přičemž při prvním sestavení může potřebné součásti stáhnout.

## 3. Instalace rozšíření

Ve VS Code otevřete panel **Extensions** přes ikonu na levé straně nebo zkratkou `Ctrl+Shift+X` na Windows/Linux, resp. `Cmd+Shift+X` na macOS.

Nainstalujte:

1. [**C# Dev Kit**](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit) od Microsoftu.
2. [**C#**](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp) od Microsoftu. C# Dev Kit ho zpravidla nainstaluje automaticky; ověřte, že je dostupné.
3. [**REST Client**](https://marketplace.visualstudio.com/items?itemName=humao.rest-client) od **Huachao Mao**. Umožní nám odesílat HTTP požadavky přímo z VS Code.

U C# Dev Kit se může zobrazit výzva k přihlášení účtem Microsoft nebo pracovním účtem. Ověřte si také, zda jeho použití odpovídá firemním licenčním podmínkám.

## 4. Nastavení GitHub Copilotu

1. Ve VS Code klikněte na ikonu **Copilot** nebo otevřete panel **Chat**.
2. Vyberte **Sign In** a přihlaste se účtem, který má přístup ke GitHub Copilotu.
3. Dokončete autorizaci v prohlížeči.
4. Po návratu do VS Code ověřte, že je Copilot aktivní.
5. Zkuste v chatu položit otázku:

   > Co je .NET a jaký je rozdíl mezi C# a .NET?

Pokud používáte firemní účet a přístup nefunguje, obraťte se na IT podporu nebo organizátora. Při práci s Copilotem dodržujte firemní pravidla pro sdílení zdrojového kódu a dat.

## 5. Otevření a ověření projektů

1. Uložte si oba projekty podle pokynů organizátora.
2. Ve VS Code vyberte **File → Open Folder** a otevřete složku obsahující `AIDemoLibrary` a `OrderManager`.
3. Pokud se zobrazí otázka **Workspace Trust**, potvrďte důvěru pouze tehdy, pokud projektům a jejich zdroji důvěřujete.
4. Otevřete terminál přes **Terminal → New Terminal**.
5. Ve Windows ve společné nadřazené složce spusťte:

```powershell
dotnet build .\AIDemoLibrary\AIDemoLibrary.sln
dotnet build .\OrderManager\OrderManager.sln
```

Při prvním sestavení se potřebné balíčky mohou stahovat z internetu. Úspěšné sestavení poznáte podle zprávy **Build succeeded**.

## 6. Spuštění aplikace

V terminálu ve společné nadřazené složce spusťte:

```powershell
dotnet run --project .\OrderManager\OrderManager.API --launch-profile https
```

Vývojový profil zpřístupňuje popis API na adrese:

```text
https://localhost:7198/openapi/v1.json
```

Aplikaci zastavíte kombinací `Ctrl+C` v terminálu.

> **Databáze:** OrderManager používá SQLite. Projekt obsahuje definici ukázkových dat, ale při spuštění automaticky nevytváří databázové tabulky. Inicializaci databáze si projdeme na workshopu.

## 7. Testování API pomocí REST Client

1. Spusťte aplikaci podle předchozího kroku.
2. Ve VS Code otevřete soubor [OrderManagerAPI.http](./OrderManager/OrderManager.API/OrderManagerAPI.http).
3. Nad požadavkem, který chcete vyzkoušet, klikněte na **Send Request**.
4. Odpověď včetně HTTP statusu a těla se zobrazí ve VS Code.

Soubor obsahuje příklady volání API.

Pokud se při HTTPS objeví chyba certifikátu, obraťte se na organizátora workshopu.

## Co budeme na workshopu dělat

### 1. Seznámíme se s projektem

Pomocí Copilotu prozkoumáme, k čemu aplikace slouží, jaká API obsahuje, jak spolupracují handlery, služby a databáze a jaké architektonické problémy by stálo za to řešit.

Příklad otázky:

> Vysvětli mi strukturu projektu OrderManager. Jaká API jsou implementovaná a kde se nachází jejich logika?

### 2. Zavedeme Repository Pattern

Prozkoumáme, jak odstranit přímá volání databázového kontextu z handlerů. Postupně vytvoříme repozitáře, zaregistrujeme je do dependency injection a upravíme handlery.

Entity Framework ani `DbContext` není nutné znát předem — jejich roli nám může vysvětlit Copilot.

### 3. Přidáme API pro získání produktů

S pomocí Copilotu připravíme plán a následně po malých krocích implementujeme API pro získání všech produktů. Jako příklad použijeme existující handlery pro objednávky.

### 4. Přidáme API pro vytvoření produktu

| Pole | Pravidla |
|---|---|
| `Name` | Povinné, maximálně 100 znaků |
| `Description` | Nepovinné, maximálně 300 znaků |
| `Price` | Povinné desetinné číslo, větší než 0 |

API vrátí vytvořený produkt jako `ProductDTO`. Název produktu musí být unikátní; při existujícím názvu API vrátí **HTTP 409 Conflict**.

**Bonus:** Pro nový handler připravíme jednotkové testy pomocí **xUnit** a **Moq**.

## Jak pracovat s Copilotem

- Ptejte se na vysvětlení neznámých konceptů.
- Před implementací požádejte o plán a rozdělte práci na menší kroky.
- Navržený kód a příkazy vždy zkontrolujte před přijetím nebo spuštěním.
- Průběžně sestavujte projekt a ověřujte chování aplikace.
- Copilot je asistent: za výsledné řešení odpovídá vývojář.

Podrobné zadání najdete v [prezentaci workshopu](./Working%20with%20GitHubCopilot%20-%20Time%20To%20Practice.pdf).
