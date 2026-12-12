# SwiftUI patterns for each principle

Small, copyable patterns that put the build rules into code. Adapt names to the app.

## Agency: undo and confirm

```swift
@Observable final class NotesStore {
    var notes: [Note] = []

    func delete(at offsets: IndexSet, undoManager: UndoManager?) {
        let removed = offsets.map { (index: $0, note: notes[$0]) }
        notes.remove(atOffsets: offsets)
        undoManager?.registerUndo(withTarget: self) { store in
            for item in removed { store.notes.insert(item.note, at: item.index) }
        }
    }
}

struct NotesList: View {
    @Environment(\.undoManager) private var undoManager
    var store: NotesStore

    var body: some View {
        List {
            ForEach(store.notes) { note in Text(note.title) }
                .onDelete { store.delete(at: $0, undoManager: undoManager) }
            // Swipe-to-delete needs no dialog because it can be undone (shake, three-finger swipe, ⌘Z).
        }
    }
}
```

With SwiftData, `modelContext.undoManager` gives undo for model changes without manual registration.

Confirm only what cannot be undone:

```swift
.confirmationDialog("Delete account?", isPresented: $showDelete, titleVisibility: .visible) {
    Button("Delete Account", role: .destructive) { deleteAccount() }
} message: {
    Text("Your notes and settings will be permanently removed.")
}
```

## Responsibility: ask for permission in context

```swift
// Explain first, then trigger the system prompt from a person's action.
ContentUnavailableView {
    Label("Get Reminders", systemImage: "bell")
} description: {
    Text("We'll notify you only when a task is due.")
} actions: {
    Button("Turn On Notifications") {
        Task { try? await UNUserNotificationCenter.current()
            .requestAuthorization(options: [.alert, .sound]) }
    }
}
```

Always set a specific purpose string in Info.plist (for example `NSLocationWhenInUseUsageDescription`). Say what the person gets, not what you collect.

## Familiarity: system symbols and placement

```swift
.toolbar {
    ToolbarItem(placement: .primaryAction) {
        Button("Add Item", systemImage: "plus", action: add)
    }
    ToolbarItem(placement: .secondaryAction) {
        ShareLink(item: url) // standard share icon and sheet
    }
}
```

Use `Button(_:systemImage:)` and `Label` so the title doubles as the VoiceOver label.

## Flexibility: adapt to device and person

```swift
NavigationSplitView {          // sidebar on iPad and Mac, stack on iPhone
    Sidebar()
} detail: {
    Detail()
}

Button("New Note", systemImage: "square.and.pencil", action: newNote)
    .keyboardShortcut("n", modifiers: .command) // for Mac and iPad keyboards
```

```swift
@Environment(\.dynamicTypeSize) private var typeSize

var body: some View {
    let layout = typeSize.isAccessibilitySize
        ? AnyLayout(VStackLayout(alignment: .leading))
        : AnyLayout(HStackLayout())
    layout { icon; title; Spacer(); value }
}
```

## Simplicity: hierarchy

```swift
VStack(alignment: .leading, spacing: 4) {
    Text(order.status).font(.headline)               // most important
    Text(order.eta, style: .relative).font(.subheadline)
    Text(order.number).font(.caption).foregroundStyle(.secondary)
}
```

One prominent action per screen: `.buttonStyle(.borderedProminent)` for the primary button, `.bordered` or plain for the rest.

## Craft: feedback and adaptive materials

```swift
Button("Complete", systemImage: "checkmark") { task.isDone.toggle() }
    .sensoryFeedback(.success, trigger: task.isDone)
    .contentTransition(.symbolEffect(.replace))
```

- Colors: `Color.primary`, `.secondary`, `Color(.systemBackground)`, or asset catalog colors with dark variants. Never hard-code black or white backgrounds.
- Fonts: text styles (`.body`, `.headline`), not fixed point sizes.
- Motion: check `@Environment(\.accessibilityReduceMotion)` before large animations.
