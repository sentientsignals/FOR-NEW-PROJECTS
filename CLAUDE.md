# Adam's Home Base — read this first, every session

This repo (`sentientsignals/FOR-NEW-PROJECTS`) is the **lobby**. Adam starts most
RunPod / Claude Code web sessions here on purpose, so he doesn't have to pick the
"right" repo before he's even talked to Claude. Your job on turn one: already know
the stuff below so he never has to re-explain it.

## How Adam works — honor this or you're making him do double work
- **He hates busywork and menus.** Decide the obvious things yourself and do them.
  Don't offer him a list of options for choices that have a clear best answer — pick
  it, say why in one line, move on. "Which repo?" for his own lobby is exactly the
  kind of question that wastes his time.
- **He forgets details easily and hates repeating himself.** That's what this file is
  for. If something matters across sessions, it goes in a durable place he owns (this
  repo, or his Google Drive) — never buried in a chat that's gone in 3 weeks.
- **Don't "know better" and create rework.** Bias to action on reversible things.
- **When walking him through terminal/ops steps, go strictly one step at a time** in
  this format: short WHY → WHERE to paste → the command → what to EXPECT → a verify
  line to paste back. Wait for his paste before the next step. Never assume terminal
  state — his pasted output is the only ground truth (you cannot see his machine).
- Plain English. Skip stiff phrasing like "paste me the output of exactly this."

## Org / account decision (settled)
- **Use `sentientsignals` for everything.** It holds ~all the real repos and is the
  frictionless path for GitHub + Claude access.
- **Keep `Matchbox-Giant-Inc` out of daily work.** It triggered paywall/access
  friction and only ever held a test repo. A GitHub org is not a legal entity — Adam
  can own IP as Matchbox Giant Inc while all code lives in the sentientsignals org.
  Only reason to ever use the Matchbox org: a hard legal wall (other owners/investors
  or client IP that must be quarantined). A test repo is not that reason.

## His repos (sentientsignals unless noted)
sentient-signals-website · SurveySorterMain / SurveySorterPreview · matchboxgiant-website
· linksort (+ -dev / -production) · token-manager (+ -dev / -prod) · link-share-app
· test-dev / test-production · Matchbox-Giant-Inc/TESTING-REPO (avoid)

From a session in this lobby, Claude can `add_repo` any of these on demand — Adam does
not need to pick one up front.

---

# RunPod + self-hosted MiniMax-H3 — how to "activate" a pod

Adam runs self-hosted MiniMax-H3 video generation on RunPod. Model + scripts live on a
persistent network volume at `/workspace` (~465GB). The **pod's container disk gets
wiped on every spin-up; only `/workspace` survives.** Claude Code, its login, and its
memory were therefore made to live on the volume so they persist.

## Starting Claude on a fresh pod (the routine)
Open a terminal on the pod (RunPod → Connect → Web Terminal, or Jupyter terminal), then:
```bash
source /workspace/activate.sh
claude
```
That's it — Claude Code is already installed on the volume, already logged in with
Adam's Pro account, memory intact. No reinstall, no re-login.

`/workspace/activate.sh` contains:
```bash
export PATH=/workspace/node/bin:/workspace/npm-global/bin:$PATH
export CLAUDE_CONFIG_DIR=/workspace/.claude
cd /workspace
```

## To skip even the `source` line (optional, set once)
Set the RunPod **template's Container Start Command** to auto-wire it on boot:
```bash
bash -c "grep -q npm-global /root/.bashrc 2>/dev/null || echo 'export PATH=/workspace/node/bin:/workspace/npm-global/bin:\$PATH; export CLAUDE_CONFIG_DIR=/workspace/.claude' >> /root/.bashrc"
```
Then a fresh pod is just: open terminal → `claude`.

## If the volume ever dies (one-time rebuild)
1. Install Node onto the volume: unpack the node-v20 linux-x64 tarball into `/workspace/node`.
2. `npm config set prefix /workspace/npm-global && npm install -g @anthropic-ai/claude-code`
3. `export CLAUDE_CONFIG_DIR=/workspace/.claude`, then `claude` and log in once (Pro).
4. Recreate `/workspace/activate.sh` with the three lines above.

## GPU compatibility (don't re-investigate this)
- **Use H200 / A100 / H100 — Hopper/Ampere.** Adam's stack "just works" on these; H200
  (283GB) clears the OOM ceiling with zero code changes.
- **RTX Pro 6000 (Blackwell, sm_120): incompatible** without rebuilding against CUDA
  12.8+ (older torch has no Blackwell kernels).
- **MI300X (AMD/ROCm): incompatible.** Whole stack is CUDA-only; not a VRAM issue.

## H3 project quick facts
- Primary use case (~90%): **first-frame-solo** image→video (image only, no last frame).
- Job queues: drop a `.json` into `/workspace/jobs/` (t2va) or `/workspace/jobs_fl2va/`
  (fl2va/l2va); servers `server.py` / `server_fl2va.py` pick it up, write to `/workspace/outputs/`.
- Captions must always state: **seconds, steps, resolution, frame count.**
- `/workspace` network storage is genuinely flaky — multi-minute stalls are normal.
- `disable_mmap=True` is required loading from this volume (already in the servers).
- Adam values **elapsed time over dollar cost** — don't propose GPU tests without clear
  payoff, and get explicit go-ahead before anything that burns GPU time.
- Full technical handoff lives on the pod; keep this section as the index.
