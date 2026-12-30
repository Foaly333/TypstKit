# TypstKit

Nativer Typst-Compiler (Rust via UniFFI) und Editor-UI als wiederverwendbares Swift-Paket für **iOS 26+ und macOS 26+**.

Kein Server-Roundtrip, kein WebView: Typst-Quelltext wird direkt auf dem Gerät zu PDF oder SVG kompiliert.

## Features

- **Native Kompilierung** zu PDF und/oder SVG über eine in Rust geschriebene, per UniFFI angebundene Typst-Engine
- **Fertige Editor-UI** mit Split-View, Syntax-Highlighting und Live-Vorschau
- **Ruhige PDF-Vorschau** (iOS, ab 0.6.1): Ein neuer Kompilierstand nimmt dem Editor nicht den Fokus (die Tastatur bleibt offen); bei gleichem Seitenformat bleiben Zoom, Seite und Lage erhalten; ändert sich die Größe der Vorschau bei gezoomter Seite, bleibt der sichtbare Ausschnitt in der Mitte; das erste Dokument bzw. die ersten Seiten werden passend skaliert
- **Automatische Package-Auflösung**: `#import`-Direktiven werden erkannt, aus der offiziellen Typst-Registry geladen und lokal gecacht (inklusive transitiver Abhängigkeiten)
- **Bildauflösung** für lokale Dateien, iCloud-Container und Web-URLs, direkt aus dem Quelltext heraus — Pfade werden sowohl direkt in `image("…")` erkannt als auch über eine `#let`-Zuweisung, wie sie `TypstDocumentImporter` erzeugt
- **Base64-Bilder auslagern**: `TypstAssetKit` ersetzt eingebettete Base64-Blöcke streamend durch Referenzen auf einen inhaltsadressierten Bild-Store und bettet sie beim Export wieder ein (siehe [ASSET-MIGRATION.md](ASSET-MIGRATION.md))
- **Eingebettete Standardschriften** (Libertinus Serif, New Computer Modern/NCM Math, DejaVu Sans Mono) — Math-Modus und SVG-Export funktionieren ohne jede Font-Konfiguration
- **Dependency Injection** an allen relevanten Stellen, damit sich das Paket ohne Änderungen am Kern in unterschiedliche Apps einbetten lässt

## Typst-Version

| TypstKit | Typst-Engine (Rust-Crates) |
|---|---|
| ab 0.7.0 | **0.15.1** — dieselbe Version wie die Typst-CLI 0.15.1 |
| 0.1.0 – 0.6.2 | 0.13 |

