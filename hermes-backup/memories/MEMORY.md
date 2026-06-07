Working Memory — Mozart's Projects
==================================

VPS/shared infra:Hetzner VPS mchetzner, Ubuntu 24.04, Tailscale 100.121.180.93. Production stack uses Docker Swarm via EasyPanel. Traefik owns ports 80/443. n8n, Chatwoot, and Evolution API are production services. Inside the VPS, services must use internal Docker URLs such as http://n8n\_n8n:5678 and http://evoapi\_evolution-api:8080, not public EasyPanel hostnames.

Project map:

*   fitness-coaching-system — markdown-based coaching knowledge system for Rafa/Mozart; extraction → review → promoted knowledge.
    
*   \[04\] Marketing Assistant — marketing/content/campaign production for Rafa and Mozart Coach; brand voice, captions, reels, carousels, Q2 handoffs.
    
*   Q2-VIDEO EDITOR — reel/video production system using FFmpeg/Remotion/Python workflows.
    
*   \[03\] Business Analysis Workspace — coaching business analysis, offers, forms, acquisition, reactivation.
    
*   Rafa\_Website\_LandingPage — live static Astro/Vercel site for Rafa, with JotForm + WhatsApp handoff.
    
*   WA\_Agent\_School — Brazilian music school WhatsApp assistant pilot; PT-BR only; not live yet.
    
*   Web\_WA\_Service\_Product — strategy/productization layer for website + WhatsApp assistant services.
    
*   Recruitment\_Desk\_OS — recruitment operating system for Built Environment BD, accounts, transcripts, market intelligence.
    

Global routing rule:For any project folder, read CLAUDE.md first, then CONTEXT.md, then the relevant workflow/stage/account file. Do not bulk-load archives, inboxes, media folders, raw transcripts, or client data unless Mozart explicitly asks.

Boundaries:Keep Rafa, Mozart Coach, recruitment, and client service-product work separate. Treat client names, WhatsApp numbers, lead lists, call transcripts, candidate data, body/child photos, and private business records as sensitive. Never invent testimonials, metrics, prices, proof, market intel, or current platform facts.