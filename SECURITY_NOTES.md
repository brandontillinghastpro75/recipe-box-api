2026-12-23 — Anonymous DELETE on /recipes/2


Method/Path: DELETE /recipes/2
Requester: Anonymous (no auth headers, no login)
Command: curl -X DELETE http://127.0.0.1:5000/recipes/2
Observed behavior: Request succeeded; a follow-up GET /recipes/2 returned {"error": "recipe not found"}.
Why this is a problem: Any unauthenticated caller who knows a recipe ID can permanently delete that recipe, which makes the API unreliable and unsafe for real users.

2026-12-23 — Anonymous GET on `/recipes` returns private data
- **Method/Path:** `GET /recipes` 
- **Requester:** Anonymous (no auth headers, no login) 
- **Command:** `curl -i http://127.0.0.1:5000/recipes` 
- **Observed behavior:** Response `200 OK` with a JSON array of all recipes, including `"Secret family hot sauce"` where `is_public` is `false`. 
- **Why this is a problem:** Any unauthenticated caller can read all stored recipes, including ones marked non-public, so private recipe data is fully exposed.

---

2026-12-23 — Anonymous PATCH on `/recipes/2`

- **Method/Path:** `PATCH /recipes/2`
- **Requester:** Anonymous (no auth headers, no login)
- **Command:** `curl -X PATCH http://127.0.0.1:5000/recipes/2 -H "Content-Type: application/json" -d '{"title": "Hacked overnight oats"}'`
- **Observed behavior:** Response returned the updated recipe with `"title": "Hacked overnight oats"`. A follow-up `GET /recipes/2` showed the new title persisted.
- **Why this is a problem:** Any unauthenticated caller who knows a recipe ID can modify stored recipe data, making the API vulnerable to defacement and malicious changes.