# Film Recipe Studio — Architecture

**Version:** 1.7 · **Project:** Ayran Photography · **Deployment:** Local-first desktop application

## 1. Overview

Film Recipe Studio is a personal digital photography color laboratory for managing film simulation recipes, studying native camera aesthetics, experimenting with color palettes and publishing portable reference books. The system separates an editable desktop workspace from read-only browser-based publications. It does not require an AI API, hosted database or application cloud service.

This document describes the implemented architecture at a public, conceptual level. Application source code and personal datasets are not distributed with this repository.

## 2. Design principles

- **Local-first:** The local recipe library is the authoritative data store.
- **Portable:** Published reference pages can be copied together and viewed offline in a compatible browser.
- **Evidence-aware:** Illustrative predictions, manually selected palettes and photograph-derived observations are distinguished.
- **Recoverable:** Backups and local revision checks reduce the risk of accidental data loss.
- **Independent deployment:** A dedicated Python environment and local port allow the Studio to operate alongside other applications.

## 3. System context

```mermaid
flowchart LR
    U[Photographer] --> UI[Streamlit desktop workspace]
    I[Text / JSON / CSV] --> UI
    P[JPEG / PNG reference images] --> UI
    UI --> C[Recipe and camera management]
    UI --> E[Palette and color science engine]
    C --> D[(Local JSON library)]
    D --> E
    D --> B[Timestamped backups]
    D --> H[HTML publisher]
    E --> H
    H --> O[Linked HTML reference book]
    O --> R[Desktop or mobile browser]
    D -. Optional filesystem sync .-> S[OneDrive]
    O -. Optional filesystem sync .-> S
```

OneDrive is optional and operates through a locally synchronized folder, not through an application API integration. The browser publication does not connect back to the editor.

## 4. Logical components

| Component | Responsibility |
| --- | --- |
| Workspace | Streamlit interface, recipe editing, camera management, field tests, favorites and publishing controls. |
| Import processor | Parses labeled text, JSON and CSV; normalizes records and supports duplicate detection and review. |
| Palette engine | Produces heuristic color estimates, extracts dominant photograph colors and renders palette previews. |
| Baseline and comparison engine | Resolves camera reference profiles, calculates palette descriptors and compares corresponding colors. |
| Persistence | Reads and writes local JSON, checks for changes and creates backups. |
| Publisher | Generates linked static HTML pages and downloadable exports. |

These are logical responsibilities within a single Python application, not separately deployed services.

## 5. Data architecture

```mermaid
flowchart TD
    L[Recipe library] --> C[Camera inventory]
    L --> R[Recipes]
    L --> B[Camera reference profiles]
    C -->|Camera association| R
    C -->|One or more profiles| B
    R --> S[Settings and shooting conditions]
    R --> T[Field tests and test photographs]
    R --> P[Optional palette overrides]
    B --> E[Semantic swatches and evidence notes]
    B --> F[Reference photographs]
```

The JSON library stores camera names, recipe records with unique identifiers, settings, notes, verification status, favorites, field tests and optional palettes. Baselines are associated with camera names and contain named profiles, seven reference colors, evidence type, notes and reference photographs. Uploaded photographs are compressed and embedded as base64 JPEG data; original image files are not retained by the application. Configuration is stored separately from the library.

## 6. Color science architecture

```mermaid
flowchart TD
    A[Recipe and camera selection] --> B{Matching named profile?}
    B -->|Yes| C[Matched reference palette]
    B -->|No| D[First profile or default reference]
    C --> E{Recipe-specific reference override?}
    D --> E
    E -->|Yes| F[Recipe reference swatches]
    E -->|No| G[Camera reference swatches]
    F --> H[Heuristic settings transformation]
    G --> H
    H --> I[Illustrative recipe palette]
    I --> J[Palette comparison and descriptors]
    K[Selected comparison reference] --> J
    P[Reference photographs] --> Q[Dominant scene color extraction]
    Q -. Manual semantic sampling .-> C
```

