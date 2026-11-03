# SWA OS sign-in

The sign-in page for the Sunset West OS connector in Claude.

When someone connects the "SWA OS" connector, Supabase sends them to `consent.html`. They sign in with their Sunset West Google account and allow Claude to use SWA OS as them. From then on, the database's per-person rules decide what Claude can see for them.

Nothing secret is here. The project address and publishable key are public by design. The access rules live in the database.
