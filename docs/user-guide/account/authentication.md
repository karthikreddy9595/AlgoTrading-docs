# Authentication

Learn about login methods, session management, and security features.

---

## Login Methods

### Email & Password

1. Enter your registered email
2. Enter your password
3. Click **Sign In**

### Google Sign-In

1. Click **Continue with Google**
2. Select your Google account
3. You're automatically logged in

---

## Session Management

### Access Tokens

AlgoTrading uses JWT (JSON Web Tokens) for authentication:

- **Access Token** - Valid for 30 minutes
- **Refresh Token** - Valid for 7 days

Tokens are automatically refreshed in the background. You won't notice any interruption during normal usage.

### Multiple Devices

You can log in from multiple devices simultaneously. Each device maintains its own session.

### Session Expiry

Your session expires when:

- You explicitly log out
- Refresh token expires (7 days of inactivity)
- Password is changed
- Account is suspended

---

## Security Features

### Two-Factor Authentication (2FA)

!!! info "Coming Soon"
    Two-factor authentication will be available in a future update.

### Login Notifications

Receive notifications for:

- New device logins
- Unusual login locations
- Failed login attempts

Configure in **Settings** > **Security**.

### Password Reset

If you forget your password:

1. Click **Forgot Password** on the login page
2. Enter your registered email
3. Check your email for reset link
4. Create a new password

Reset links expire after 1 hour.

---

## Best Practices

!!! tip "Security Tips"
    - Use a unique, strong password
    - Don't share your login credentials
    - Log out on shared devices
    - Enable login notifications
    - Regularly review active sessions

---

## Troubleshooting

### "Invalid credentials" Error

- Verify email and password are correct
- Check for caps lock
- Try password reset if unsure

### "Account locked" Error

After 5 failed login attempts, your account is temporarily locked for 15 minutes.

### "Session expired" Error

Your session has ended. Simply log in again.

---

## Related Topics

- [Registration](registration.md)
- [Profile Management](profile.md)
