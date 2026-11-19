# PPI Tracker Concurrent Edit Lock System - Implementation Plan

## Overview
This document outlines the complete implementation plan for preventing concurrent editing conflicts in the PPI Tracker desktop application and backend API.

## 1. Architecture Summary

### Lock Types
1. **Cell Lock**: Prevents editing a single field (e.g., Status for anitaHero)
2. **Entity Lock**: Prevents editing any field in a row (all cells in that entity)

### Lock Hierarchy
- Entity lock blocks ALL cell locks for that entity
- Cell lock blocks another lock for the SAME cell only
- Cell lock does NOT block locks for other cells in the same entity
- Cell lock blocks entity lock for the same entity

### Core Components
1. **Backend**: MySQL table, lock API endpoints, revision tracking
2. **Desktop Client**: API client methods, lock acquisition UI, conflict handling
3. **User Notifications**: Clear messages when conflicts occur

---

## 2. Backend Requirements (MySQL & API)

### 2.1 MySQL Table: `tracker_edit_locks`

**Status Check Needed**: Confirm with supervisor whether this table exists.

**Schema** (if needs to be created):
```sql
CREATE TABLE tracker_edit_locks (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    project_id VARCHAR(255) NOT NULL,
    entity_id VARCHAR(255) NOT NULL,
    lock_scope VARCHAR(32) NOT NULL,
    field_key VARCHAR(255) NOT NULL,
    studio VARCHAR(255) NOT NULL,
    user_id VARCHAR(255) NOT NULL,
    lock_token CHAR(64) NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NOT NULL,
    
    UNIQUE KEY uq_lock_target (project_id, entity_id, lock_scope, field_key),
    INDEX idx_expires (expires_at),
    INDEX idx_project_entity (project_id, entity_id)
);
```

**Columns**:
- `lock_scope`: VARCHAR(32), not ENUM - supports "entity" and "cell" initially
- `field_key`: "*" for entity locks, actual field name for cell locks
- `studio`: Distinguishes users with same username
- User/studio NOT part of unique constraint (only one user owns a target)
- `lock_token`: Secure server-generated token for renewal/release

---

### 2.2 Revision Storage

**New Schema**: Add `revision_number` to relevant tracker tables

For each editable cell, store a revision number:
- Increment on every update
- Return with entity data
- Client saves with the revision that existed when editing began

**Suggested columns**:
```sql
-- In entities or entity_data table:
ALTER TABLE entities ADD COLUMN revision_number BIGINT DEFAULT 1;
```

---

### 2.3 Lock API Endpoints

#### POST /api/tracker/locks/acquire
Acquire one or more locks (cell or entity batch)

**Cell Lock Request**:
```json
{
  "scope": "cell",
  "project_id": "project-name",
  "entity_id": "entity-id",
  "field_key": "status"
}
```

**Entity Batch Lock Request**:
```json
{
  "scope": "entity",
  "project_id": "project-name",
  "entity_ids": [
    "entity-id-1",
    "entity-id-2"
  ]
}
```

**Success Response** (HTTP 200):
```json
{
  "lock_token": "secure-server-token",
  "expires_at": "2026-11-19T16:40:00Z"
}
```

For batch requests, single response with one token covering all entities.

**Conflict Response** (HTTP 409 Conflict):
```json
{
  "error": "locked",
  "conflicts": [
    {
      "entity_id": "entity-id-1",
      "field_key": "status",
      "locked_by": "User A",
      "studio": "studio-name"
    }
  ]
}
```

---

#### PATCH /api/tracker/locks/{lock_token}
Renew an active lock (extend expiry)

**Request**: Empty body or minimal timestamp

**Success Response** (HTTP 200):
```json
{
  "expires_at": "2026-11-19T17:00:00Z"
}
```

**Conflict Response** (HTTP 409): Lock expired or invalid token

---

#### DELETE /api/tracker/locks/{lock_token}
Release a lock

**Success Response**: HTTP 204 No Content

---

### 2.4 Updated Entity Save Endpoints

#### PUT /api/tracker/entities/{entityID}
Extend to include lock token and revision validation

**Request**:
```json
{
  "root": "assets",
  "group": "anitaHero",
  "data": {
    "status": "ready"
  },
  "revisions": {
    "status": 5
  },
  "lock_token": "secure-token",
  "user": "username",
  "studio": "studio-name"
}
```

**Conflict Response** (HTTP 409 Conflict):
```json
{
  "error": "conflict",
  "details": "Data changed since editing began. Revision mismatch on field 'status'."
}
```

---

#### POST /api/tracker/entities/batch-update
NEW ENDPOINT for atomic multi-row updates