Beim Wechsel 0.13 → 0.15 sind u. a. entfallen: `path` (→ `curve`), `pattern` (→ `tiling`),
`pdf.embed` (→ `pdf.attach`) und die Funktionen `json.decode`, `yaml.decode`, `toml.decode`,
`csv.decode`, `cbor.decode`, `xml.decode`, `image.decode` (stattdessen `bytes` an die
Hauptfunktion geben). Dateipfade dürfen keine Backslashes mehr enthalten; Paket- und
Bilddateien mit solchen Pfaden (oder mit `..`, das aus der Wurzel führt) übergeht die Engine.
PDFs werden standardmäßig getaggt (`PdfOptions::default()`, wie die CLI); die
Swift-Schnittstelle ist unverändert. Vollständige Liste: Typst-Changelogs
[0.14.0](https://typst.app/docs/changelog/0.14.0/) und [0.15.0](https://typst.app/docs/changelog/0.15.0/).

## Symboldatei (dSYM), ab 0.7.1

Das Slice für iPhone und iPad (`ios-arm64`) enthält die Symboldatei
`TypstNative.framework.dSYM`. Xcode übernimmt sie beim Archivieren, damit Absturzberichte
Funktionen und Zeilen der Rust-Bibliothek nennen. Die ausgelieferte Bibliothek bleibt
gestrippt und praktisch gleich groß. Simulator und macOS haben keine Symboldatei, weil jede
das Repository um rund 56 MB vergrößert.

## Produkte

| Produkt | Inhalt | Plattformen |
|---|---|---|
| `TypstAssetKit` | `TypstAssetStore`, `TypstDocumentImporter`, `TypstDocumentExporter`, `TypstImageReferenceScanner` — ohne Abhängigkeit auf die Rust-Binary | iOS + macOS |
| `TypstCompilerKit` | FFI-Bindings, `NativeTypstCompiler`, `TypstPackageManager` (Registry-Downloads), `TypstImageResolver`, `NativeTypstController` | iOS + macOS |
| `TypstEditorKit` | `TypstEditor`, `NativeTypstEditorView` (Split-View mit Vorschau oder nur Editor), `NativeTypstRenderView`, `NativeTypstPDFPreview`, `NativeTypstControllerPreview` | iOS + macOS |

## Voraussetzungen

- Xcode mit Swift 6.2 Toolchain
- Deployment-Target iOS 26+ bzw. macOS 26+
- Rust-Toolchain nur, wenn das XCFramework neu gebaut werden soll (siehe unten) — für die reine Nutzung des Pakets nicht nötig, sofern `Binaries/TypstNative.xcframework` bereits macOS-Slices enthält

## Installation

### XCFramework bauen (einmalig)

Das mitgelieferte `Binaries/TypstNative.xcframework` enthält standardmäßig nur iOS-Slices. Für macOS-Unterstützung und die eingebetteten Standardschriften einmal bauen:

```bash
cd TypstKit/rust
./build-xcframework.sh
```

Auf einem ausgelasteten Rechner schonend bauen: `CARGO_BUILD_JOBS=4 nice -n 10 ./build-xcframework.sh`
(Release-Build mit `lto = "fat"`, je Ziel einige Minuten).

Das Script baut alle Targets (iOS, Simulator, macOS arm64+x86_64), regeneriert die Swift-Bindings nach `Sources/TypstNativeBindings/` und den Header nach `Sources/TypstNativeFFI/include/`. Manuelle Nacharbeit ist nicht nötig (`Sendable+Bindings.swift` bleibt erhalten).

Die Symboldatei gehört nur zu genau der Bibliothek, mit der sie entstanden ist (gleiche UUID;
das Script prüft das). Beide deshalb immer zusammen committen.

### Paket einbinden

In Xcode: **File > Add Package Dependencies > Add Local...** und den `TypstKit`-Ordner wählen. Anschließend die gewünschten Produkte (`TypstCompilerKit`, `TypstEditorKit`) dem Target hinzufügen.

Das Paket kann jederzeit im Dateisystem verschoben werden — die lokale Referenz in Xcode muss dann entsprechend neu gesetzt werden.

## Schnellstart

```swift
import SwiftUI
import TypstCompilerKit
import TypstEditorKit

struct ContentView: View {
    @State private var code = AttributedString("= Hallo Typst\n\n$ integral_0^1 x^2 dif x $")

    var body: some View {
        NavigationStack {
            NativeTypstEditorView(text: $code, compiler: NativeTypstCompiler())
        }
    }
}
```

Ohne Editor-UI, nur Kompilierung:

```swift
import TypstCompilerKit

let controller = NativeTypstController(compiler: NativeTypstCompiler())
await controller.compile(source: myTypstSource) // myTypstSource: TypstProvidingProtocol
// controller.pdfDocument / controller.pdfData enthalten das Ergebnis
```

## Anpassungspunkte (Dependency Injection)

`NativeTypstController` nimmt alle app-spezifischen Belange per Initializer entgegen:

```swift
let controller = NativeTypstController(
    compiler: NativeTypstCompiler(),
    // iCloud-Container für lokale img/-Bilder:
    imageResolverConfiguration: TypstImageResolverConfiguration(
        ubiquityContainerIdentifier: "iCloud.dk.materialOrganizer",
        cacheDirectoryName: "TypstTemplateCache"
    ),
    // Lokale #import-Dateien (z.B. aus einem app-eigenen Template-Store):
    additionalPackageFiles: { TypstTemplateStore.shared.localPackageFiles },
    // Eigene Dateinamens-Logik für den PDF-Export:
    exportFileNamer: { FileNameService().sanitized($0, extension: "pdf") }
)
```

`NativeTypstEditorView` akzeptiert diesen Controller sowie:

- `sourceBuilder: (String) -> any TypstProvidingProtocol` — baut aus dem Editor-Klartext den kompilierbaren Quelltext (Header, Snippet-Präfixe etc.)
- `extraMenuItems` — zusätzliche Menüpunkte im Werkzeug-Menü (z.B. Snippets, Bildimport, KI-Generierung)
- `autoCompile: Binding<Bool>?` — externer Zustand; ohne Binding wird intern AppStorage (`TypstKit.autoCompile`) verwendet
- `layout: NativeTypstEditorLayout` — `.editorAndPreview` (Standard: Editor mit eingebauter Vorschau und Trenner) oder `.editorOnly` (nur Editor)
- `toolbarItems: NativeTypstEditorToolbarItems` — eigene Toolbar-Einträge des Editors: `.autoCompileToggle`, `.compileButton`, `.exportButton`, `.toolsMenu` (Werkzeug-Menü); Standard `.all`, `[]` für keine

### Editor und Vorschau getrennt anordnen

Mit `layout: .editorOnly` zeigt die View nur den Editor; Auto-Compile (Debounce), manueller Kompilier-Knopf und Export bleiben in der Toolbar. Die Vorschau hängt als `NativeTypstControllerPreview` an beliebiger Stelle und erhält **denselben** Controller. Sie beobachtet nur und kompiliert nie selbst, es gibt also genau einen Kompilierlauf.

```swift
@State private var controller = NativeTypstController(compiler: compiler, debounceDelay: 2000)

HStack {
    NativeTypstEditorView(text: $code, compiler: compiler, controller: controller, layout: .editorOnly)
    NativeTypstControllerPreview(controller: controller)   // PDF, Fehlerliste, Fortschritt
}
```

Die Toolbar-Einträge des Editors (Schalter „Auto-Kompilieren“, Knopf „Kompilieren“, Knopf „PDF exportieren“) hängen unabhängig vom `layout` an der umgebenden Navigation. Hat die App eine eigene Toolbar, schaltet sie diese Einträge mit `toolbarItems: []` ab (oder wählt einzelne, z. B. `[.autoCompileToggle]`) und löst die Funktionen selbst aus:

```swift
NativeTypstEditorView(
    text: $code, compiler: compiler, controller: controller,
    autoCompile: $autoCompile,          // Auto-Kompilieren: eigener Schalter der App
    layout: .editorOnly,
    toolbarItems: [],
    sourceBuilder: sourceBuilder
)

// Kompilieren (z. B. im Kopf des Vorschau-Bereichs):
controller.compileNow(source: sourceBuilder(String(code.characters)))

// Export (z. B. im Menü „Mehr“): temporäre PDF-Datei, danach Share-Sheet/fileExporter der App
if let url = controller.createTemporaryPDFFile(title: titel) { … }
```

Auto-Kompilieren (entprellt) läuft weiterhin in der Editor-View, solange `autoCompile` an ist; die App braucht dafür nichts zu tun. Für Knöpfe der App eignen sich `controller.isCompiling` (Kompilieren sperren) und `controller.pdfData != nil` (Export freigeben).

Der Controller wird beim ersten Erscheinen der Editor-View übernommen; ein später übergebener anderer Controller wird ignoriert. Verschwindet die Editor-View, bricht sie eine geplante Kompilierung ab; der letzte Stand bleibt in der Vorschau sichtbar.

### Werkzeug-Menü an eigener Stelle

Das Werkzeug-Menü des Editors (App-Einträge aus `extraMenuItems`, „Formatieren“, „Code kopieren“, „Code leeren“) hängt standardmäßig ebenfalls an der umgebenden Navigation. Ohne `.toolsMenu` in `toolbarItems` (bzw. mit `TypstEditor(text:showsToolsMenu: false)`) entfällt es dort; die App zeigt es selbst, z. B. im Kopf ihres Editor-Bereichs. Ein innerer `NavigationStack` zum Verbergen der Leiste ist dafür nicht nötig.

Die Code-Werkzeuge erreicht die App über ein `TypstEditorActions`-Objekt im Environment des Editors. Der Editor führt die Aktion auf seinem aktuellen Stand aus — auch auf Tastendrücke, die noch nicht über das Binding nach außen gegangen sind — und gibt das Ergebnis sofort über `text` weiter. `TypstEditorToolsMenu` ist das fertige Menü dazu (gleiche Einträge und Symbole wie in der Toolbar, deaktiviert ohne angebundenen Editor):

```swift
@State private var aktionen = TypstEditorActions()

VStack(spacing: 0) {
    HStack {
        Text("Typst").font(.headline)
        Spacer()
        TypstEditorToolsMenu(actions: aktionen) {
            // App-Einträge wie bisher in extraMenuItems
            Button("Bild einfügen…", systemImage: "photo.badge.plus") { … }
        }
    }
    NativeTypstEditorView(
        text: $code, compiler: compiler, controller: controller,
        layout: .editorOnly,
        toolbarItems: [],                      // keine Einträge in der Navigationsleiste
        sourceBuilder: sourceBuilder
    )
    .environment(\.typstEditorActions, aktionen)
}
```

Einzeln: `aktionen.format()`, `aktionen.copyCode()`, `aktionen.clear()`; `aktionen.isAttached` sagt, ob ein Editor angebunden ist. Ein `TypstEditorActions` gehört zu genau einem Editor; ohne angebundenen Editor verfallen Aufrufe. Code an der Cursorposition einfügen läuft weiterhin über `TypstEditorInsertion` (`\.typstEditorInsertion`).

**Verhaltensänderung gegenüber 0.5.0:** Dort blieb das Werkzeug-Menü auch bei `toolbarItems: []` stehen. Jetzt ist es der Eintrag `.toolsMenu`; wer bei sonst leerer Toolbar das Menü in der Navigationsleiste behalten will, gibt `[.toolsMenu]` an.

Snippet- und Bildimport-Einfügungen laufen über das `text`-Binding: externe Änderungen übernimmt der Editor automatisch (inklusive Base64-Maskierung).

Eigene Datenmodelle binden sich über `TypstProvidingProtocol` an den Compiler an — eine Konformanz reicht, um beliebige App-Objekte kompilierbar zu machen.

## Bildauflösung

`TypstImageResolver` sucht Bildpfade in zwei Formen — direkt in `image("…")` und über eine `#let`-Zuweisung, wie sie `TypstDocumentImporter` erzeugt. Der Scanner sammelt dabei bewusst großzügig **Kandidaten**, nicht gesicherte Bildpfade: er kennt den Typst-Wertebereich nicht, und ein `#let titel = "Kapitel 1"` wird ebenso gemeldet wie ein Pfad. Die Strenge liegt beim Verbraucher, und zwar in zwei Punkten:

- **Eine Web-URL wird nur übernommen, wenn die Antwort tatsächlich ein Bild ist.** Geprüft werden `Content-Type` und Magic Bytes; eine HTML-Seite mit Status 200 ist kein Bild, eine URL ohne Pfadanteil (bloßer Host) wird gar nicht erst geladen. Alles, was durchfällt, wird **still** verworfen — ein `#let url = "https://example.com"` ist ein legitimes Literal und erzeugt keine Diagnostik.
- **Umgeschrieben wird ausschließlich das Quelltext-Literal, aus dem ein Kandidat stammt** — über seine Range, nie über Stringgleichheit. Links im Fließtext bleiben unangetastet, auch wenn sie dieselbe Zeichenfolge enthalten wie ein Literal im Code.

Geladene Web-Bilder landen unter `__web__/<datei>` im virtuellen Dateisystem des Compilers; lokale `img/…`-Pfade bleiben unverändert stehen und werden aus dem iCloud-Container bzw. dem lokalen Cache bedient. Der Lader ist über `TypstImageResolverConfiguration.loadWebResource` injizierbar (Standard: `URLSession.shared`).

## Eingebettete Schriften (Math-Modus & SVG)

Die Rust-Binary bettet die Typst-Standardschriften ein (Cargo-Feature `embed-fonts`, standardmäßig aktiv): **Libertinus Serif** (Text), **New Computer Modern / NCM Math** (Math-Modus), **DejaVu Sans Mono** (Code). Damit funktionieren Math-Modus und SVG-Export ohne jede Font-Konfiguration.

Zusätzliche Schriften lassen sich entweder als Bundle-Ressourcen in einem `Fonts/`-Ordner einbinden (`NativeTypstCompiler(bundle:fontDirectoryName:)`) oder automatisch über den CoreText-System-Fallback auflösen.

## Architektur

```
TypstNative.xcframework (binaryTarget, Rust-dylib)
        ▲ (Symbole zur Link-Zeit)
TypstNativeFFI (C-Target: Header als Clang-Modul)
        ▲
TypstNativeBindings (UniFFI-generiert, OHNE MainActor-Default)
        ▲ (@_exported)
TypstCompilerKit (MainActor-Default, Approachable Concurrency)
        ▲
TypstEditorKit
```

Die Trennung der Bindings in ein eigenes Target ohne MainActor-Default-Isolation erlaubt es, den UniFFI-Output unverändert zu übernehmen — nach einer Regenerierung sind keine manuellen `nonisolated`-Patches nötig.

## In ein bestehendes Projekt integrieren

1. Paket einbinden (siehe oben), `import TypstCompilerKit` bzw. `import TypstEditorKit` in den betroffenen Dateien ergänzen.
2. Eine eventuell bereits vorhandene, app-eigene Typst-Integration (Compiler-Wrapper, Package-Manager, Bildauflösung, Editor-View) durch die Produkte dieses Pakets ersetzen und die alten Dateien entfernen.
3. Eigene Datenmodelle per `TypstProvidingProtocol`-Konformanz anbinden; app-spezifische Belange (Bildquellen, Template-Store, Dateinamensvergabe) über die Initializer von `NativeTypstController` und `NativeTypstEditorView` injizieren (siehe [Anpassungspunkte](#anpassungspunkte-dependency-injection)).
4. Menüpunkte, Snippets und KI-Funktionen bleiben Sache der App und werden über `extraMenuItems` in die Editor-UI eingehängt.

## Später: Verteilung ohne lokalen Pfad

Wenn die API stabil ist, kann das Paket in ein eigenes Git-Repository überführt werden. Das XCFramework lässt sich dann als Zip an einen GitHub-Release anhängen (`binaryTarget(url:checksum:)`), sodass konsumierende Projekte konkrete Versionen pinnen können, statt eine lokale Pfad-Referenz zu nutzen.