The engine uses seven semantic swatches: shadow, foliage, grass, skin, sky, red and highlight. A named profile match is preferred; otherwise the first profile is used. Cameras without saved profiles receive a hypothetical camera-specific seed where available, or a generic reference. A valid recipe-specific reference override takes precedence. The heuristic transformation uses supported white balance, color shift, saturation, contrast, tonal and exposure settings; it does not reproduce every camera setting or manufacturer processing pipeline.

The interactive workspace supports recipe versus stock, camera versus camera, and recipe versus target camera comparisons. CIELAB descriptors include skin-tone warmth, mean chroma, tonal span, shadow depth, highlight lightness and sky/foliage chroma. Delta E76 is the Euclidean distance between corresponding CIELAB swatches, using an sRGB/D65 conversion. It is a palette distance, not a validated camera similarity score.

Photograph-derived dominant colors are frequency-based scene observations, not automatically aligned semantic samples. Users can manually select corresponding colors and document the evidence. The current implementation supports illustrative, photograph-derived and user-documented controlled reference profiles; calibration-chart analysis is not implemented.

## 7. Save and publishing workflow

```mermaid
sequenceDiagram
    actor User
    participant App as Desktop workspace
    participant Store as Local JSON library
    participant Backup as Backup folder
    participant Pub as HTML publisher
    User->>App: Save recipe or profile
    App->>Store: Check loaded revision
    alt Local revision unchanged
        App->>Backup: Save previous library
        App->>Store: Replace JSON using temporary file
        opt Automatic publishing enabled
            App->>Pub: Generate three linked pages
        end
        App-->>User: Refresh workspace
    else Library changed
        App-->>User: Reload before saving
    end
```

A completed Quick Import resets its input and review state for consecutive submissions. Failed validation retains the inputs. Publishing can also be triggered manually. A publishing failure does not roll back an already saved library. Each output file is replaced individually; the three-page publication is not a single transaction.

### Published information architecture

```mermaid
flowchart TD
    M[FilmRecipeBook.html] <--> N[NativeCameraReferenceLibrary.html]
    M <--> C[CameraColorScience.html]
```

The main page contains searchable recipe cards, camera and favorite filters, and aesthetic strips. The native reference page contains profiles and reference palette evidence. The color science page contains generated recipe-to-baseline comparisons; the full three-mode interactive comparison remains in the desktop workspace. All three pages use relative navigation links and must remain together. HTML, CSS and browser-side JavaScript provide the offline viewing experience; the publication is read-only and has no server-side dependency.

## 8. Deployment and technology

| Layer | Technology |
| --- | --- |
| Application | Python 3.11 or 3.12; Streamlit |
| Image processing | Pillow |
| Persistence | JSON and local filesystem |
| Publication | HTML, CSS, JavaScript and embedded image data |
| Desktop launch | Windows batch scripts and dedicated virtual environment |
| Local endpoint | localhost:8502 by default |
| Optional synchronization | OneDrive desktop sync |

## 9. Security, privacy and operational boundaries

- The application is intended for personal local use, not as an authenticated multi-user web service.
- No external AI API or cloud credentials are required for the implemented workflows.
- Local filesystem permissions and optional sync-provider permissions govern access to stored files. Application-level encryption is not implemented.
- Published HTML and JSON exports can contain private notes and photographs; review them before sharing.
- Local revision checks and backups are not distributed locks. Concurrent edits on different synchronized computers can conflict.
- Static HTML is read-only in the sense that it cannot update the source library; it is not access-controlled or copy-protected.
- Public project documentation is separate from private implementation, configuration and personal data.

## 10. Limitations and evolution

The color model is illustrative, not a calibrated camera emulator. Camera settings are free-text and are not validated against firmware. Photograph-derived colors depend on scene, lighting and exposure. Mobile local-file navigation depends on the browser or viewer. Full interactive Windows and mobile compatibility testing remains outstanding.

Potential future work includes controlled color-chart sampling, more robust color management, stronger multi-device conflict handling and expanded camera-specific validation. These are opportunities, not current capabilities.

---

*Architecture documentation for Film Recipe Studio v1.7. This public overview does not grant a license to the private application source.*
