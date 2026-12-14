# Firebase rules — apply only after login works

The dashboard does not read or write Realtime Database until someone is signed in, and it does not `set()` a node until that node's first snapshot has loaded. You can paste the rules below after you have tested sign-in. Until then, leave the current rules in place.

Replace `UID1` and `UID2` with the user UIDs from **Authentication → Users** (open a user and copy **User UID**). Add another `|| auth.uid == 'UID3'` for each extra account. Firebase rules use `==`, not `===`.

```json
{
  "rules": {
    ".read": "auth != null && (auth.uid == 'UID1' || auth.uid == 'UID2')",
    ".write": "auth != null && (auth.uid == 'UID1' || auth.uid == 'UID2')"
  }
}
```

These root rules cover both `clinica_v3` and `clinica_privado`.

## Steps

1. **Authentication → Sign-in method**: enable **Email/Password**. Create each account under **Authentication → Users → Add user**. There is no registration screen in the app.
2. Copy each **User UID** into the rules above.
3. **Authentication → Settings → Authorized domains**: add `afribeiro86-ux.github.io` (and `localhost` if it is not already there). Without this, sign-in on GitHub Pages fails before any database call.
4. Confirm sign-in on the dashboard: the login screen appears first, wrong password shows an error, a valid account loads the data, refresh keeps the session, and **Sair** returns to the login screen.
5. **Realtime Database → Rules**: paste the JSON, then **Publish**.

The Firebase console can still change rules if a UID is wrong. A denied client does not fall back to writing an empty state.

## Disable public sign-up

Accounts should only be created from the console. In **Authentication → Settings → User actions**, turn off **Enable create (sign-up)** so visitors cannot register a new email/password account. Leave the Email/Password provider enabled — that switch is what allows the accounts you created to sign in.
