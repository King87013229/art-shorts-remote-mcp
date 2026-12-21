# Realistic Art Shorts — Remote MCP

Claude connector URL after deployment: `https://YOUR-SERVICE.onrender.com/mcp`

## Deploy
1. Create a GitHub repository named `art-shorts-remote-mcp`.
2. Upload every item in this ZIP to the repository root (including Dockerfile and render.yaml).
3. Create a Render account, connect GitHub, choose New → Web Service, select this repository, Docker runtime, Free plan, then Deploy.
4. Copy the Render HTTPS hostname. In Render → Environment add `PUBLIC_BASE_URL` = that hostname. Add `HF_TOKEN` or `FAL_KEY` only if you have provider credentials and accept any charges. Save/redeploy.
5. Test `https://YOUR-SERVICE.onrender.com/health` (should show status ok).
6. Claude website → Settings → Connectors → Add custom connector → enter `https://YOUR-SERVICE.onrender.com/mcp`.

## Tools
`provider_status`; `generate_short(prompt, narration, voice_name, provider_strategy)`

## Important
This is a deployable starter, not a hosted service. No remote URL exists until you deploy it. Render free services sleep after inactivity, may restart, have limited memory and ephemeral storage; long video tasks may fail. Video generation is not guaranteed free: Hugging Face text-to-video requires Inference Providers credits; fal is pay-as-you-go. Edge TTS is online and needs internet. Never commit API keys to GitHub; add them as Render environment secrets.
