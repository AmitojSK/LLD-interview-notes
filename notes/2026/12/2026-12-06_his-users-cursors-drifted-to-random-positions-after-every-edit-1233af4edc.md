# 👻 His Users' Cursors Drifted to Random Positions After Every Edit

> Automatically generated interview-preparation note.

## Original problem

I had OT working. Operations transformed correctly. The interviewer said 'Great — now show me what happens to User B's cursor when User A inserts 10 characters before it.' I said 'I store cursor positions in a HashMap. When a user moves their cursor, I update their entry. Each user can see where others are.'

## Interview-ready answer

## Problem understanding

The problem is about managing cursor positions in a collaborative real-time text editor using Operational Transformation (OT). Specifically, when one user inserts or deletes text, the cursor positions of other users need to be adjusted correctly to reflect changes in the document. For example, when User A inserts 10 characters before User B's cursor position, User B’s cursor should shift forward by 10, ensuring the cursor stays at the correct logical position relative to the updated text.

**Constraints and goals:**

- Support multiple users editing concurrently.
- Maintain correct cursor positions after document changes.
- Efficiently update cursor positions as operations execute.
- Ensure consistent views of the document and cursor positions across users.

## Interview answer

To handle cursor position updates under OT, the key is that cursors must be "transformed" along with document changes. The document changes and cursor positions can be modeled as positions (offset indices). When a user inserts or deletes text, cursor positions after the change point shift accordingly:

- **Insert before cursor:** cursor position increases by inserted length.
- **Delete before cursor:** cursor position decreases by deleted length, or moves to the start of the deleted region.
- **Changes after cursor:** cursors don’t move.

**Core design:**

- Maintain a data structure mapping user IDs to their cursor positions (e.g., a `HashMap<User, Integer>`).
- Upon applying an operation (insert/delete), iterate over all cursor positions:
  - For each cursor, apply transformation rules to update its position relative to the operation.
- Use well-defined transform functions that take the operation and cursor offset and return the transformed cursor offset.

**Trade-offs:**

- Updating cursor positions per operation is straightforward, but iterating over all users can become costly with many users — optimizations or batch updates might be needed.
- Representing cursors just as offsets can be brittle if complex document structures or formatting exist; document model abstraction might be preferred.
- Strong consistency models are required so that all users see the same document state and cursor positions.

## Java implementation

```java
import java.util.HashMap;
import java.util.Map;

public class CursorManager {

    // Map from user ID to cursor position (offset)
    private final Map<String, Integer> userCursorPositions = new HashMap<>();

    /**
     * Updates the cursor position for a user after a document operation is applied.
     *
     * @param userId the user's ID
     * @param newPosition the new cursor position sent by the user (e.g., user moved cursor manually)
     */
    public void updateCursorPosition(String userId, int newPosition) {
        userCursorPositions.put(userId, newPosition);
    }

    /**
     * Applies a document operation and updates all cursor positions accordingly.
     *
     * @param op the operation to apply
     */
    public void applyOperation(DocumentOperation op) {
        int pos = op.getPosition();
        int length = op.getLength();

        for (Map.Entry<String, Integer> entry : userCursorPositions.entrySet()) {
            int cursor = entry.getValue();

            int updatedCursor = transformCursor(cursor, op);
            entry.setValue(updatedCursor);
        }
    }

    /**
     * Transforms a cursor based on the operation executed on the document.
     *
     * @param cursor current cursor position
     * @param op the document operation
     * @return updated cursor position
     */
    private int transformCursor(int cursor, DocumentOperation op) {
        int opPos = op.getPosition();
        int opLen = op.getLength();

        switch (op.getType()) {
            case INSERT:
                if (cursor >= opPos) {
                    // Shift cursor forward by inserted length
                    return cursor + opLen;
                } else {
                    return cursor;
                }
            case DELETE:
                if (cursor >= opPos + opLen) {
                    // Cursor after deleted text shifts backward
                    return cursor - opLen;
                } else if (cursor >= opPos) {
                    // Cursor inside deleted region moves to deletion start
                    return opPos;
                } else {
                    return cursor;
                }
            default:
                throw new IllegalArgumentException("Unknown operation type " + op.getType());
        }
    }
}

// Supporting classes

enum OperationType { INSERT, DELETE }

class DocumentOperation {
    private final OperationType type;
    private final int position;
    private final int length;

    public DocumentOperation(OperationType type, int position, int length) {
        this.type = type;
        this.position = position;
        this.length = length;
    }

    public OperationType getType() {
        return type;
    }

    public int getPosition() {
        return position;
    }

    public int getLength() {
        return length;
    }
}
```

**Explanation:**

- Cursor positions are stored per user.
- When an operation is applied (insert/delete at a position with length), all cursors are updated according to whether they fall after, before, or inside the modified region.
- This logic ensures cursors always follow the correct position in the current document state.
- Updates happen atomically per operation for consistency.
- Edge cases like deletion where cursor is inside deleted text move cursor to deletion start.

## Key follow-up questions

1. **Q: How would you handle multiple consecutive operations from different users concurrently?**

   A: In OT, operations are transformed against each other to preserve intent. We must apply transformation rules to both document operations and cursor positions so cursor updates remain consistent regardless of the order operations arrive. This requires maintaining operation history and applying transformation functions to cursor indices accordingly.

2. **Q: What data structure could you use instead of a HashMap if dealing with very large numbers of users?**

   A: We could use a balanced tree or interval tree to store cursor positions sorted by offset, allowing efficient batch queries and updates. Alternatively, a concurrent data structure optimized for read-heavy workloads might be suitable for large scale.

3. **Q: How do you prevent cursor position corruption if a user sends invalid or outdated cursor positions?**

   A: Implement validation when updating cursor positions—ensure cursor offsets are within document bounds. Use server-side authoritative state and reconciliation to reject or transform invalid cursor updates.

4. **Q: How would your design change for rich-text documents instead of plain text?**

   A: Cursors might need to track position in a tree or node structure, considering formatting tags. Offsets alone may be insufficient; instead, use references to nodes or markers that are maintained through operations.

5. **Q: Can your cursor transform handle compound operations like copy-paste or large text replacements?**

   A: Yes, by treating large insert or delete ranges as single operations with appropriate position and length, cursors can be transformed consistently. Compound operations can be decomposed or encapsulated as batched atomic OT operations.

## Takeaways

- Collaborative editors require careful cursor position management alongside document changes.
- Cursor positions must be transformed atomically with user operations to maintain consistent collaborative state.
- Simple offset mapping and transformation suffice for basic plain-text OT, but more complex documents or scaling require advanced data structures and abstractions.
- Validation and robust handling of edge cases prevent cursor corruption.
- Understanding OT principles is critical to design and implement multi-user cursor management correctly.
