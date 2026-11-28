# Deployment

The [team plan](TEAM_PLAN.md) puts the Next.js frontend on Vercel, the Express API and Socket.IO on Render, MongoDB on Atlas, and listing photos on Cloudinary. GitHub Actions runs CI before changes merge into `main`.

The browser sends `/api` requests to Vercel. Next.js forwards those requests to Render so the session cookie stays first-party. The browser connects directly to Render for Socket.IO using a ticket issued by the authenticated API. Atlas stores application data and sessions.

## First deployment

1. In Atlas, create the application database and a database user with read and write access to it. Include the database name in the connection URI. In Atlas Network Access, allow the outbound IP ranges listed for the Render service. Use the ranges for the service's region if the service is still being created.
2. In Cloudinary, obtain the cloud name, API key, and API secret for the production environment.
3. In Render, create a Blueprint from [`render.yaml`](../render.yaml) on the approved release branch. Enter `MONGODB_URI`, `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`, and `CLIENT_URL`. Use the intended Vercel HTTPS origin for `CLIENT_URL`, without a trailing slash. If Vercel assigns a different hostname, update `CLIENT_URL` in Render and redeploy. Render generates `SESSION_SECRET` and supplies `PORT`.
4. Wait for `https://<render-host>/api/health` to return HTTP 200. The server starts listening after its initial MongoDB connection succeeds.
5. In Vercel, import the same GitHub repository. Choose Next.js, set the root directory to `client`, use Node.js 22, and select the approved production branch. Set the following Production environment variables before building.

   | Variable | Value |
   | --- | --- |
   | `API_SERVER_URL` | `https://<render-host>` |
   | `NEXT_PUBLIC_SOCKET_URL` | `https://<render-host>` |

   Leave `NEXT_PUBLIC_API_URL` unset so browser API calls use the same-origin rewrite. Use the stable Vercel domain for testing sign-in and chat. The backend accepts browser writes only from the configured `CLIENT_URL` origin.

6. Check `https://<vercel-host>/api/health`, then sign in and reload to verify the session. Create a listing with a photo and check that the photo loads. With two test accounts in separate browser sessions, send a chat message and confirm that the recipient sees the message and notification without refreshing.

Provider references include [Render Blueprints](https://render.com/docs/blueprint-spec), [Render outbound IPs](https://render.com/docs/outbound-ip-addresses), and [Vercel monorepo setup](https://vercel.com/docs/monorepos).