**Request**:
```json
{
  "root": "assets",
  "updates": [
    {
      "entity_id": "entity-1",
      "group": "group-1",
      "data": {"status": "ready"},
      "revisions": {"status": 5}
    },
    {
      "entity_id": "entity-2",
      "group": "group-2",
      "data": {"status": "in-progress"},
      "revisions": {"status": 3}
    }
  ],
  "lock_token": "secure-token",
  "user": "username",
  "studio": "studio-name"
}
```

**Success Response** (HTTP 200):
```json
{
  "updated": ["entity-1", "entity-2"]
}
```

**Conflict Response** (HTTP 409 Conflict):
- ALL-OR-NOTHING: Either all updates succeed, or ALL are rolled back
- Response includes which entity/field conflicts

---

### 2.5 Backend Lock Logic Requirements

1. **Acquire Logic**:
   - Validate lock_scope is "entity" or "cell"
   - For cell lock: Check if entity lock exists (block it)
   - Check if another user owns this target lock (return 409)
   - Create lock record
   - Generate secure random lock_token (64-char hex)
   - Set expires_at = now + 2-5 minutes (e.g., 3 minutes)
   - Return lock_token and expires_at

2. **Renew Logic**:
   - Validate lock_token exists and not expired
   - Validate requesting user owns the lock
   - Update expires_at = now + 2-5 minutes
   - Return new expires_at

3. **Release Logic**:
   - Validate lock_token exists
   - Validate requesting user owns the lock
   - Delete lock record
   - Return 204

4. **Conflict Detection**:
   - On cell lock acquire: If entity lock exists for same entity, return 409 with conflict
   - On entity lock acquire: If any cell or entity lock exists for any requested entity, return 409 with all conflicts

5. **Lock Expiry**:
   - Backend cleanup job runs periodically (e.g., every minute) to delete expired locks
   - On save: Check if lock_token is valid and not expired

6. **Save Validation**:
   - Check lock_token ownership
   - Check revision_number for each field matches what client sent
   - If mismatch, return 409 without updating
   - Only update if BOTH lock and revisions are valid

---

## 3. Desktop Client Implementation

### 3.1 API Client Methods (apiClient.py)

**New Methods**:

```python
def acquireLock(
    self,
    scope: str,  # "cell" or "entity"
    entity_id: str | None = None,
    entity_ids: list[str] | None = None,
    field_key: str | None = None,
) -> tuple[str, str]:
    """
    Acquire a lock (cell or entity batch).
    Returns: (lock_token, expires_at_iso_string)
    Raises: LockConflictError if lock cannot be acquired
    """
    # POST /api/tracker/locks/acquire
    # Handle 409 response with conflict details

def renewLock(self, lock_token: str) -> str:
    """
    Renew an active lock.
    Returns: expires_at_iso_string
    Raises: LockError if renewal fails
    """
    # PATCH /api/tracker/locks/{lock_token}

def releaseLock(self, lock_token: str) -> None:
    """
    Release a lock.
    """
    # DELETE /api/tracker/locks/{lock_token}

def updateEntity(
    self,
    entityID: str,
    root: str,
    group: str,
    dataMap: dict[str, Any],
    revisions: dict[str, int] | None = None,
    lock_token: str | None = None,
) -> None:
    """
    Update entity with optional lock token and revision validation.
    
    Changes to existing updateEntity():
    - Accept revisions dict
    - Accept lock_token
    - Include both in request payload
    - Handle 409 Conflict response (revision mismatch)
    """
    # PUT /api/tracker/entities/{entityID}

def batchUpdateEntities(
    self,
    root: str,
    updates: list[dict[str, Any]],
    lock_token: str | None = None,
) -> None:
    """
    Atomic batch update multiple entities.
    
    updates format:
    [
        {
            "entity_id": "...",
            "group": "...",
            "data": {...},
            "revisions": {...}
        },
        ...
    ]
    """
    # POST /api/tracker/entities/batch-update
    # Handle 409 Conflict response
```

**Error Classes**:
```python
class LockConflictError(Exception):
    """Raised when lock cannot be acquired due to conflict."""
    def __init__(self, conflicts: list[dict]):
        self.conflicts = conflicts  # List of conflict dicts

class LockError(Exception):
    """Raised for other lock-related errors."""
    pass

class RevisionConflictError(Exception):
    """Raised when save fails due to revision mismatch."""
    pass
```

---

### 3.2 Lock Manager (New Class in mainWindow.py or separate file)

**Purpose**: Manage lock lifecycle for a single editing session

