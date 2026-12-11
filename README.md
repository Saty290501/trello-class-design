# Trello Class Design

## Requirements

A board owner can add users to a board. Board members can assign a card to one or more board members, attach labels, add checklists, set or clear a due date, and write comments. The original board, column, and card operations still apply.

## Classes

Read the diagram from each end. For example, one card has zero or more comments, and each comment belongs to exactly one card. A filled diamond marks ownership.

```mermaid
classDiagram
    class User {
        -Long id
        -String name
        -String email
    }
    class Board {
        -Long id
        -String name
        -Visibility visibility
        +addMember(user)
        +addColumn(name)
    }
    class Column {
        -Long id
        -String name
        +addCard(title)
    }
    class Card {
        -Long id
        -String title
        -String description
        -Instant createdDate
        -Instant dueAt
        +update(details)
        +setDueDate(dueAt)
        +clearDueDate()
    }
    class BoardMember {
        -Instant joinedAt
    }
    class CardAssignment {
        -Instant assignedAt
    }
    class Label {
        -Long id
        -String name
        -String color
    }
    class CardLabel {
        -Instant appliedAt
    }
    class Checklist {
        -Long id
        -String title
        +addItem(text)
    }
    class ChecklistItem {
        -Long id
        -String text
        -Boolean completed
        +setCompleted(value)
    }
    class Comment {
        -Long id
        -String body
        -Instant createdAt
    }
    User "1" <-- "0..*" Board : owner
    Board "1" *-- "0..*" Column : ordered columns
    Column "1" *-- "0..*" Card : ordered cards
    Board "1" *-- "1..*" BoardMember : members
    User "1" <-- "0..*" BoardMember : user
    Card "1" *-- "0..*" CardAssignment : assignees
    BoardMember "1" <-- "0..*" CardAssignment : member
    Board "1" *-- "0..*" Label : available labels
    Card "1" *-- "0..*" CardLabel : applied labels
    Label "1" <-- "0..*" CardLabel : label
    Card "1" *-- "0..*" Checklist : checklists
    Checklist "1" *-- "0..*" ChecklistItem : ordered items
    Card "1" *-- "0..*" Comment : comments
    User "1" <-- "0..*" Comment : author
```

The selected workspace contains the board. Visibility is either PUBLIC or PRIVATE. The board creator becomes its owner and first member. A card has one optional due date. Creating a new card leaves that date empty.

## APIs

These service contracts use Java-style notation. Entity IDs are Long values. The service gets the acting user from the signed-in session and uses that user as the author of a new comment.

| Feature | API contract |
| --- | --- |
| Create a board in a workspace | `Board createBoard(workspaceId, name, visibility)` |
| Read, change, or delete a board | `Board getBoard(boardId)`, `List<Board> listBoards(workspaceId)`, `Board updateBoard(boardId, changes)`, `void deleteBoard(boardId)` |
| Create a column and a card | `Column addColumn(boardId, name)`, `Card addCard(columnId, title)` |
| Move a card within its board | `boolean moveCard(cardId, targetColumnId)` |
| Edit the title or description | `Card updateCard(cardId, CardUpdateDTO changes)` |
| Add a board member | `BoardMember addBoardMember(boardId, userId)` |
| Assign a board member to a card | `CardAssignment assignMember(cardId, userId)` |
| Create and apply a reusable label | `Label createLabel(boardId, name, color)`, `CardLabel addLabel(cardId, labelId)` |
| Create a checklist and add an item | `Checklist addChecklist(cardId, title)`, `ChecklistItem addChecklistItem(checklistId, text)` |
| Mark an item complete or reopen it | `ChecklistItem setItemCompleted(itemId, completed)` |
| Set or clear a deadline | `Card setDueDate(cardId, dueAt)`, `Card clearDueDate(cardId)` |
| Write a comment | `Comment addComment(cardId, body)` |

## Design rules and example

- **Membership and assignment.** A board membership is unique per board and user. An assignment is unique per card and member. Check that the membership belongs to the card's board before assigning it. A repeated assignment returns the existing assignment.
- **Labels.** A board owns its label definitions. Each card-label pair is unique, and the card and label must belong to the same board. Renaming a label updates the name shown on every card that uses it.
- **Checklists and dates.** A new checklist starts empty. Each new item starts incomplete and can be checked independently. Clearing a due date leaves the rest of the card intact.
- **Comments.** Each comment records its author, creation time, and nonblank text. Linking the author to the user preserves attribution if their board membership later ends.
- **Moving a card.** Validate the destination, then move the existing card between the two ordered columns in one operation. Its ID, assignments, labels, checklists, deadline, and discussion stay with it.

For example, Maya adds Ravi to the Release board, assigns him the “Publish notes” card, and applies the board's “Docs” label. Ravi checks off “Verify links” and comments “Links checked.” When Maya moves the card from Doing to Done, the completed item and Ravi's comment are still visible. Trying to assign Ravi on another board requires a membership on that board too.