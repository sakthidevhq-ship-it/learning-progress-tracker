title:: Deployment fundamentals: containerise the voice bot with Podman
type:: practice
state:: collected
ingested:: [[2026-11-18]]
note:: Came up while building the case for image-based deploys to my lead. I am an application developer and want to understand what makes a deployment setup good, using our own deploy (git reset + uv sync on live boxes) as the worked example.
domain:: [[Systems]]
topic:: [[Software Engineering]]
complexity:: intermediate
size:: deep-dive
concepts:: [[Build Artifacts]], [[Immutable Infrastructure]], [[Containers]], [[Zero-Downtime Deploys]], [[Dev-Prod Parity]], [[Infrastructure as Code]]
prerequisites:: [[Linux Basics]], [[Twelve-Factor App]]

## Summary
Learn what makes a deployment setup good by judging our own against seven questions: what is the artifact, can a server be recreated, is config separate from code, does a rollout stay safe, how do I roll back, does staging match prod, and can I tell what runs where. Then build a container image of the voice bot and run it locally under Podman to meet the host assumptions first-hand (log paths, the recordings directory, the git commit lookup, host networking).

## Key Takeaways
- Containers answer the artifact, recreate-a-server, rollback and staging-parity questions; they do nothing for draining or config
- Our deploy ships a git commit and builds on each prod box; an image moves that build to CI once
- Podman runs each container as a child of systemd, so the existing gunicorn@ units can stay

## Checklist
- [ ] Read run_deploy.py end to end and write down what one prod deploy does, step by step
- [ ] Score our deploy against the seven questions (artifact, recreate, config, rollout, rollback, parity, what runs where)
- [ ] Write a Containerfile for the bot and build it locally
- [ ] Run one gunicorn worker from the image under Podman with host networking and take a test call
- [ ] List every host assumption that broke (logs, /storage/recordings, /storage/models, git commit lookup)
- [ ] Run it as a systemd unit with Quadlet and compare with gunicorn@.service
- [ ] Time a rollback: switch to the previous image tag and restart

## Learnings
- 2026-11-18 · An ALB listener checks its rules first, lowest priority number first, and the first match wins; the default action has no conditions and applies only when no rule matched. Our canary split lives in the voicebot-lb :443 default action as a weighted forward (prod/canary 95/5, then 90/10, now 100/0), while testingprod is a separate host-header rule at priority 6 that is managed in the console, not Terraform.
- 2026-11-20 · Python wheels can depend on OS libraries that pip and uv never install: LightGBM needs libgomp.so.1 (Ubuntu's libgomp1), so two servers booted from a new image without it couldn't load the smart LLM router and silently fell back to premium-only. The image bake has to install a package's system dependencies, and a fallback that hides the failure should still raise an alert.
- 2026-11-20 · An ASG is attached to a target group from the ASG side (Integrations → Load balancing); the target group's Register targets screen only takes single instances or IPs. Once attached, the ASG registers and deregisters its instances itself, so hand-registered instances leave dead targets behind. Target type, protocol, port and VPC are fixed when a target group is created; only health checks can be edited.
- 2026-11-28 · Swapping hosts by hand (add 11 canary, remove 11 prod) keeps the total, but the ASG's own scaling policy or scheduled action can resize the group independently (prod scaled in 43 to 36 mid-day), so check what resized it and pause its policies before setting a size manually.
- 2026-11-29 · An ASG instance refresh brings new hosts up and serving before old ones shut down (canary briefly ran 82 hosts instead of 55), so the risks are at both ends: new hosts doing blocking work at startup (a database connect held hosts ~2 s, a stutter for calls starting then) and old hosts cutting off calls still in progress when they're removed.
- 2026-11-30 · Our boxes don't build a venv on deploy: it's baked into the AMI, and at boot setup_server.sh resets the code to the deployed commit (from SSM), compares uv.lock with the copy saved in the venv, and only if they differ runs uv sync --frozen --no-dev (CodeArtifact token first), then starts the services and joins the target group only after the boot result is written. So a uv.lock change reaches hosts through an instance refresh with no new AMI; only system packages need one.