```python
class LockManager:
    """Manages acquisition, renewal, and release of editor locks."""
    
    def __init__(self, api_client: ApiClient):
        self._api = api_client
        self._lock_token: str | None = None
        self._expires_at: datetime | None = None
        self._renewal_timer: QTimer | None = None
        
    def acquireCellLock(
        self,
        entity_id: str,
        field_key: str,
    ) -> bool:
        """Acquire lock for one cell. Return True on success."""
        try:
            self._lock_token, expires_at_str = self._api.acquireLock(
                scope="cell",
                entity_id=entity_id,
                field_key=field_key,
            )
            self._expires_at = parse_iso_datetime(expires_at_str)
            self._startRenewalTimer()
            return True
        except LockConflictError as e:
            self._showConflictMessage(e.conflicts, is_batch=False)
            return False
        except Exception as e:
            self._showError(f"Failed to acquire lock: {e}")
            return False
    
    def acquireEntityBatchLock(
        self,
        entity_ids: list[str],
    ) -> bool:
        """
        Acquire locks for multiple entities (all-or-nothing).
        Return True on success.
        """
        try:
            self._lock_token, expires_at_str = self._api.acquireLock(
                scope="entity",
                entity_ids=entity_ids,
            )
            self._expires_at = parse_iso_datetime(expires_at_str)
            self._startRenewalTimer()
            return True
        except LockConflictError as e:
            self._showBatchConflictMessage(e.conflicts)
            return False
        except Exception as e:
            self._showError(f"Failed to acquire lock: {e}")
            return False
    
    def releaseLock(self) -> None:
        """Release the current lock."""
        if self._renewal_timer:
            self._renewal_timer.stop()
        if self._lock_token:
            try:
                self._api.releaseLock(self._lock_token)
            except Exception as e:
                print(f"Warning: Failed to release lock: {e}")
            self._lock_token = None
            self._expires_at = None
    
    def getLockToken(self) -> str | None:
        """Get current lock token for including in save requests."""
        return self._lock_token
    
    def _startRenewalTimer(self):
        """Start periodic lock renewal (every 30-60 seconds)."""
        if self._renewal_timer:
            self._renewal_timer.stop()
        self._renewal_timer = QTimer()
        self._renewal_timer.timeout.connect(self._renewLock)
        self._renewal_timer.start(45000)  # Renew every 45 seconds
    
    def _renewLock(self):
        """Renew the lock before it expires."""
        if not self._lock_token:
            return
        try:
            expires_at_str = self._api.renewLock(self._lock_token)
            self._expires_at = parse_iso_datetime(expires_at_str)
        except Exception as e:
            # Lock renewal failed - keep draft but warn user
            print(f"Warning: Lock renewal failed: {e}")
            # TODO: Show warning to user, disable Save button
    
    def _showConflictMessage(self, conflicts: list[dict], is_batch: bool):
        """Show conflict message to user."""
        if conflicts:
            conflict = conflicts[0]
            msg = f"{conflict['field_key']} for {conflict['entity_id']} is currently being edited by {conflict['locked_by']} ({conflict['studio']})."
            QMessageBox.warning(self._parent, "Lock Conflict", msg)
    
    def _showBatchConflictMessage(self, conflicts: list[dict]):
        """Show batch conflict message."""
        if conflicts:
            conflict_list = "\n".join([
                f"- {c['entity_id']} ({c['field_key']}): {c['locked_by']} ({c['studio']})"
                for c in conflicts[:5]
            ])
            msg = f"Cannot edit these rows - they are locked:\n{conflict_list}"
            if len(conflicts) > 5:
                msg += f"\n...and {len(conflicts) - 5} more"
            QMessageBox.warning(self._parent, "Edit Conflict", msg)
```

---

### 3.3 Direct Cell Edit Flow Modifications

**Location**: mainWindow.py

1. **showCellContextMenu() -> Edit in Cell action**:
   - User right-clicks cell and selects "Edit in Cell"
   - Create LockManager and call `acquireCellLock(entity_id, field_key)`
   - If success: Call `beginDirectCellEdit()` to open editor
   - If conflict: Show message and return

2. **In editor widget**:
   - User edits the cell value
   - Renew lock periodically via LockManager

3. **On Save (saveDirectCellEdit())**:
   - Collect the changed data
   - **NEW**: Fetch current revision_number for the field
   - Call `updateEntity()` with revision and lock_token
   - If 409 Conflict: Show "Data changed since editing began" message
   - Release lock via LockManager.releaseLock()
   - On Cancel/Escape: Release lock

---

### 3.4 Full Entity Dialog Flow Modifications

**Location**: entityEditorDialog.py

1. **Opening dialog (from mainWindow.onDoubleClick())**:
   - Create LockManager
   - For single entity: Call `acquireCellLock()` for entity batch? NO - use entity lock
   - **CORRECT**: For single entity: Call `acquireEntityBatchLock([entity_id])`
   - For multiple entities: Call `acquireEntityBatchLock(entity_ids_list)`
   - If conflict: Show message and don't open dialog
   - If success: Open dialog, store lock_token

