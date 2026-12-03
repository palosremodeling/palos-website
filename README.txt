PALOS REMODELING — editable website

1. Create a private GitHub repository named palos-remodeling. Upload the contents of this ZIP (not the outer folder) to the main branch.
2. In admin/config.yml replace YOUR-GITHUB-USERNAME/palos-remodeling with your actual repository owner/name.
3. In Netlify import that GitHub repository as a site. No build command; publish directory is . (repository root).
4. Configure GitHub OAuth for Decap CMS using Netlify's OAuth provider setup (if available for your account). Create a GitHub OAuth app with callback https://api.netlify.com/auth/done, then enter its client ID and secret in Netlify's OAuth provider settings. Keep secrets out of the repository. If unavailable, use a supported external Decap GitHub OAuth proxy and configure its base_url/auth_endpoint. See https://decapcms.org/docs/github-backend/ and https://decapcms.org/docs/external-oauth-clients/.
5. Add palosremodeling.com as a custom domain in Netlify and follow its DNS instructions in GoDaddy. Preserve any existing mail DNS records.
6. Visit https://palosremodeling.com/admin/ and sign in with an authorized GitHub account. Only grant repository write access to trusted editors. Edit Website content > Manage website, then publish. Netlify redeploys from GitHub.
7. Verify login, photo upload, publish, mobile layout and contact links before announcing the site. The estimate form opens an email app; it is not a server-side submission form.

The admin integration is prepared but not activated or live-tested. Hosting and OAuth availability depend on provider account settings. Existing photos and labels are preserved; the kitchen rendering is labeled Proposed design.
