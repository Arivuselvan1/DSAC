# Robust Data Access Control System

## Overview

This document describes the authorization system that controls Vice Master access to user data. Vice Masters can only view and interact with user data that has been explicitly authorized and tagged by the Master administrator.

## System Architecture

### Core Components

1. **Authorization Module** (`src/utils/authorization.js`)
   - Manages explicit user-to-vice-master authorizations
   - Stores authorization mappings in localStorage
   - Provides functions to authorize/revoke access

2. **Storage Module** (`src/utils/storage.js`)
   - Enforces authorization checks on all data access
   - Filters data based on authorization status
   - Prevents unauthorized access at the storage level

3. **Authorization Manager UI** (`src/components/AuthorizationManager.jsx`)
   - Master interface to manage vice master authorizations
   - Visual authorization status indicators
   - Bulk authorization operations

## Access Control Rules

### Master User
- **Full Access**: Can access all user data without restrictions
- **Authorization Management**: Can authorize/revoke users for any vice master
- **No Restrictions**: Can view, edit, delete any user's data

### Vice Master User
- **Restricted Access**: Can only access explicitly authorized users
- **No Master Access**: Cannot access master user's data (hard restriction)
- **Filtered Views**: All data views show only authorized users
- **Authorization Required**: Must be explicitly authorized by master for each user

### Regular Users
- **Self-Only Access**: Can only access their own data
- **No Admin Functions**: Cannot view or manage other users

## Authorization Data Structure

```javascript
{
  "viceMasterId1": ["userId1", "userId2", "userId3"],
  "viceMasterId2": ["userId1", "userId4"],
  // Each vice master has an array of authorized user IDs
}
```

## Key Features

### 1. Explicit Authorization
- Master must explicitly tag users for each vice master
- No default access - vice masters start with zero authorized users
- Granular control per vice master

### 2. Authorization Management
- **Authorize Individual Users**: Master can authorize specific users for a vice master
- **Bulk Authorization**: Master can authorize all users at once
- **Revoke Access**: Master can revoke access to specific users
- **Revoke All**: Master can remove all authorizations for a vice master

### 3. Automatic Cleanup
- When a user is deleted, they are automatically removed from all vice master authorizations
- When a vice master is demoted, all their authorizations are removed
- Prevents orphaned authorization entries

### 4. Data Filtering
- All storage operations check authorization before returning data
- Vice masters only see courses/sessions from authorized users
- Statistics only include authorized users' data
- Admin panel only shows authorized users

### 5. Security Enforcement
- Authorization checks at multiple levels:
  - Storage layer (data access)
  - UI layer (component rendering)
  - API layer (function calls)
- No bypass mechanisms for vice masters

## Usage Flow

### For Master Administrator

1. **Promote User to Vice Master**
   - Go to Admin Panel → Manage Users
   - Click "Promote to Vice Master" on a user
   - User becomes vice master with zero authorized users

2. **Authorize Users for Vice Master**
   - Go to Admin Panel → Manage Authorizations
   - Select a vice master
   - Check/uncheck users to authorize/revoke access
   - Or use "Authorize All" / "Revoke All" buttons

3. **View Authorization Status**
   - See count of authorized users per vice master
   - View percentage of users each vice master can access

### For Vice Master

1. **View Authorized Users**
   - Admin Panel shows only authorized users
   - Cannot see unauthorized users or master user
   - Statistics only include authorized users' data

2. **Manage Authorized Users**
   - Can view, edit, and manage courses/attendance for authorized users
   - Cannot access unauthorized users' data
   - Cannot access master user's data

## Security Guarantees

1. **Zero Default Access**: Vice masters have no access until explicitly authorized
2. **Explicit Authorization Required**: Every user must be individually authorized
3. **Master Data Protection**: Master user data is always protected from vice masters
4. **Storage-Level Enforcement**: Authorization checks happen at the lowest level
5. **No Bypass**: No way for vice masters to access unauthorized data

## Implementation Details

### Authorization Storage
- Stored in localStorage under key: `vice_master_authorizations`
- Format: `{ viceMasterId: [authorizedUserIds] }`
- Persists across sessions
- Automatically cleaned up on user/vice master deletion

### Access Control Function
```javascript
canAccessUserData(targetUserId) {
  // Master: always true
  // Vice Master: check authorization.isAuthorized(currentUserId, targetUserId)
  // Regular User: only own data
}
```

### Data Filtering
- `getCourses()`: Filters to authorized users for vice masters
- `getSessions()`: Filters to authorized users for vice masters
- `getOverallStats()`: Only includes authorized users' data
- All operations respect authorization boundaries

## Benefits

1. **Granular Control**: Master has fine-grained control over what each vice master can access
2. **Security**: No accidental data exposure - explicit authorization required
3. **Flexibility**: Different vice masters can have different authorized user sets
4. **Auditability**: Clear record of which vice master can access which users
5. **Scalability**: System works with any number of vice masters and users

