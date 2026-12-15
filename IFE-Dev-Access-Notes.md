# IFE Dev Access Notes

Two guides: running the app locally with Keycloak (dev only), and getting admin and issuer access on STG.

---

## 1. Local Keycloak for stable dev logins

You can develop against a local Keycloak instead of Ping AIC. **This is for dev only.**

### Start everything with one command (from the repo root)

- macOS/Linux:

  ```bash
  ./run-local-kc.sh
  ```

- Windows:

  ```powershell
  powershell -ExecutionPolicy Bypass -File .\run-local-kc.ps1
  ```

> The PowerShell script has not been tested yet.

The script:

1. Starts Postgres and Keycloak.
2. Waits until Keycloak is ready.
3. Starts the backend (Maven) and the GUI (Vite) with the Keycloak configs.

Ctrl+C stops the backend and GUI and restores `env.json`. The containers keep running.

### Sign in

Open <http://localhost:5173> and sign in with just a username (no password):

| Username | Role |
|---|---|
| `efiadmin` | `IFE_EFI_ADMIN` |
| `issueruserfortum` | `IFE_ISSUER_USER` |

### Good to know

- The GUI and backend use `env_kc.json` and `application_kc.yaml`, so your normal Ping config is untouched.
- Users and claims are defined in `ife-service/keycloak/ife-realm.json`. Use the AI prompt from `KEYCLOAK-README.md` to add users, then apply with:

  ```bash
  docker compose restart keycloak
  ```

  **There is no need to commit those users to Git.**
- The Keycloak admin console is at <http://localhost:8180> (`admin` / `admin`).
- **Never commit the Keycloak version of `env.json`.**

Full details, manual steps and the prompt for adding new users are in `KEYCLOAK-README.md` in the repo root.

### Getting started

Pull the latest from the `develop` branch. If something is not working, ask Joni Ahlroth.

---

## 2. Admin and Fortum issuer user access on STG

Steps (from Jyrki Peltoniemi) to get access as admin and as a Fortum issuer user on STG:

1. Get permissions to STG3 in the existing User Access Management (UAM) from Joni, for your existing user on STG3.
2. Change the password when you log in to STG3.
3. Add the role `IFE_EFI_ADMIN` to your user.
4. You can now log in to IFE STG with that user.
5. Create another user specific to one organization (here: Fortum).
6. Give it the role `IFE_ISSUER_USER`.
7. Link it to the organization (here: Fortum; search works by ID or name).
8. You can now log in to IFE STG as that user and see only Fortum.
