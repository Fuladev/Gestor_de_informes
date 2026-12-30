# Graph Report - Gestor_de_informes  (2026-12-30)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 395 nodes · 644 edges · 21 communities (11 shown, 10 thin omitted)
- Extraction: 97% EXTRACTED · 3% INFERRED · 0% AMBIGUOUS · INFERRED: 22 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `238df39d`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Generación de PDF e imports comunes
- Menú de usuario (UsersView)
- Aprobación y búsqueda de informes
- Login y modelo User
- Panel de administrador
- Creación de clientes
- Envío de informes por correo
- Soporte por correo
- Editor de informes: guardado
- Listado de informes (ViewReports)
- Modelo Informe
- Editor: eventos de menú
- Creación de usuarios
- Editor: servicios y evidencias
- Vista previa (PreviewView)
- Editor: inicialización y clientes
- Editor: descarga del PDF
- Punto de entrada
- Proyecto Maven

## God Nodes (most connected - your core abstractions)
1. `frontInformes` - 53 edges
2. `UsersView` - 30 edges
3. `AdminView` - 21 edges
4. `Informe` - 21 edges
5. `SendInformeView` - 21 edges
6. `ClientCreation` - 20 edges
7. `ApprovalEvidence` - 19 edges
8. `SupportView` - 17 edges
9. `front` - 14 edges
10. `ViewReports` - 13 edges

## Surprising Connections (you probably didn't know these)
- `frontInformes` --references--> `Informe`  [EXTRACTED]
  src/main/java/com/mycompany/fula_constructor_s/a/s/frontInformes.java → src/main/java/com/mycompany/fula_constructor_s/a/s/Informe.java
- `UsersView` --references--> `User`  [EXTRACTED]
  src/main/java/com/mycompany/fula_constructor_s/a/s/UsersView.java → src/main/java/com/mycompany/fula_constructor_s/a/s/User.java

## Import Cycles
- None detected.

## Communities (21 total, 10 thin omitted)

### Community 1 - "Menú de usuario (UsersView)"
Cohesion: 0.10
Nodes (6): UsersView, java.awt.event.ActionListener, java.awt.event.ActionListener, java.awt.event.ActionListener, java.awt.event.MouseAdapter, Runnable

### Community 2 - "Aprobación y búsqueda de informes"
Cohesion: 0.11
Nodes (7): ApprovalEvidence, java.awt.event.ActionListener, java.awt.event.ActionListener, java.awt.event.ActionListener, java.awt.event.ActionListener, java.awt.event.ActionListener, Runnable

### Community 3 - "Login y modelo User"
Cohesion: 0.10
Nodes (4): front, java.awt.event.ActionListener, Runnable, User

### Community 4 - "Panel de administrador"
Cohesion: 0.12
Nodes (6): AdminView, java.awt.event.ActionListener, java.awt.event.ActionListener, java.awt.event.ActionListener, java.awt.event.ActionListener, Runnable

### Community 5 - "Creación de clientes"
Cohesion: 0.12
Nodes (4): ClientCreation, java.awt.event.ActionListener, java.awt.event.MouseAdapter, Runnable

### Community 6 - "Envío de informes por correo"
Cohesion: 0.12
Nodes (4): SendInformeView, java.awt.event.ActionListener, java.awt.event.MouseAdapter, Runnable

### Community 7 - "Soporte por correo"
Cohesion: 0.12
Nodes (4): SupportView, java.awt.event.ActionListener, java.awt.event.MouseAdapter, Runnable

### Community 9 - "Listado de informes (ViewReports)"
Cohesion: 0.14
Nodes (4): ViewReports, java.awt.event.ActionListener, java.awt.event.ActionListener, Runnable

### Community 11 - "Editor: eventos de menú"
Cohesion: 0.17
Nodes (6): java.awt.event.MouseAdapter, java.awt.event.MouseAdapter, java.awt.event.MouseAdapter, java.awt.event.MouseAdapter, java.awt.event.MouseAdapter, java.awt.event.MouseAdapter

### Community 13 - "Creación de usuarios"
Cohesion: 0.18
Nodes (3): CreateUserView, java.awt.event.ActionListener, Runnable

### Community 14 - "Editor: servicios y evidencias"
Cohesion: 0.19
Nodes (3): java.awt.event.ActionListener, java.awt.event.ActionListener, java.awt.event.ActionListener

## Knowledge Gaps
- **1 isolated node(s):** `com.mycompany:FULA_CONSTRUCTOR_S.A.S`
  These have ≤1 connection - possible missing edges. (Counts symbols only; 121 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **10 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `frontInformes` connect `Editor de informes: guardado` to `Generación de PDF e imports comunes`, `Menú de usuario (UsersView)`, `Modelo Informe`, `Editor: eventos de menú`, `Editor: servicios y evidencias`, `Vista previa (PreviewView)`, `Editor: inicialización y clientes`, `Editor: armado e impresión del PDF`, `Editor: descarga del PDF`?**
  _High betweenness centrality (0.392) - this node is a cross-community bridge._
- **Are the 7 inferred relationships involving `UsersView` (e.g. with `.menuBackMouseClicked()` and `.bttnLoginActionPerformed()`) actually correct?**
  _`UsersView` has 7 INFERRED edges - model-reasoned connections that need verification._
- **What connects `com.mycompany:FULA_CONSTRUCTOR_S.A.S` to the rest of the system?**
  _1 weakly-connected nodes found - possible missing edges._
- **Should `Generación de PDF e imports comunes` be split into smaller, more focused modules?**
  _Cohesion score 0.07272727272727272 - nodes in this community are weakly interconnected._
- **Why does `UsersView` connect `Menú de usuario (UsersView)` to `Login y modelo User`, `Creación de clientes`, `Envío de informes por correo`, `Soporte por correo`, `Editor: eventos de menú`, `Vista previa (PreviewView)`?**
  _High betweenness centrality (0.196) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `AdminView` (e.g. with `.ButtonVolverActionPerformed()` and `.bttnLoginActionPerformed()`) actually correct?**
  _`AdminView` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `Menú de usuario (UsersView)` be split into smaller, more focused modules?**
  _Cohesion score 0.09915966386554621 - nodes in this community are weakly interconnected._