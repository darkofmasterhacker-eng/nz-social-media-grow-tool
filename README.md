# Nawab Social Hack
**Developer: Nawab Zada Hacker☠️🦅**

## Features
- WhatsApp channel lock (must follow 3 channels to unlock)
- User registration & login (Firebase Auth)
- 20 Social Media Hacks with VIP fake login pages
- Target link generator
- Captured credentials → user dashboard + admin panel
- Hidden Admin Panel (not /admin)
- Dark theme + matrix background
- IP, device, timestamp tracking

## Firebase Config
Already set to project `nz-rat`.

## Database Rules (Realtime Database)
Go to Firebase Console → Realtime Database → Rules → paste this:

```json
{
  "rules": {
    "users": {
      "$uid": {
        ".read": "auth != null && auth.uid == $uid",
        ".write": "auth != null && auth.uid == $uid"
      },
      ".read": "auth != null"
    },
    "links": {
      ".read": true,
      ".write": "auth != null"
    },
    "catches": {
      ".read": "auth != null",
      ".write": true
    },
    "visitors": {
      ".read": "auth != null",
      ".write": true
    }
  }
}
```

Also enable **Authentication → Email/Password**.

## Admin Panel
Hidden path: `/nxz-panel-9f2k/`

Example: `https://your-domain.vercel.app/nxz-panel-9f2k/`

Login with any Firebase Auth user (create one in Firebase Console → Authentication → Users → Add user).

## Deploy
```bash
# push to github then
npx vercel
```

Or drag-drop the folder on Vercel / Netlify.

## Flow
1. User opens tool → Lock screen
2. Follow 3 WhatsApp channels → Verify → Unlock
3. Register / Login
4. Select service → Generate link → Share
5. Target opens fake page → credentials saved
6. Data visible in dashboard + hidden admin panel
