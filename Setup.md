### Setup Requirements
- [Deno 2.x](https://deno.land)
- [Tauon Music Player](https://github.com/Taiko2k/Tauon) with HTTP API enabled on `http://localhost:7814`

### Local Development
1. Start the API locally
`API_KEY=devkey deno task dev`
2. Run the local poller
`API_KEY=devkey DEPLOY_URL=http://localhost:8000 deno task poll`
3. View the widget

| Endpoint | Description |
|----------|-------------|
| /now-playing.svg | SVG widget |
| /preview | HTML preview page |
| /api/now-playing | Debug JSON |

---

### Deploying to Deno Deploy
1. Create an API key
    
   `openssl rand -hex 32`
   
   `1ecbc9f5a056d57e52f080be52638a95054ba10c7f583ad18e0a6a4d7f184542`

2. Create a Deploy project

   You can use the following command to get an interactive wizard for creating a deno deploy project.
   
    `deno deploy create`

   Or you can use a command like this

    `deno deploy create --org org-name --app tauon-now-playing --source github --owner github-username --repo github-repo-name`

3. Set the API key on Deploy

   `deployctl env set API_KEY <your-secret> --project=tauon-now-playing`

4. Deploy

   `deno task deploy`

5. Create a KV database
   
   In the Deno Deploy dashboard:
    - Open the project
    - Go to KV
    - Create a new KV database
    - Bind it to the project

6. Run the local poller
   
   `API_KEY=<your-secret> DEPLOY_URL=https://<project>.deno.dev deno task poll`
---
### Add to GitHub README

`![Now Playing](https://<project>.deno.dev/now-playing.svg)`
