# Rykhet notebooks

Run Rykhet tools on a free cloud GPU from your own Google Colab or Kaggle account, when your computer has no
graphics card or a weak one. Open the notebook from the tool's page, press Run, and the tool connects to it by
itself. Your files go from your browser to your own notebook only, never to Rykhet's servers.

| Tool | Folder |
|---|---|
| [Paper Presenter](https://pp.rykhet.com): a research paper into slides, a script and a narrated talk video | [`paper-presenter/`](paper-presenter) |
| [AI Detector](https://aid.rykhet.com): how much of a text was written by a person and how much by AI, sentence by sentence | [`ai-detector/`](ai-detector) |
| [Rykhet AI Coding Agent](https://ca.rykhet.com): an AI coding agent that reads, edits and runs the code in a folder on your computer | [`coding-agent/`](coding-agent) |
| [AI Humanizer](https://humanizer.rykhet.com): rewrites AI-sounding text sentence by sentence so it reads like a person wrote it | [`humanizer/`](humanizer) |
| [Learn the Attack, Build the Defense](https://defend.rykhet.com): experiments for the cybersecurity textbook, made for learning how to defend systems | [`learn-the-attack/`](learn-the-attack) |

**Read this first.** The rules for free notebooks do not allow using a notebook as the engine of another website
or through a tunnel (Colab's FAQ; Kaggle's rules are similar). These notebooks do that, so the session may be
stopped and the account restricted: you use them at your own risk.

The notebooks in [`learn-the-attack/`](learn-the-attack) are different: they are ordinary teaching notebooks. They open no tunnel
and serve no website, and everything they compute stays in the notebook.
