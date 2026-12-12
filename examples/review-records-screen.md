# Example: reviewing a SwiftUI screen with the skill

This sample shows the kind of review the skill produces. Prompt:

```
Use the app-design skill to review RecordsView.swift and fix what fails the checklist.
```

## Before

```swift
struct RecordsView: View {
    @State private var records: [Record] = []
    @State private var showMenu = false

    var body: some View {
        ScrollView {
            HStack {
                Button { showMenu.toggle() } label: { Image("hamburger") }
                Spacer()
            }
            Text("VINYL VAULT")
                .font(.system(size: 34, weight: .black))
                .foregroundColor(.black)

            LazyVGrid(columns: [GridItem(), GridItem()]) {
                ForEach(records) { record in
                    VStack {
                        Image(record.cover).resizable().frame(height: 160)
                        Text(record.title).font(.system(size: 13)).lineLimit(1)
                        Button { delete(record) } label: { Image(systemName: "archivebox") }
                    }
                }
            }
        }
        .background(Color.white)
        .onAppear {
            CLLocationManager().requestWhenInUseAuthorization()
            UNUserNotificationCenter.current().requestAuthorization(options: [.alert]) { _, _ in }
        }
    }

    func delete(_ record: Record) {
        records.removeAll { $0.id == record.id }
    }
}
```

## Review

| # | Checklist item | Finding | Principle |
|---|---|---|---|
| 1 | Where am I? | A hamburger menu and branded wordmark sit where the screen title belongs. People can't tell which screen this is. | Familiarity, Simplicity |
| 2 | Permissions in context | Location and notification prompts fire on appear, before people know what the app does. Location isn't used on this screen at all. | Responsibility |
| 3 | Standard symbols | `archivebox` is used for delete. People expect `trash`. | Familiarity |
| 4 | Undo | Delete is instant with no undo. | Agency |
| 5 | Dynamic Type | Fixed font sizes (34 pt, 13 pt) ignore the person's text size. | Flexibility |
| 6 | Dark mode | Hard-coded `.black` text on `.white` background breaks in dark mode. | Craft |
| 7 | VoiceOver | Icon-only buttons have no labels. | Flexibility |
| 8 | Right container | A two-column grid truncates titles to one line. | Simplicity |

## After

```swift
struct RecordsView: View {
    @Environment(\.undoManager) private var undoManager
    var store: RecordStore
    @State private var showingAdd = false

    var body: some View {
        NavigationStack {
            List {
                ForEach(store.records) { record in
                    RecordRow(record: record) // cover + title + artist, multi-line
                }
                .onDelete { store.delete(at: $0, undoManager: undoManager) }
            }
            .navigationTitle("Records")
            .toolbar {
                Button("Add Record", systemImage: "plus") { showingAdd = true }
            }
            .sheet(isPresented: $showingAdd) { AddRecordView(store: store) }
            .overlay {
                if store.records.isEmpty {
                    ContentUnavailableView {
                        Label("No Records Yet", systemImage: "music.note")
                    } description: {
                        Text("Add the records you own to start your collection.")
                    } actions: {
                        Button("Add Record") { showingAdd = true }
                            .buttonStyle(.borderedProminent)
                    }
                }
            }
        }
    }
}
```

## What changed

- **Where am I:** `navigationTitle("Records")` replaces the menu and wordmark. The primary action moved to the toolbar.
- **Permissions:** both prompts removed from launch. Ask for notifications later, from the feature that sends them. Location was not needed.
- **Delete:** standard swipe-to-delete with the system trash appearance, plus undo through `UndoManager`.
- **Adaptivity:** system text styles in `RecordRow`, semantic colors, and a `List` that fits long titles and large text sizes.
- **Accessibility:** `Button(_:systemImage:)` gives every control a VoiceOver label.
- **Empty state:** `ContentUnavailableView` explains the screen and offers the next step.