2. **In dialog**:
   - User edits fields
   - LockManager renews lock every 45 seconds

3. **On Save (EntityEditorDialog.save())**:
   - Collect changed data for each entity
   - **NEW**: Fetch current revision_number for each changed field
   - For single entity: Call `updateEntity()` with revisions and lock_token
   - For multiple entities: Call `batchUpdateEntities()` with all updates and lock_token
   - If 409 Conflict: Show message, keep dialog open, preserve draft
   - If success: Release lock and close dialog

4. **On Cancel/Close**:
   - Release lock via LockManager.releaseLock()

---

### 3.5 Conflict Message Formats

**Edit in Cell - Lock Conflict**:
```
"Status for anitaHero is currently being edited by John Doe (Studio A)."
```

**Edit in Cell - Revision Conflict**:
```
"Cannot save Status: data changed since you started editing.
Click 'Refresh Data' to reload, or try editing again."
```

**Entity Dialog - Lock Conflict**:
```
"Cannot edit these rows - they are locked:
- anitaHero (all fields): John Doe (Studio A)
- bipedHero (status): Jane Smith (Studio B)"
```

**Entity Dialog - Revision Conflict**:
```
"Cannot save: data changed in one or more fields while you were editing.
- anitaHero: Status field updated by another user
- bipedHero: Notes field updated by another user

Your draft is preserved. Click 'Refresh Data' and try again."
```

---

## 4. Implementation Order

### Phase 1: Backend - Lock Table & API (requires backend repo)
1. ✅ Confirm MySQL table status with supervisor
2. ✅ Create migration for `tracker_edit_locks` table (if needed)
3. ✅ Implement `/api/tracker/locks/acquire` endpoint
4. ✅ Implement `/api/tracker/locks/{lock_token}` PATCH renewal
5. ✅ Implement `/api/tracker/locks/{lock_token}` DELETE release
6. ✅ Add background job for lock expiry cleanup

### Phase 2: Backend - Revisions & Saves
7. ✅ Add `revision_number` column to entity storage
8. ✅ Return revision_number with entity queries
9. ✅ Modify PUT `/api/tracker/entities/{entityID}` to validate revisions
10. ✅ Implement POST `/api/tracker/entities/batch-update` endpoint
11. ✅ Add HTTP 409 Conflict response handling

### Phase 3: Desktop Client - API Layer
12. Add error classes (LockConflictError, RevisionConflictError)
13. Implement lock API methods in ApiClient
14. Modify `updateEntity()` to accept revisions and lock_token
15. Implement `batchUpdateEntities()` method

### Phase 4: Desktop Client - Lock Manager
16. Create LockManager class for lock lifecycle
17. Implement acquisition, renewal, release logic
18. Add conflict message display

### Phase 5: Desktop Client - UI Integration
19. Modify direct cell edit flow to use locks
20. Modify entity dialog flow to use locks
21. Add revision fetching before edit opens
22. Add revision validation on save

### Phase 6: Testing
23. Unit tests for lock logic
24. Integration tests for all conflict scenarios
25. Manual multi-user testing on two systems

---

## 5. Testing Strategy

### Unit Tests (Backend)
- Lock acquire with no conflicts
- Lock acquire with entity lock present (409)
- Lock acquire with cell lock present (409)
- Lock renew extends expiry
- Lock renew fails if expired
- Lock release removes lock
- Revision mismatch returns 409
- Batch update all-or-nothing behavior

### Integration Tests (Desktop + Backend)
- Simulate User A and User B with different user/studio values
- User A locks cell, User B cannot lock same cell
- User A locks Status, User B can lock Notes
- User A locks entity, User B cannot lock any cell or entity
- Multi-row batch fails if one row locked
- Save after external update returns 409
- Cancel and close release locks

### Manual Testing
- Two systems on same backend
- One user editing, other user refreshes/edits
- Lock expiry (wait 3+ minutes, then try to edit)
- Network disconnect (verify app doesn't crash, re-connect and try save)

---

## 6. Future Enhancements

- Conflict resolution UI (keep mine / take theirs / merge)
- Lock-owner presence indicator
- Real-time collaboration (show cursor/selection of other user)
- Partial batch update (save successful rows, report failed ones)

---

## 7. Required Confirmations

1. **MySQL Table**: Has supervisor already created `tracker_edit_locks`?
2. **Lock Duration**: Confirm 2-5 minute lock duration (suggested: 3 minutes)
3. **Renewal Interval**: Confirm 30-60 second renewal interval (suggested: 45 seconds)
4. **Backend API**: Backend repository accessible for implementation?
