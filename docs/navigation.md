# FlowTask Navigation Map

## Screens and access

| Screen | Path | Access | Signed-out destination |
| :--- | :--- | :--- | :--- |
| Root | `/` | public (redirects) | `/login` (redirects to `/tasks` if signed in) |
| Login | `/login` | public | stay here |
| Register | `/register` | public | stay here |
| My Jobs / Errands (Task List) | `/tasks` | signed-in only | `/login` |
| Add Job / Errand (Create Form) | `/tasks/new` | signed-in only | `/login` |
| Job Details | `/tasks/:id` | signed-in only | `/login` |
| Edit Job | `/tasks/:id/edit` | signed-in only | `/login` |
| Profile | `/profile` | signed-in only | `/login` |
| Not Found | `*` | public | stay here (show Not Found page with link back to `/tasks` or `/login`) |

---

## Outgoing navigation

### Screen: Root – `/`
Outgoing navigation:
- Automatically redirect when signed in → `/tasks`
- Automatically redirect when signed out → `/login`

### Screen: Login – `/login`
Outgoing navigation:
- Submit valid login credentials → `/tasks`
- Click **Register** / **Create an account** → `/register`
- Submit invalid credentials / network error → stays on `/login` (shows error message)

### Screen: Register – `/register`
Outgoing navigation:
- Submit valid registration → `/tasks` (or `/login` if login is required after signup)
- Click **Log in** / **Already have an account?** → `/login`
- Validation or server error → stays on `/register` (shows error message, keeps input intact)

### Screen: My Jobs / Errands (Task List) – `/tasks`
Outgoing navigation:
- Click **+ Add Job / Errand** → `/tasks/new`
- Click a job title → `/tasks/:id`
- Click **Edit** on a job row → `/tasks/:id/edit`
- Click **Profile** / display name in the header → `/profile`
- Click **Log Out** in the header → `/login`
- Click the **checkbox** (toggle done/undo) → stays on `/tasks` (updates in place)
- Click **Delete** (after confirming) → stays on `/tasks` (removes item from list)
- Click **Previous** / **Next** pagination → stays on `/tasks` (updates current page)
- On `401` (expired session) → `/login`

### Screen: Add Job / Errand (Create Form) – `/tasks/new`
Outgoing navigation:
- Click **Save** (on success) → `/tasks`
- Click **Cancel** or **Back to My Jobs / Errands** → `/tasks`
- Click **Profile** / display name in the header → `/profile`
- Click **Log Out** in the header → `/login`
- On `400` validation or `5xx`/network error → stays on `/tasks/new` (keeps typed input intact)
- On `401` (expired session) → `/login`

### Screen: Job Details – `/tasks/:id`
Outgoing navigation:
- Click **Edit** → `/tasks/:id/edit`
- Click **Back to My Jobs / Errands** → `/tasks`
- Click **Delete Job** (after confirming) → `/tasks`
- Click **Profile** / display name in the header → `/profile`
- Click **Log Out** in the header → `/login`
- On `401` (expired session) → `/login`
- On `403` / `404` error banner button (**Back to My Jobs / Errands**) → `/tasks`

### Screen: Edit Job – `/tasks/:id/edit`
Outgoing navigation:
- Click **Save Changes** (on success) → `/tasks/:id` (or `/tasks`)
- Click **Cancel** → `/tasks/:id`
- Click **Back to My Jobs / Errands** → `/tasks`
- Click **Delete Job** (after confirming) → `/tasks`
- Click **Profile** / display name in the header → `/profile`
- Click **Log Out** in the header → `/login`
- On `400` validation or `5xx`/network error → stays on `/tasks/:id/edit` (keeps edited input intact)
- On `401` (expired session) → `/login`
- On `403` / `404` error banner button (**Back to My Jobs / Errands**) → `/tasks`

### Screen: Profile – `/profile`
Outgoing navigation:
- Click **Back to My Jobs / Errands** → `/tasks`
- Click **Log Out** → `/login`
- Click **Save** (if updating display name, on success or error) → stays on `/profile`
- On `401` (expired session) → `/login`

### Screen: Not Found – `*`
Outgoing navigation:
- Click **Back to My Jobs / Errands** (when signed in) → `/tasks`
- Click **Go to Login** (when signed out) → `/login`