Issue: User j.smith locked out of corporate account before a scheduled meeting.

Checks Performed: Verified user identity (simulated HR/manager callback check). Opened Active Directory Users and Computers (AD UC) and confirmed account status showed as Locked Out.

Root Cause: Exceeded maximum invalid login attempts.

Fix Applied: Unlocked the account, issued a temporary password, and enabled "User must change password at next logon" to maintain security compliance.

Verification: Confirmed user can sign in and set a new password. Status: Resolved.
