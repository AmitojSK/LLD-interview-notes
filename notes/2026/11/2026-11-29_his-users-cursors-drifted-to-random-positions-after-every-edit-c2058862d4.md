# 👻 His Users' Cursors Drifted to Random Positions After Every Edit

> Automatically generated interview-preparation note.

## Original problem

I had OT working. Operations transformed correctly. The interviewer said 'Great — now show me what happens to User B's cursor when User A inserts 10 characters before it.' I said 'I store cursor positions in a HashMap. When a user moves their cursor, I update their entry. Each user can see where others are.'

## Interview-ready answer

## Problem understanding

The problem is about designing a system to track and update the cursor positions of multiple users collaborating on a shared document in real-time, especially in the presence of concurrent text edits. When one user inserts or deletes text, other users' cursor positions may need to be adjusted accordingly to maintain correctness—e.g., if User A inserts characters before User B's cursor, User B's cursor should shift right. The challenge is to maintain consistent cursor positions in an operational transformation (OT) or similar concurrency control system.

Constraints and goals:
- Multiple users editing simultaneously.
- Cursor positions are shared and visible to all users.
- Cursor positions must be updated consistently after each text operation.
- Efficient updates, ideally in O(1) or O(log n), if many users exist.
- Handle edge cases like simultaneous edits at/around cursor positions.
- Data structures must reflect positional shifts caused by insertions and deletions.

## Interview answer

To solve the cursor drift problem after edits, the key design is that cursor positions cannot be stored as fixed offsets alone. Instead, you must adjust them in response to each document operation.

**Core design:**
- Maintain a map of user IDs to their cursor positions (e.g., HashMap<String, Integer>).
- Whenever an edit occurs (insert or delete), iterate through all cursor positions and transform them according to the edit operation:
  - If insertion occurs at position `p` with length `l`:
    - For each cursor at position `c >= p`, update `c = c + l`.
  - If deletion occurs at position `p` with length `l`:
    - For each cursor at position `c`:
      - If `c > p + l`, update `c = c - l`.
      - If `c` lies in the deleted range `[p, p+l)`, set `c = p` (moved to the start of deleted area).
- This transformation keeps cursors aligned with the document content.
- When a user moves their cursor, simply update their position in the map.

**Trade-offs and considerations:**
- Iterating all cursors for every operation might be costly if many users exist. Optimization could use interval trees or balanced trees keyed by position.
- When multiple concurrent edits happen, incorporate OT context vectors or versions to transform not just text ops but cursor positions in the same OT framework.
- Edge cases: If the insertion or deletion is exactly at a cursor's position, decide on a policy whether the cursor stays before or after insertion.
- Cursor positions after undo/redo must also be handled carefully.

In summary, the mistake in storing raw cursor positions without updating them on every text operation causes the cursor drift problem.

## Java implementation

```java
import java.util.HashMap;
import java.util.Map;

public class CollaborativeCursorManager {
    // Map userId to cursor offset
    private final Map<String, Integer> userCursors = new HashMap<>();

    private int documentLength = 0; // length of the document, to clamp cursor positions

    // Call this when user moves their cursor locally
    public void moveCursor(String userId, int position) {
        int pos = Math.max(0, Math.min(position, documentLength)); // Clamp position
        userCursors.put(userId, pos);
    }

    // When user inserts text of length insertLength at position insertPos
    public void onInsert(int insertPos, int insertLength) {
        documentLength += insertLength;
        for (Map.Entry<String, Integer> entry : userCursors.entrySet()) {
            int c = entry.getValue();
            if (c >= insertPos) {
                entry.setValue(c + insertLength);
            }
        }
    }

    // When user deletes text of length deleteLength starting at deletePos
    public void onDelete(int deletePos, int deleteLength) {
        documentLength -= deleteLength;
        for (Map.Entry<String, Integer> entry : userCursors.entrySet()) {
            int c = entry.getValue();
            if (c > deletePos + deleteLength - 1) {
                // Cursor after deleted range, shift left
                entry.setValue(c - deleteLength);
            } else if (c >= deletePos) {
                // Cursor inside deleted range, move to deletePos
                entry.setValue(deletePos);
            }
            // else: cursor before deleted range, no change
        }
    }

    // Get current cursor position for a user
    public int getCursor(String userId) {
        return userCursors.getOrDefault(userId, 0);
    }
}
```

**Explanation:**

- `userCursors` maps each user to their current cursor position.
- `moveCursor` updates the position after user moves cursor manually.
- `onInsert` and `onDelete` update the document length and shift cursor positions accordingly.
- Positions are clamped to [0, documentLength].
- This implementation assumes linear edits on a shared text buffer, without OT versioning. Real OT systems require more complex logic.

**Possible extensions:**

- Wrap cursor positions in immutable data structures for thread safety.
- Use more advanced data structures to optimize bulk updates if user count is large.
- Integrate with the OT system’s transformation logic.
- Handle selections (ranges) in addition to single cursors.

## Key follow-up questions

1. **Q: How does this approach scale when many users are collaborating?**  
   A: The current O(N) update of cursor positions per edit can be costly with many users. For large-scale systems, data structures like interval trees or segment trees can update ranges of cursors efficiently. Alternatively, each user's client can apply transformation logic locally to reduce server load.

2. **Q: How do you handle concurrent edits from multiple users in terms of cursor transformations?**  
   A: In real OT/CRDT systems, each operation carries a context/version, and transformations happen against concurrent ops. Cursor positions are transformed against concurrent operations using the same OT transform functions to ensure consistency.

3. **Q: What happens if a user’s cursor is exactly where text is inserted or deleted?**  
   A: Design policy is needed—commonly, if insertion is at the cursor, cursor moves right (after inserted text). If deletion includes cursor, cursor moves to start of deleted range. This ensures no dangling invalid cursor position.

4. **Q: How to handle selections or ranges instead of single cursor positions?**  
   A: Instead of a single offset, store a (start, end) pair per user. Transform both ends on insert/delete accordingly. Similar rules apply, but complexity increases, especially when edits intersect partially with the selection.

5. **Q: Can you explain failure modes or bugs if you don't update cursors after operations?**  
   A: Without updating cursors, a user's cursor position is stale and may point to wrong content after edits, causing "cursor drift" where the cursor jumps unpredictably. This breaks UX and collaborative correctness.

## Takeaways

- Cursor positions must be dynamically updated on every text operation to stay consistent.
- Simple storage of cursor offsets is insufficient in collaborative editing.
- Transformations resemble text operational transforms: cursors shift right on insertion after their position, shift left or relocate on deletions.
- Efficient and correct transformation is critical for good UX and collaboration correctness.
- Edge cases around insertions/deletions at cursor require careful handling.
- In large-scale or concurrent environments, cursor transformation logic needs to integrate tightly with OT/CRDT mechanisms for consistency.
- Thoughtful data structures and policies for cursor management are key LLD skills in collaboration systems.
